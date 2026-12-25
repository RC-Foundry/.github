<div align="center">

<!-- Optional: replace this block with an SVG/PNG banner once you design a logo -->
<!-- <img src="./assets/banner.svg" alt="RC-Foundry" width="100%" /> -->

<br />

<img src="https://img.shields.io/badge/RC--FOUNDRY-SYSTEMS%20WORKSHOP-d97706?style=for-the-badge&labelColor=18181b" alt="RC-Foundry" />

<h1>RC-Foundry</h1>

>🚧 Organization Setup in Progress
>
>Welcome! Our GitHub organization is currently in the initial setup phase as we configure repositories, permissions, and workflows.
>Since the infrastructure is still taking shape, some automated notifications or standard processes may not be fully active yet. For any work-related questions, access requests, or task coordination, please reach out to team members directly.
>
<p>
  <strong>Independent Software Workshop &amp; Repository of Concepts</strong><br />
  <sub>OS customization · Custom kernels · Build automation · Independent security · Experimental R&amp;D</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/Mission-Practical%20%26%20Optimized%20OSS-27272a?style=flat-square&labelColor=18181b" alt="Mission" />
  <img src="https://img.shields.io/badge/Ethos-Transparency%20%26%20User%20Choice-27272a?style=flat-square&labelColor=18181b" alt="Ethos" />
  <img src="https://img.shields.io/badge/Naming-kebab--case%20prefixes-27272a?style=flat-square&labelColor=18181b" alt="Naming" />
</p>

</div>

---

## About

**RC-Foundry** *(evolved from Repository of Concepts)* is an independent open-source workshop and curated hub of system software, OS configurations, and engineering concepts. Its goal is straightforward: give users a cleaner, faster, and more controllable experience with the digital world — and give developers an open foundation to build on.

---

## Flagship Initiatives

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><code>rcs-windows</code></h3>
      <p>
        <img src="https://img.shields.io/badge/Status-Active-059669?style=flat-square&labelColor=18181b" alt="Active" />
        <img src="https://img.shields.io/badge/Division-RCSystems-27272a?style=flat-square&labelColor=18181b" alt="RCSystems" />
      </p>
      <p>
        A ReviOS-based <strong>AME Wizard playbook</strong> with extra debloating and an interactive setup wrapper — pick the apps and components you need and let them configure themselves with minimal effort.
      </p>
      <p>
        <!-- Update the link once the repository is public -->
        <a href="https://github.com/rc-foundry/rcs-windows"><strong>Explore repository →</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><code>scl-*</code>  · Security Center Layer</h3>
      <p>
        <img src="https://img.shields.io/badge/Status-Spec%20%26%20R%26D-d97706?style=flat-square&labelColor=18181b" alt="Spec & R&D" />
        <img src="https://img.shields.io/badge/Division-SCL-27272a?style=flat-square&labelColor=18181b" alt="SCL" />
      </p>
      <p>
        A vendor-independent, atomic security architecture built around <strong>hypervisor isolation</strong> (pKVM / Xen profiles), <strong>eBPF-LSM enforcement</strong>, and dynamic <strong>S-Groups</strong> — decoupling security updates from OS vendor lifecycles.
      </p>
      <p>
        <!-- Point to your SCL specs repo once published -->
        <a href="https://github.com/rc-foundry"><strong>Architecture &amp; RFCs (coming soon) →</strong></a>
      </p>
    </td>
  </tr>
</table>

---

## Repository Architecture

Because GitHub displays organization repositories as a flat list, **RC-Foundry** uses a consistent `kebab-case` prefix taxonomy (`<prefix>-<project>`). Each name immediately signals its division and domain:

| Prefix | Division | Scope | Status |
| :--- | :--- | :--- | :--- |
| **`rcs-*`** | **RCSystems** | Custom OS builds, playbooks, and interactive setup wrappers *(Windows, Android, Linux)* | ![Active](https://img.shields.io/badge/Active-059669?style=flat-square) |
| **`scl-*`** | **SCL** | Security Center Layer specs, hypervisor isolation, and eBPF-LSM enforcement components | ![Spec & R&D](https://img.shields.io/badge/Spec%20%26%20R%26D-d97706?style=flat-square) |
| **`rck-*`** | **RCKernels** | Custom Linux/Android kernels and virtualization-oriented configurations *(KVM / Xen)* | ![Planned](https://img.shields.io/badge/Planned-52525b?style=flat-square) |
| **`rct-*`** | **RCTools** | Build pipelines, kernel build helpers *(`rct-kbh`)*, and engineering CLI utilities | ![Planned](https://img.shields.io/badge/Planned-52525b?style=flat-square) |
| **`rcl-*`** | **RCLabs** | Standalone prototypes, experimental concepts, and AI-assisted tools | ![Experimental](https://img.shields.io/badge/Experimental-7c3aed?style=flat-square) |

---

## Foundry Philosophy

> **01 · Working, Optimized Software for Everyday Use**  
> Every branch aims to deliver practical, well-tuned software that improves how people interact with their devices — cutting friction, bloat, and wasted time.

> **02 · Respect for User Trust & Choice**  
> Users give a project its right to exist through their trust. We honor that choice by keeping things transparent: clear warnings, honest maturity labels, and full respect for user control.

> **03 · Open-Source First, Accessible in One Place**  
> We actively replace proprietary workarounds with clean, reproducible open-source tools — and gather reliable open-source solutions under one roof so users don't have to hunt across the web for alternatives.

> **04 · Open to Builders, Testers & Ideas**  
> **RC-Foundry** is designed as a collaborative space where developers and volunteers can contribute, test early builds, or build their own personal and commercial ideas on top of shared open concepts.

---

> **Early-Stage Notice & Contributing:** **RC-Foundry** is an actively growing independent workshop, and many branches are still in **alpha / R&D** stages (`Active`, `Spec & R&D`, `Planned`, `Experimental`). We are upfront about rough edges so users know what to expect before trying anything. Ideas, bug reports, testing help, and pull requests are always welcome.

<div align="center">
  <sub><strong>RC-Foundry</strong> · Forging open concepts into practical software.</sub>
</div>
