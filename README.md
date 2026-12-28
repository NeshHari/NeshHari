<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img width="100%" src="assets/banner-light.png" alt="Linux, from the server room to the desktop.">
</picture>

**Hi, I’m Nesh.** I design, automate and secure **Linux infrastructure** from scratch, mostly for air-gapped networks where services need to stay up. I like problems that start with “How do we get this working with what we’ve got?”

I’ve spent over three years as a software engineer on mission-critical systems. I led a project team for nearly a year and a half, then became an internal consultant: I kept advising that project and worked on a new platform.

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
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ansible-mocha.svg"><img src="assets/ansible.svg" alt="Ansible"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bash-mocha.svg"><img src="assets/bash.svg" alt="Bash"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/openshift-mocha.svg"><img src="assets/openshift.svg" alt="OpenShift"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/keycloak-mocha.svg"><img src="assets/keycloak.svg" alt="Keycloak"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/postgresql-mocha.svg"><img src="assets/postgresql.svg" alt="PostgreSQL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/mongodb-mocha.svg"><img src="assets/mongodb.svg" alt="MongoDB"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/mysql-mocha.svg"><img src="assets/mysql.svg" alt="MySQL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/windows-server-mocha.svg"><img src="assets/windows-server.svg" alt="Windows Server"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/vmware-mocha.svg"><img src="assets/vmware.svg" alt="VMware"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/cisco-mocha.svg"><img src="assets/cisco.svg" alt="Cisco"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/kubernetes-mocha.svg"><img src="assets/kubernetes.svg" alt="Kubernetes"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/docker-mocha.svg"><img src="assets/docker.svg" alt="Docker"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/python-mocha.svg"><img src="assets/python.svg" alt="Python"></picture>
</p>

The platform I worked on as a consultant was built from scratch on RHEL and OpenShift, for a network without internet. I set up Keycloak single sign-on, PostgreSQL and MongoDB, all with high availability. I also wrote the automation in Ansible and Bash and the runbooks, and tested it thoroughly.

I’ve also worked with VMware, Hyper-V, Windows Server, Cisco switches and MySQL on RHEL. I harden systems to the CIS benchmarks, and I’ve represented several projects in security audits.

One challenge I enjoyed was a watermarking tool that had to work across several Windows versions, including a legacy release, in an old version of Python. Others with more experience had run out of time after six months. I got the chance to try it alone, and delivered it in two weeks.

<h2><a href="https://github.com/NeshHari/highly-available-kubernetes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cluster-mocha.svg"><img src="assets/cluster-latte.svg" alt="Kubernetes failover"></picture></a></h2>

<a href="https://neshhari.github.io/highly-available-kubernetes/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/failover-dark.gif"><img width="100%" src="assets/failover-light.gif" alt="A 3D model of the eight machines. The server with the main database is switched off, logins fail, another copy takes over, and logins return."></picture></a>

My own project: a Keycloak login service on eight RHEL 10 virtual machines, built with K3s (Kubernetes), Ansible and Bash. I switched off one machine at a time while six clients kept making requests. **No confirmed login or write was lost in those tests.** New logins paused while a PostgreSQL replica took over.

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
