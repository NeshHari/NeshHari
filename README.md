<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img width="100%" src="assets/banner-light.png" alt="Nesh Hari, Linux and infrastructure engineer">
</picture>

Hi, I'm Nesh. I've spent over three years working on servers in Singapore. I supported production systems on site, then built a hardened Red Hat platform for networks with no internet access. In my public lab, I switch servers off and measure how long logins stay down.

[LinkedIn](https://www.linkedin.com/in/neshhari) · [Work](#work) · [Kubernetes failover](#kubernetes) · [Offline installs](#offline) · [Kazahana](#kazahana)

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/credentials-mocha.svg"><img src="assets/credentials-latte.svg" alt="Certifications"></picture></h2>

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/certs-mocha-mobile.svg">
  <source media="(max-width: 700px)" srcset="assets/certs-latte-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/certs-mocha.svg">
  <img width="100%" src="assets/certs-latte.svg" alt="Red Hat Certified Engineer (RHCE) in Ansible, 300/300, 2026. Red Hat Certified System Administrator (RHCSA), 300/300, 2026. Check Point Certified Security Administrator (CCSA) R81.">
</picture>

<h2 id="work"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-mocha.svg"><img src="assets/work-latte.svg" alt="At work"></picture></h2>

**Software Engineer, May 2023 to September 2026.** The systems are confidential, so none of that code is here.

- **Production support, as team lead from February 2024.** I led the team and was its only programmer. I deployed to production servers on site and maintained them, added features and integrations, and ran factory and user acceptance tests.
- **Air-gapped RHEL and OpenShift platform.** I built and tested it in a simulated production environment at the office. It had highly available SQL Server, PostgreSQL, MongoDB and Keycloak, with fencing to prevent split-brain in SQL Server. I also set up Active Directory sign-on, DNS and Harbor, and deployed multi-node OpenShift repeatedly. I automated the installs and hardening in Bash and wrote the runbooks, which others used to install it again from scratch.
- **Networks and patching across projects.** I patched Windows and Unix servers every month or quarter, hardened Cisco switches and set up networking for four projects. I also recovered a SAN and an IBM switch on an air-gapped network.

<h2 id="projects"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/projects-mocha.svg"><img src="assets/projects-latte.svg" alt="Public projects"></picture></h2>

| Skill | Where to look |
|---|---|
| Failover | [How long logins stopped](#kubernetes) when I switched off each machine |
| Split-brain | [Four runs](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md#a-server-cut-off-from-the-network) with the main database cut off from the network. No confirmed write was lost |
| Ansible | [The roles](https://github.com/NeshHari/highly-available-kubernetes/tree/main/ansible) that build all eight machines |
| Hardening | 93 to 95% of CIS Level 2 checks passed on each machine, with [reasons for the rules left out](https://github.com/NeshHari/highly-available-kubernetes/blob/main/hardening/exceptions.txt) |
| Troubleshooting | [Eleven faults and their fixes](https://neshhari.github.io/highly-available-kubernetes/lessons/) |
| Offline installs | [A signed bundle](#offline), tested on a virtual machine with no network card |

<h2 id="kubernetes"><a href="https://github.com/NeshHari/highly-available-kubernetes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cluster-mocha.svg"><img src="assets/cluster-latte.svg" alt="Kubernetes failover"></picture></a></h2>

<a href="https://neshhari.github.io/highly-available-kubernetes/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/failover-dark.gif"><img width="100%" src="assets/failover-light.gif" alt="A 3D model of the eight machines. The server with the main database is switched off, logins fail, another copy takes over, and logins return."></picture></a>

This is a Keycloak login service on eight RHEL 10 virtual machines, built with K3s, Ansible and Bash. I switched off each machine without warning while six test clients kept working. The final runs lost no confirmed login or write.

| Machine switched off | Longest gap in new logins |
|---|---|
| Backup server | 0.1 s |
| Directory server (Samba) | 0.1 to 0.2 s |
| Kubernetes server without the main database | 0.6 s |
| Active load balancer (HAProxy, Keepalived) | 1.0 to 1.9 s |
| Server with the main PostgreSQL database | 44 to 64 s |

All eight machines ran on one laptop. I ran each failure once or twice, and the main database four times. Most of the database wait is a replica making sure the old database has stopped before it takes over.

In an earlier test the database came back, but logins stayed down for 16 minutes. Keycloak was still waiting on a connection to the dead server. I set `socketTimeout` to two seconds, and three more runs timed to the same moment recovered in 35 to 39 seconds.

[3D model of the lab](https://neshhari.github.io/highly-available-kubernetes/) · [Measurements](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md) · [Code](https://github.com/NeshHari/highly-available-kubernetes)

<h2 id="offline"><a href="https://github.com/NeshHari/airgap-bundle"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/offline-mocha.svg"><img src="assets/offline-latte.svg" alt="Offline installs"></picture></a></h2>

airgap-bundle packs files, container images and Git repositories into one signed file, for servers with no internet access. The signature is checked before anything is unpacked. After every change, [GitHub Actions](https://github.com/NeshHari/airgap-bundle/actions/workflows/check.yml) installs and upgrades K3s on a virtual machine with no network card.

I used it for the whole lab. [One script](https://neshhari.github.io/highly-available-kubernetes/offline/#a-delivery-from-start-to-finish) installed all eight machines from that file and the RHEL DVD, hardened them, broke them three ways and updated Keycloak. The first two attempts failed. The third finished on its own in 72 minutes.

[Code](https://github.com/NeshHari/airgap-bundle)

<h2 id="kazahana"><a href="https://github.com/NeshHari/Kazahana"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kazahana-mocha.svg"><img src="assets/kazahana-latte.svg" alt="Kazahana"></picture></a></h2>

<a href="https://neshhari.github.io/Kazahana/"><img width="100%" src="assets/switch.gif" alt="Kazahana: somebody types “this sentence starts on xmonad”, chooses niri from a menu, the desktop changes, and the sentence goes on in the same editor: “keeps going on niri”"></a>

Kazahana is a Linux desktop with 240+ stars, which began in 2022 as my XMonad Starter Kit. It runs xmonad on Wayland, with a compositor written for it in Rust. You can switch to niri or Hyprland without logging out, and your terminals stay open.

It was tested on eight rented machines with different processors and NVIDIA cards. The X11 version is still on [its own branch](https://github.com/NeshHari/Kazahana/tree/x11).

[Video](https://youtu.be/0Meyd-hpcOI) · [Docs](https://neshhari.github.io/Kazahana/) · [Code](https://github.com/NeshHari/Kazahana)
