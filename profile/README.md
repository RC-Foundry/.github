<div align="center">

<!-- Optional: replace this block with an SVG/PNG banner once you upload your SVG assets -->
<!-- <img src="./assets/banner.svg" alt="RC-Foundry" width="100%" /> -->

<br />

<img src="https://img.shields.io/badge/RC--FOUNDRY-SYSTEMS%20WORKSHOP-2563EB?style=for-the-badge&labelColor=0F1117" alt="RC-Foundry" />

<h1>RC-Foundry</h1>

> 🚧 Organization Setup in Progress (Administrator: [@aiiii01](https://github.com/aiiii01))
>
> Welcome! Our GitHub organization is currently in the initial setup phase as we configure repositories, permissions, licensing, and workflows.
> Since the infrastructure is still taking shape, some automated notifications or standard processes may not be fully active yet. For questions, access requests, or licensing inquiries, please reach out to maintainers directly.

<p>
  <strong>Independent Software Workshop &amp; Repository of Concepts</strong><br />
  <sub>OS customization · Custom kernels · Build automation · Independent security · Experimental R&amp;D</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/Model-Open--Source%20%26%20Source--Available-181C26?style=flat-square&labelColor=0F1117" alt="Model" />
  <img src="https://img.shields.io/badge/Ethos-Transparency%20%26%20User%20Choice-181C26?style=flat-square&labelColor=0F1117" alt="Ethos" />
  <img src="https://img.shields.io/badge/Naming-kebab--case%20prefixes-181C26?style=flat-square&labelColor=0F1117" alt="Naming" />
</p>

</div>

---

## About

**RC-Foundry** *(evolved from Repository of Concepts)* is an independent software workshop and curated hub of system software, OS configurations, and engineering concepts — spanning both **open-source** and **source-available** repositories. Its goal is straightforward: give users a cleaner, faster, and more controllable experience with the digital world, and give builders transparent, reproducible foundations to study and extend.

---

## Flagship Initiatives

> **Licensing in Progress**
>
> The RC-Foundry licensing package (license, CLA, notices and licensing map) is still being drafted. Until it is finalized, no repository links are available and the draft documents grant no rights. See the [draft licensing map](https://github.com/rc-foundry/.github/blob/main/LICENSE-MAP-draft.md) for the current draft status.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><code>rcs-windows</code></h3>
      <p>
        <img src="https://img.shields.io/badge/Status-Active-059669?style=flat-square&labelColor=0F1117" alt="Active" />
        <img src="https://img.shields.io/badge/Division-RCSystems-181C26?style=flat-square&labelColor=0F1117" alt="RCSystems" />
        <img src="https://img.shields.io/badge/License-CC%20BY--SA%204.0-2563EB?style=flat-square&labelColor=0F1117" alt="CC BY-SA 4.0" />
      </p>
      <p>
        A ReviOS-based <strong>AME Wizard playbook</strong> with extra debloating and an interactive setup wrapper — pick the apps and components you need and let them configure themselves with minimal effort.
      </p>
      <p>
        <!-- Link disabled while the licensing package is in draft:
        <a href="https://github.com/rc-foundry/rcs-windows"><strong>Explore repository →</strong></a>
        -->
        <em>Repository link will be published once the licensing package is finalized.</em>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><code>scl-*</code> · Security Center Layer</h3>
      <p>
        <img src="https://img.shields.io/badge/Status-Spec%20%26%20R%26D-d97706?style=flat-square&labelColor=0F1117" alt="Spec & R&D" />
        <img src="https://img.shields.io/badge/Division-SCL-181C26?style=flat-square&labelColor=0F1117" alt="SCL" />
        <img src="https://img.shields.io/badge/License-Hybrid%20(Per--Repo)-181C26?style=flat-square&labelColor=0F1117" alt="Hybrid License" />
      </p>
      <p>
        A vendor-independent, atomic security architecture built around <strong>hypervisor isolation</strong> (pKVM / Xen profiles), <strong>eBPF-LSM enforcement</strong>, and dynamic <strong>S-Groups</strong> — decoupling security updates from OS vendor lifecycles.
      </p>
      <p>
        <a href="https://github.com/rc-foundry"><strong>Architecture &amp; RFCs (coming soon) →</strong></a>
      </p>
    </td>
  </tr>
</table>

---

## Repository Architecture

Because GitHub displays organization repositories as a flat list, **RC-Foundry** uses a consistent `kebab-case` prefix taxonomy (`<prefix>-<project>`). Each name immediately signals its division and domain:

| Prefix | Division | Scope | Typical License | Status |
| :--- | :--- | :--- | :--- | :--- |
| **`rcs-*`** | **RCSystems** | Custom OS builds, playbooks, and system configurations *(Windows, Android, Linux)* | Upstream / OSS *(e.g. `CC BY-SA 4.0`, `Apache-2.0`)* | ![Active](https://img.shields.io/badge/Active-059669?style=flat-square) |
| **`scl-*`** | **SCL** | Security Center Layer specs, hypervisor isolation, eBPF-LSM & userspace components | Hybrid *(Kernel/BPF: `GPL-2.0`; Userspace/Specs: `RCF-SAL-1.0-draft`)* | ![Spec & R&D](https://img.shields.io/badge/Spec%20%26%20R%26D-d97706?style=flat-square) |
| **`rck-*`** | **RCKernels** | Custom Linux/Android kernels and virtualization configurations *(KVM / Xen)* | `GPL-2.0-only` *(Linux / Xen upstream)* | ![Planned](https://img.shields.io/badge/Planned-52525b?style=flat-square) |
| **`rct-*`** | **RCTools** | Build pipelines, kernel build helpers *(`rct-kbh`)*, setup hubs, and CLI/GUI utilities | `RCF-SAL-1.0-draft` *(Source-Available)* | ![Planned](https://img.shields.io/badge/Planned-52525b?style=flat-square) |
| **`rcl-*`** | **RCLabs** | Standalone prototypes, experimental concepts, and AI-assisted tools | `RCF-SAL-1.0-draft` *(Source-Available)* | ![Experimental](https://img.shields.io/badge/Experimental-7c3aed?style=flat-square) |

---

## Foundry Philosophy

> **01 · Working, Optimized Software for Everyday Use**  
> Every branch aims to deliver practical, well-tuned software that improves how people interact with their devices — cutting friction, bloat, and wasted time.

> **02 · Respect for User Trust & Choice**  
> Users give a project its right to exist through their trust. We honor that choice by keeping things transparent: clear warnings, honest maturity labels, inspectable source code, and full respect for user control.

> **03 · Open & Inspectable by Default**  
> We actively replace opaque proprietary workarounds with clean, reproducible, inspectable code — combining standard open-source foundations with RC-Foundry source-available licensing where appropriate.

> **04 · Open to Builders, Testers & Ideas**  
> **RC-Foundry** is designed as a collaborative space where developers and volunteers can contribute, test early builds, and build noncommercial projects on top of shared concepts. Commercial use or custom integration of `RCF-SAL-1.0-draft` projects is available under separate written agreements.

---

## License

> **DRAFT — NOT IN EFFECT.** All licensing documents in this repository are drafts. They grant no rights, are not operative licenses or agreements and may change without notice.

RC-Foundry is the publishing name of the individual project administrator, not a separate legal entity. [RCF-SAL 1.0-draft](https://github.com/rc-foundry/.github/blob/main/LICENSE-draft) is source-available, not OSI open source. It applies only to designated Covered Software. Check each repository's `LICENSE-draft`, `NOTICE-draft.md` and `LICENSE-MAP-draft.md` (or the organization defaults in [NOTICE](https://github.com/rc-foundry/.github/blob/main/NOTICE-draft.md) and [LICENSE-MAP](https://github.com/rc-foundry/.github/blob/main/LICENSE-MAP-draft.md)) for component boundaries. Independent open source rights remain intact.

- Comply fully with all applicable SAL conditions or obtain a written Separate Agreement for departures. Commercial use of Covered Software, including internal business deployment, monetized services and commercial SaaS requires prior authorization. See Sections 4 and 7 for narrow permissions and exceptions.
- Qualifying personal, educational, research, nonprofit and voluntary activities are governed by Section 4. Compatible combinations are allowed for permitted noncommercial purposes only. A combination cannot relicense covered files.
- Covered files and modifications remain under SAL when shared under the public grant. Public executable releases require simultaneous public corresponding source and at least 12 months of availability after last distribution of each version. Modified network services must offer source under Section 5.5.
- Official public releases must remain publicly source-readable, including after public relicensing. This does not require publication of private customer products or promise future releases. See Sections 7.2–7.4.
- [Contributors](https://github.com/rc-foundry/.github/blob/main/CONTRIBUTING-draft.md) retain ownership. Project-controlled contributions require a non-exclusive [RCF-CLA 1.0-draft](https://github.com/rc-foundry/.github/blob/main/CLA/RCF-CLA-1.0-draft.md); upstream components follow upstream rules.

---

> **Early-Stage Notice & Contributing:** **RC-Foundry** is an actively growing independent workshop, and many branches are still in **alpha / R&D** stages (`Active`, `Spec & R&D`, `Planned`, `Experimental`). Ideas, bug reports, testing help, and pull requests are welcome — please review our [Contributing Guide & CLA](https://github.com/rc-foundry/.github/blob/main/CONTRIBUTING-draft.md) before submitting PRs.


<div align="center">
  <sub><strong>RC-Foundry</strong> · Forging open concepts into practical software.</sub>
</div>