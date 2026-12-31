<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img width="100%" src="assets/banner-light.png" alt="Linux, from the server room to the desktop.">
</picture>

**Hi, I’m Nesh**, a Linux and platform engineer in Singapore. I build and harden Red Hat systems that keep running when a server fails, mostly on networks with no internet access.

[LinkedIn](https://www.linkedin.com/in/neshhari) · [Work](#work) · [Kubernetes failover](#kubernetes) · [Kazahana](#kazahana)

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/credentials-mocha.svg"><img src="assets/credentials-latte.svg" alt="Certifications"></picture></h2>

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/certs-mocha-mobile.svg">
  <source media="(max-width: 700px)" srcset="assets/certs-latte-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/certs-mocha.svg">
  <img width="100%" src="assets/certs-latte.svg" alt="Red Hat Certified Engineer (RHCE) in Ansible, perfect score of 300/300. Red Hat Certified System Administrator (RHCSA), perfect score of 300/300. Check Point Certified Security Administrator (CCSA) R81.">
</picture>

<h2 id="work"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-mocha.svg"><img src="assets/work-latte.svg" alt="At work"></picture></h2>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/rhel-mocha.svg"><img src="assets/rhel.svg" alt="RHEL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bash-mocha.svg"><img src="assets/bash.svg" alt="Bash"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/openshift-mocha.svg"><img src="assets/openshift.svg" alt="OpenShift"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/satellite-mocha.svg"><img src="assets/satellite.svg" alt="Red Hat Satellite"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/harbor-mocha.svg"><img src="assets/harbor.svg" alt="Harbor"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/keycloak-mocha.svg"><img src="assets/keycloak.svg" alt="Keycloak"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/active-directory-mocha.svg"><img src="assets/active-directory.svg" alt="Active Directory"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/postgresql-mocha.svg"><img src="assets/postgresql.svg" alt="PostgreSQL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/mongodb-mocha.svg"><img src="assets/mongodb.svg" alt="MongoDB"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/sql-server-mocha.svg"><img src="assets/sql-server.svg" alt="Microsoft SQL Server"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/windows-server-mocha.svg"><img src="assets/windows-server.svg" alt="Windows Server"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/cisco-mocha.svg"><img src="assets/cisco.svg" alt="Cisco"></picture>
</p>

I spent over three years as a software engineer on mission-critical systems, first leading a team and later building an air-gapped platform.

- **Air-gapped RHEL platform:** built and tested in an in-office simulated production environment, with highly available SQL Server, PostgreSQL, MongoDB and Keycloak on hardened RHEL. Set up Active Directory single sign-on, DNS and a Harbor registry, and deployed multi-node OpenShift repeatedly. SQL Server failover used fencing to prevent split-brain. Automated the installs and hardening in Bash.
- **Team lead from February 2024:** led the team and was its only programmer. Deployed to and maintained production servers on site, coded features and integrations, and ran factory and user acceptance testing.
- **Across other projects:** hardened Cisco switches and configured networking for four projects. Called in to recover a SAN and an IBM switch on an air-gapped network after others had tried, and did it alone. Wrote a Windows watermarking tool in two weeks, after an earlier attempt had run out of time at six months.

That work is private, but the same skills are on show in public:

| Skill | Where to check it |
|---|---|
| Failover | [Outage times for each failure tested](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md) in the Kubernetes lab |
| Ansible | [The roles that build all eight machines](https://github.com/NeshHari/highly-available-kubernetes/tree/main/ansible) |
| Hardening | 93 to 95% of CIS Level 2 checks passed, with [a reason for each rule left out](https://github.com/NeshHari/highly-available-kubernetes/blob/main/hardening/exceptions.txt) |
| Troubleshooting | [Eleven faults and their fixes](https://neshhari.github.io/highly-available-kubernetes/lessons/) |
| Offline installs | [airgap-bundle](https://github.com/NeshHari/airgap-bundle), which packs an install into one signed file. [Its test](https://github.com/NeshHari/airgap-bundle/actions/workflows/check.yml) installs and upgrades K3s on a server with no network card after every change |

<h2 id="kubernetes"><a href="https://github.com/NeshHari/highly-available-kubernetes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cluster-mocha.svg"><img src="assets/cluster-latte.svg" alt="Kubernetes failover"></picture></a></h2>

<a href="https://neshhari.github.io/highly-available-kubernetes/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/failover-dark.gif"><img width="100%" src="assets/failover-light.gif" alt="A 3D model of the eight machines. The server with the main database is switched off, logins fail, another copy takes over, and logins return."></picture></a>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/kubernetes-mocha.svg"><img src="assets/kubernetes.svg" alt="Kubernetes"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ansible-mocha.svg"><img src="assets/ansible.svg" alt="Ansible"></picture>
</p>

A Keycloak login service on eight RHEL 10 virtual machines, built with K3s, Ansible and Bash. All eight have been switched off without warning, one at a time, while six clients kept working. **The final runs lost no confirmed login or write.**

| Machine switched off | Longest gap in new logins |
|---|---|
| The backup server | 0.1 s |
| Either directory server | 0.1 to 0.2 s |
| A Kubernetes server without the main database | 0.6 s |
| The active load balancer | 1.0 to 1.9 s |
| The server with the main PostgreSQL database | 44 to 64 s |

<sub>These are lab numbers from the final runs: one or two runs of each (four for the main database), with all eight machines on one laptop. The database wait is mostly deliberate: a replica waits until it is certain the old database has stopped, so that two never accept writes at once.</sub>

In another test, the main database’s server was cut off from the network but left running, which is how two databases can end up accepting different writes. In [four runs](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md#a-server-cut-off-from-the-network), the old database confirmed nothing after the cut, and no confirmed write was lost.

The lab also works without internet. [One script](https://neshhari.github.io/highly-available-kubernetes/offline/#a-delivery-from-start-to-finish) installed all eight machines from a signed file and the RHEL DVD, hardened them against CIS Level 2, caused three failures and updated the platform. The third attempt ran to the end unaided, in 72 minutes.

One earlier failover went wrong: the database was back, but logins stayed down for 16 minutes. Keycloak was waiting for an answer on a connection to the dead server, and Linux takes a long time to give up on one of those. Setting `socketTimeout` made it give up after two seconds. Three more runs, timed to hit the same moment, recovered in 35 to 39 seconds.

[Switch off a server yourself](https://neshhari.github.io/highly-available-kubernetes/) · [Read the code](https://github.com/NeshHari/highly-available-kubernetes)

<h2 id="kazahana"><a href="https://github.com/NeshHari/Kazahana"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kazahana-mocha.svg"><img src="assets/kazahana-latte.svg" alt="Kazahana"></picture></a></h2>

<a href="https://neshhari.github.io/Kazahana/"><img width="100%" src="assets/switch.gif" alt="Kazahana: somebody types “this sentence starts on xmonad”, chooses niri from a menu, the desktop changes, and the sentence goes on in the same editor: “keeps going on niri”"></a>

An open-source Linux desktop with 240+ stars. It runs the real xmonad, Haskell config and all, on Wayland, with a compositor written for it in Rust. You can switch to niri or Hyprland without logging out, and whatever runs in your terminals keeps running.

It was tested on eight rented machines with different processors and NVIDIA cards. It began in 2022 as my XMonad Starter Kit, which is still on [the `x11` branch](https://github.com/NeshHari/Kazahana/tree/x11).

[Watch the video](https://youtu.be/0Meyd-hpcOI) · [Browse the docs](https://neshhari.github.io/Kazahana/) · [Read the code](https://github.com/NeshHari/Kazahana)
