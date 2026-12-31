<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img width="100%" src="assets/banner-light.png" alt="Linux, from the server room to the desktop.">
</picture>

**Hi, I’m Nesh.** I design, automate and secure **Linux infrastructure** from scratch, mostly for air-gapped networks where services need to stay up. I like problems that start with “How do we get this working with what we’ve got?”

I spent over three years as a software engineer on mission-critical systems. I became team lead on my first project in February 2024, then its internal consultant. After that I moved to a new project and worked on Red Hat systems.

By night I work on [**Kazahana**](https://github.com/NeshHari/Kazahana), a Linux desktop that brings the real xmonad to Wayland ([see it below](#kazahana)). One of its shaders drew the bird in my picture.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/credentials-mocha.svg"><img src="assets/credentials-latte.svg" alt="Certifications"></picture></h2>

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/certs-mocha-mobile.svg">
  <source media="(max-width: 700px)" srcset="assets/certs-latte-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/certs-mocha.svg">
  <img width="100%" src="assets/certs-latte.svg" alt="Red Hat Certified Engineer (RHCE) in Ansible, perfect score of 300/300. Red Hat Certified System Administrator (RHCSA), perfect score of 300/300. Check Point Certified Security Administrator (CCSA) R81.">
</picture>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-mocha.svg"><img src="assets/work-latte.svg" alt="At work"></picture></h2>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/rhel-mocha.svg"><img src="assets/rhel.svg" alt="RHEL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/satellite-mocha.svg"><img src="assets/satellite.svg" alt="Red Hat Satellite"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bash-mocha.svg"><img src="assets/bash.svg" alt="Bash"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/openshift-mocha.svg"><img src="assets/openshift.svg" alt="OpenShift"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/harbor-mocha.svg"><img src="assets/harbor.svg" alt="Harbor"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/keycloak-mocha.svg"><img src="assets/keycloak.svg" alt="Keycloak"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/active-directory-mocha.svg"><img src="assets/active-directory.svg" alt="Active Directory"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/postgresql-mocha.svg"><img src="assets/postgresql.svg" alt="PostgreSQL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/mongodb-mocha.svg"><img src="assets/mongodb.svg" alt="MongoDB"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/sql-server-mocha.svg"><img src="assets/sql-server.svg" alt="Microsoft SQL Server"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/windows-server-mocha.svg"><img src="assets/windows-server.svg" alt="Windows Server"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/vmware-mocha.svg"><img src="assets/vmware.svg" alt="VMware"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/cisco-mocha.svg"><img src="assets/cisco.svg" alt="Cisco"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/docker-mocha.svg"><img src="assets/docker.svg" alt="Docker"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/python-mocha.svg"><img src="assets/python.svg" alt="Python"></picture>
</p>

My second project was a new RHEL platform for a network without internet. I set up PostgreSQL, MongoDB, Microsoft SQL Server and Keycloak for high availability, with witnesses where needed, and connected Keycloak to Windows Active Directory for single sign-on. SQL Server was the hardest, because it had to fail over on hardened RHEL.

For the same platform I configured DNS and networking, set up a Harbor registry for container images, and deployed OpenShift many times in the lab. I automated the installs and hardening in Bash and wrote the runbooks. I also have basic experience with Red Hat Satellite.

On my first project, before the Red Hat work, I coded requested features and integrations with other systems. I supported users, maintained major servers on site, and did a lot of acceptance testing (FAT, IFAT and UAT). During that time I also configured networking and hardened Cisco switches for four projects, and represented my own project and others in network security audits.

I was once called in to help a project I wasn’t part of, on an air-gapped network. I recovered its SAN and an IBM switch on my own after others had tried and couldn’t, with very little experience of either.

I’ve also patched servers many times, hardened systems to the CIS benchmarks, and worked with VMware, Hyper-V and Windows Server.

One challenge I enjoyed was a watermarking tool that had to work across several Windows versions, including a legacy release, in an old version of Python. Others with more experience had run out of time after six months. I got the chance to try it alone, and delivered it in two weeks.

<h2><a href="https://github.com/NeshHari/highly-available-kubernetes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cluster-mocha.svg"><img src="assets/cluster-latte.svg" alt="Kubernetes failover"></picture></a></h2>

<a href="https://neshhari.github.io/highly-available-kubernetes/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/failover-dark.gif"><img width="100%" src="assets/failover-light.gif" alt="A 3D model of the eight machines. The server with the main database is switched off, logins fail, another copy takes over, and logins return."></picture></a>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/kubernetes-mocha.svg"><img src="assets/kubernetes.svg" alt="Kubernetes"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ansible-mocha.svg"><img src="assets/ansible.svg" alt="Ansible"></picture>
</p>

A Keycloak login service on eight RHEL 10 virtual machines, built with K3s (Kubernetes), Ansible and Bash. Machines were switched off one at a time while six clients kept making requests. **No confirmed login or write was lost in those tests.** New logins paused while a PostgreSQL replica took over.

[Switch off a server yourself](https://neshhari.github.io/highly-available-kubernetes/) · [See the test results](https://neshhari.github.io/highly-available-kubernetes/failures/) · [Read the code](https://github.com/NeshHari/highly-available-kubernetes)

It installs without internet through [airgap-bundle](https://github.com/NeshHari/airgap-bundle), which packs files, container images and Git repositories into one signed archive and verifies it before unpacking.

<h2 id="kazahana"><a href="https://github.com/NeshHari/Kazahana"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kazahana-mocha.svg"><img src="assets/kazahana-latte.svg" alt="Kazahana"></picture></a></h2>

<a href="https://neshhari.github.io/Kazahana/"><img width="100%" src="assets/switch.gif" alt="Kazahana: somebody types “this sentence starts on xmonad”, chooses niri from a menu, the desktop changes, and the sentence goes on in the same editor: “keeps going on niri”"></a>

The real xmonad, Haskell config and all, running on Wayland with a compositor written for it in Rust. You can switch to niri or Hyprland without logging out, even in the middle of a sentence, as in the live recording above. What runs in your terminals keeps running, and other programs are closed and opened again in their places.

I tested Kazahana on eight rented machines, with eight different Intel and AMD processors. Each had an NVIDIA card passed through to a virtual machine, from a GTX 1660 Super to an RTX 5070.

[Watch the video](https://youtu.be/0Meyd-hpcOI) · [Browse the docs](https://neshhari.github.io/Kazahana/) · [Read the code](https://github.com/NeshHari/Kazahana)

The repository began in 2022 as my XMonad Starter Kit for X11, and had 229 stars before Kazahana launched. The kit is still there, on [the branch `x11`](https://github.com/NeshHari/Kazahana/tree/x11).

<details>
<summary>More of my toolkit, past and present</summary>

- **Platforms and editors** · Argo CD, OrbStack, Lima, Arch Linux, Neovim
- **Languages and web** · Haskell, Lua, C, C++, Java, legacy Visual Basic, JavaScript, Ruby on Rails, HTML, CSS, Sass, Bootstrap
- **Data and design** · MATLAB, pandas, PyTorch, TensorFlow, Figma

</details>
