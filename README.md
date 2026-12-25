<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img width="100%" src="assets/banner-light.png" alt="Linux, from the server room to the desktop.">
</picture>

**Hi, I’m Nesh.** I design, automate and secure **Linux infrastructure** from scratch, mostly for air-gapped networks where services need to stay up. I like the problems that make me stop and ask, “How do we get this working with what we’ve got?”

I’ve spent over three years as a software engineer on mission-critical systems. I led a team for nearly a year and a half, then advised the same project as an internal consultant.

By night I build **Kazahana**, a Wayland desktop for xmonad, niri and Hyprland with its own animation engine. It drew the bird in my picture.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/credentials-mocha.svg"><img src="assets/credentials-latte.svg" alt="Certifications"></picture></h2>

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/certs-mocha-mobile.svg">
  <source media="(max-width: 700px)" srcset="assets/certs-latte-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/certs-mocha.svg">
  <img width="100%" src="assets/certs-latte.svg" alt="Red Hat Certified Engineer (RHCE) in Ansible, perfect score of 300/300. Red Hat Certified System Administrator (RHCSA), perfect score of 300/300. Check Point Certified Security Administrator (CCSA) R81.">
</picture>

<h2><a href="https://github.com/NeshHari/highly-available-kubernetes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cluster-mocha.svg"><img src="assets/cluster-latte.svg" alt="Kubernetes failover"></picture></a></h2>

I built a Keycloak login service on eight RHEL 10 virtual machines with K3s (Kubernetes), Ansible and Bash. While six clients kept making requests, I switched off one machine at a time.

**No confirmed login or write was lost in those tests.** When I switched off the PostgreSQL primary, new logins paused until another copy took over.

[Switch off a server in the 3D model](https://neshhari.github.io/highly-available-kubernetes/) · [See the test results](https://neshhari.github.io/highly-available-kubernetes/failures/) · [Read the code](https://github.com/NeshHari/highly-available-kubernetes)

To install the cluster offline, I wrote [airgap-bundle](https://github.com/NeshHari/airgap-bundle). It packs files, container images and Git repositories into one signed archive and verifies it before unpacking.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-mocha.svg"><img src="assets/work-latte.svg" alt="At work"></picture></h2>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/rhel-mocha.svg"><img src="assets/rhel.svg" alt="RHEL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ansible-mocha.svg"><img src="assets/ansible.svg" alt="Ansible"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bash-mocha.svg"><img src="assets/bash.svg" alt="Bash"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/openshift-mocha.svg"><img src="assets/openshift.svg" alt="OpenShift"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/kubernetes-mocha.svg"><img src="assets/kubernetes.svg" alt="Kubernetes"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/docker-mocha.svg"><img src="assets/docker.svg" alt="Docker"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/python-mocha.svg"><img src="assets/python.svg" alt="Python"></picture>
</p>

I design and test highly available platforms, automate builds with Ansible and Bash, and harden systems. I’ve also represented several projects in security audits.

One challenge I enjoyed was writing a watermarking tool that had to work across several Windows versions, including a legacy release. I had six months and an old version of Python. **I delivered it in two weeks**, working solo.

<details>
<summary>More of my toolkit, past and present</summary>

- **Platforms and networking** · Argo CD, Cisco, Windows, PostgreSQL, MongoDB, MySQL
- **Desktop and editors** · Haskell, Lua, Neovim, Arch Linux
- **Languages and web** · C, C++, Java, JavaScript, Ruby on Rails, HTML, CSS, Sass, Bootstrap
- **Data and design** · MATLAB, pandas, PyTorch, TensorFlow, Figma

</details>

<h2><a href="https://github.com/NeshHari/XMonad"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/desktop-mocha.svg"><img src="assets/desktop-latte.svg" alt="My XMonad desktop"></picture></a></h2>

I enjoy building Linux desktops as much as servers. Here’s the X11 version of my [XMonad Starter Kit](https://github.com/NeshHari/XMonad) for Arch Linux ([229 stars](https://github.com/NeshHari/XMonad/stargazers)). I configured XMonad in Haskell and paired it with Eww, Neovim and Kitty.

<a href="assets/xmonad.png"><img width="100%" src="assets/xmonad-wide.png" alt="The X11 desktop in Catppuccin Mocha, with tiled terminals, a notification panel and bars at the top and bottom"></a>
