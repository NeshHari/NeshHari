<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img width="100%" src="assets/banner-light.png" alt="Nesh Hari, Linux and infrastructure engineer">
</picture>

Hi, I'm Nesh. I've spent over three years working on servers in Singapore. I looked after production servers on site, then built and tested an air-gapped RHEL and OpenShift platform in a simulated production environment. In my public labs, I switch servers off to see how long logins stay down and whether any data is lost.

[LinkedIn](https://www.linkedin.com/in/neshhari) · [Work](#work) · [Kubernetes failover](#kubernetes) · [SQL Server failover](#sqlserver) · [Offline installs](#offline) · [Kazahana](#kazahana)

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/credentials-mocha.svg"><img src="assets/credentials-latte.svg" alt="Certifications"></picture></h2>

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/certs-mocha-mobile.svg">
  <source media="(max-width: 700px)" srcset="assets/certs-latte-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/certs-mocha.svg">
  <img width="100%" src="assets/certs-latte.svg" alt="Red Hat Certified Engineer (RHCE) in Ansible, 300/300, 2026. Red Hat Certified System Administrator (RHCSA), 300/300, 2026. Check Point Certified Security Administrator (CCSA) R81.">
</picture>

<h2 id="work"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-mocha.svg"><img src="assets/work-latte.svg" alt="At work"></picture></h2>

**Software Engineer, May 2023 to September 2026.** The systems are confidential, so none of that code is here.

**Production support**<br>
I led the team from February 2024 to May 2025 and was its only programmer. I deployed to production servers on site and maintained them, added features and integrations, and ran factory and user acceptance tests.

**Air-gapped RHEL and OpenShift platform**<br>
From May 2025, I built and tested it in a simulated production environment at the office. I automated the installs and hardening in Bash and wrote the runbooks, which others used to install it again from scratch.

SQL Server, PostgreSQL, MongoDB and Keycloak were all highly available, and SQL Server used fencing to prevent split-brain. I also set up Active Directory sign-on, DNS and Harbor, and deployed multi-node OpenShift repeatedly.

**Patching and networking**<br>
I patched Windows and Unix servers on monthly and quarterly schedules, hardened Cisco switches and set up networking for four projects. I also recovered a SAN and an IBM switch on an air-gapped network.

<h2 id="projects"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/projects-mocha.svg"><img src="assets/projects-latte.svg" alt="Public projects"></picture></h2>

| Skill | Where to look |
|---|---|
| Failover | [How long logins stopped](#kubernetes) when I switched off each Kubernetes machine |
| Fencing and split-brain | [SQL Server with and without fencing](#sqlserver) · [PostgreSQL primary cut off from the network](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md#a-server-cut-off-from-the-network) |
| Updates and backups | [Rolling updates with rollback](https://github.com/NeshHari/sql-server-failover#updating-the-servers) · [Deleted database restored in 67 to 142 seconds](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md#restoring-from-the-backup-machine) |
| Monitoring and troubleshooting | [Eleven Prometheus alerts](https://github.com/NeshHari/sql-server-failover#alerts) · [Eleven faults and their fixes](https://neshhari.github.io/highly-available-kubernetes/lessons/) |
| Ansible | [Kubernetes roles](https://github.com/NeshHari/highly-available-kubernetes/tree/main/ansible) · [SQL Server playbooks](https://github.com/NeshHari/sql-server-failover/tree/main/ansible) |
| Hardening | CIS Level 2 checks passed, with exceptions listed: [Kubernetes, 93 to 95%](https://github.com/NeshHari/highly-available-kubernetes/blob/main/hardening/exceptions.txt) · [SQL Server, 98%](https://github.com/NeshHari/sql-server-failover/blob/main/hardening/exceptions.txt) |
| Offline installs | [Signed bundles](#offline), with a full install and upgrade tested after every change |

<h2 id="kubernetes"><a href="https://github.com/NeshHari/highly-available-kubernetes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cluster-mocha.svg"><img src="assets/cluster-latte.svg" alt="Kubernetes failover"></picture></a></h2>

<a href="https://neshhari.github.io/highly-available-kubernetes/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/failover-dark.gif"><img width="100%" src="assets/failover-light.gif" alt="A 3D model of the eight machines. The server with the PostgreSQL primary is switched off, logins fail, a replica takes over, and logins return."></picture></a>

This is a Keycloak login service on eight RHEL 10 virtual machines, built with K3s, Ansible and Bash. I switched off each machine in turn without warning, while six test clients kept sending requests. I recorded 100 test runs as I built and changed the lab, and the last 40 lost no confirmed login.

These are the longest gaps between two successful logins. "None" means no longer than the usual 0.3 seconds.

| Machine switched off | Local accounts | Staff accounts |
|---|---|---|
| Backup server | None | None |
| Directory server (Samba) | None | 1.2 to 2.3 s |
| Server with a PostgreSQL replica | Up to 0.6 s | Up to 0.7 s |
| Active load balancer (HAProxy, Keepalived) | 1.0 to 1.9 s | 1.2 to 2.3 s |
| Server with the PostgreSQL primary (CloudNativePG) | 44 to 64 s | 44 to 66 s |

All eight machines ran on one laptop. The table covers the finished setup, where I switched off the primary's server six times and each other kind of machine one to three times. Most of the long wait is for timeouts. A replica isn't promoted until the old primary's lease has run out, because the old one could still be running.

In seven other runs I left the primary running and cut its server off from the network. It confirmed no database writes after the cut, and none of the confirmed ones were lost. [One of those runs is recorded](https://github.com/NeshHari/highly-available-kubernetes#readme).

In an earlier test the database came back, but logins stayed down for about 16 minutes. Keycloak was still waiting on a connection to the dead server. I set `socketTimeout` to two seconds, and three more runs timed to the same moment recovered in 35 to 39 seconds.

[3D model of the lab](https://neshhari.github.io/highly-available-kubernetes/) · [Measurements](https://github.com/NeshHari/highly-available-kubernetes/blob/main/tests/measurements.md) · [Code](https://github.com/NeshHari/highly-available-kubernetes)

<h2 id="sqlserver"><a href="https://github.com/NeshHari/sql-server-failover"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sqlserver-mocha.svg"><img src="assets/sqlserver-latte.svg" alt="SQL Server failover"></picture></a></h2>

<a href="https://neshhari.github.io/sql-server-failover/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/fencing-dark.gif"><img width="100%" src="assets/fencing-light.gif" alt="An animation of the freeze test. The primary, sql3, freezes. Pacemaker cuts its power and waits until it is confirmed off. Then sql2 takes over with every confirmed order, and sql3 starts again as a secondary."></picture></a>

Three Rocky Linux virtual machines keep copies of one SQL Server database in an Always On availability group, and Pacemaker decides which one is the primary. If the primary stops responding, Pacemaker cuts its power before another server takes over. This is called fencing, and it keeps two servers from accepting writes at once. The servers share one physical machine, so their power controls are simulated.

After every code change, [ten tests run on GitHub](https://github.com/NeshHari/sql-server-failover/actions/workflows/lab.yml) while a client sends orders to the database. The four rows below cover five of them, and the other five lost no confirmed orders.

| What I did | What happened | Confirmed orders lost |
|---|---|---|
| Cut the primary's power | Pacemaker confirmed that it was off, then another server took over | None |
| Froze the primary, or disconnected it from the data network | Pacemaker cut its power, then another server took over | None |
| Added an update that stops SQL Server from starting | The first server was rolled back, and the other two never got the update | None |
| Froze the primary with fencing switched off | Two servers were the primary at once | **Some** |

After some failovers, the third server never started replicating from the new primary. Pacemaker had skipped a notification there, because the fenced server was rejoining the cluster at that moment. Each server now waits until it has been up for 90 seconds before it joins. I then repeated the power cut, freeze and disconnection tests [ten more times each](https://github.com/NeshHari/sql-server-failover/actions/runs/53003882184) on GitHub, and all 30 passed.

I left out the failover times because SQL Server's licence requires Microsoft's approval to publish benchmark results.

[Website](https://neshhari.github.io/sql-server-failover/) · [Alerts](https://github.com/NeshHari/sql-server-failover#alerts) · [Code](https://github.com/NeshHari/sql-server-failover)

<h2 id="offline"><a href="https://github.com/NeshHari/airgap-bundle"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/offline-mocha.svg"><img src="assets/offline-latte.svg" alt="Offline installs"></picture></a></h2>

airgap-bundle packs files, container images and Git repositories into one signed file, for servers with no internet access. The signature is checked before anything is unpacked. After every change, [GitHub Actions](https://github.com/NeshHari/airgap-bundle/actions/workflows/check.yml) installs and upgrades K3s on a virtual machine with no network card, then checks that altered and outdated bundles are refused.

I used it for the whole Kubernetes lab. [One script](https://neshhari.github.io/highly-available-kubernetes/offline/#a-delivery-from-start-to-finish) installed all eight machines from that file and the RHEL DVD, hardened them, ran three failure tests and installed a newer bundle. The first two attempts failed. The third finished on its own in 72 minutes.

[Code](https://github.com/NeshHari/airgap-bundle)

<h2 id="kazahana"><a href="https://github.com/NeshHari/Kazahana"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kazahana-mocha.svg"><img src="assets/kazahana-latte.svg" alt="Kazahana"></picture></a></h2>

<p align="center"><a href="https://neshhari.github.io/Kazahana/"><img width="600" src="assets/switch.gif" alt="Kazahana: somebody types “this sentence starts on xmonad”, chooses niri from a menu, the desktop changes, and the sentence goes on in the same editor: “keeps going on niri”"></a></p>

Kazahana is a Linux desktop with 240+ stars, which began in 2022 as my XMonad Starter Kit. It runs xmonad on Wayland, with a compositor written for it in Rust. You can switch to niri or Hyprland without logging out, and the programs in your terminals keep running.

It was tested on eight rented machines with different processors and NVIDIA cards. The X11 version is still on [its own branch](https://github.com/NeshHari/Kazahana/tree/x11).

[Video](https://youtu.be/0Meyd-hpcOI) · [Docs](https://neshhari.github.io/Kazahana/) · [Code](https://github.com/NeshHari/Kazahana)
