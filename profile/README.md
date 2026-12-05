<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/axiskuhlii/.github/master/assets/axis_kuhlii_logo_light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/axiskuhlii/.github/master/assets/axis_kuhlii_logo_primary.svg" />
    <img src="https://raw.githubusercontent.com/axiskuhlii/.github/master/assets/axis_kuhlii_logo_primary.svg" alt="Axis Kuhlii" width="460" />
  </picture>
</p>

<h3 align="center">Rare by Nature. Open by Design.</h3>

<p align="center">
  An independent Android Custom ROM project built on the Android Open Source Project (AOSP),<br/>
  inspired by the Bawean Deer (<em>Axis kuhlii</em>) of Bawean Island, Indonesia.
</p>

---

## 1. Project Introduction

**Axis Kuhlii** (`axis_kuhlii`) is an open-source Android operating system initiative focused on delivering **Axis Kuhlii OS** — a clean, predictable, and well-engineered mobile experience.

Named after the critically endangered Bawean Deer (*Axis kuhlii*), endemic to Bawean Island in Gresik, East Java, Indonesia, the project draws inspiration from the species' agility, quiet resilience, and distinct Indonesian origin.

> **Disclaimer:** Axis Kuhlii is an independent software and Android engineering project. It is **not** a wildlife conservation organization and holds no official affiliation with wildlife authorities or conservation agencies.

---

## 2. Official Tagline

**Rare by Nature. Open by Design.**

---

## 3. Project Philosophy

Modern Android distributions often swing between two extremes: sterile stock builds lacking everyday ergonomics, or bloated forks packed with redundant toggles and unmaintainable patches.

Axis Kuhlii takes a disciplined middle path:
- **Purposeful engineering over feature count**: Every system modification must justify its maintenance cost across future AOSP rebases.
- **Clarity in architecture**: Upstream Android conventions stay intact where the build system expects them; custom components are isolated cleanly.
- **Transparency in status**: Planned work is never presented as shipped software.

---

## 4. Key Principles

- **Stability First** — Clean upstream tracking, predictable SELinux enforcement, and verifiable builds.
- **Minimalism** — Restraint in UI, settings hierarchy, and background services.
- **Performance & Efficiency** — Respect battery, memory, and scheduler behavior without placebo tweaks.
- **Privacy by Default** — Zero telemetry, transparent permission surfaces, and prompt security patch integration.
- **Open Collaboration** — Reproducible documentation, clear licensing compliance, and respectful attribution.

---

## 5. Project Status

| Area | Status | Notes |
|---|---|---|
| Brand Identity & Visual System | **Published** | Logos, color system, `Josefin Sans` typography, and guidelines defined |
| Governance & Compliance Policies | **Published** | Contributing, multi-license compliance, build/device/signing guides, and security policies published |
| AOSP Source Manifest & Base | **Active** | Android 17 (`lineage-24.0` / `android-17.0.0_r1` / `cp2a`) manifest, vendor media/RRO/sepolicy, and companion apps |
| Reference Device Bring-Up | **Active** | Xiaomi Redmi Note 8 (`ginkgo`) device tree published; remote compilation pending |
| Public ROM Builds / OTA | **Not Available** | No binary releases or download links exist at this stage |

---

## 6. Repository Directory

Organization-owned repositories follow lowercase `snake_case` naming with the `axis_kuhlii_` prefix:

| Repository | Purpose | Status |
|---|---|---|
| [`.github`](https://github.com/axiskuhlii/.github) | GitHub organization profile, brand assets, and community templates | Active |
| [`axis_kuhlii_documentation`](https://github.com/axiskuhlii/axis_kuhlii_documentation) | Brand identity, design guidelines, and public documentation | Active |
| [`axis_kuhlii_manifest`](https://github.com/axiskuhlii/axis_kuhlii_manifest) | Android source manifest and repository sync configuration | Active |
| [`axis_kuhlii_vendor`](https://github.com/axiskuhlii/axis_kuhlii_vendor) | Core vendor configuration, versioning, media, RRO, and build rules | Active |
| [`device_xiaomi_ginkgo`](https://github.com/axiskuhlii/device_xiaomi_ginkgo) | Xiaomi Redmi Note 8 (ginkgo) device tree | Active |
| [`axis_kuhlii_settings`](https://github.com/axiskuhlii/axis_kuhlii_settings) | Custom **Kuhlii Settings** (`dev.axiskuhlii.settings`) | Active |
| [`axis_kuhlii_updater`](https://github.com/axiskuhlii/axis_kuhlii_updater) | Custom **Kuhlii Updater** OTA client (`dev.axiskuhlii.updater`) | Active |
| [`axis_kuhlii_website`](https://github.com/axiskuhlii/axis_kuhlii_website) | Official project website and OTA metadata portal | Active |
| [`discussions`](https://github.com/axiskuhlii/discussions) | Community discussions, announcements, and project proposals | Active |

*Note: Upstream Android components (such as `packages/apps/Settings` or device/kernel repositories) retain standard Android naming conventions inside the source tree and manifest path mappings.*

---

## 7. Device Support Information

- **Supported Devices:** None officially released yet (initial bring-up target: Xiaomi Redmi Note 8 `ginkgo`).
- **Maintainer Roster:** `ginkgo` — `@rasvanjaya21` (Bring-Up); open applications via [maintainer application form](https://github.com/axiskuhlii/.github/blob/master/ISSUE_TEMPLATE/maintainer_application.yml).
- **Bring-Up Policy:** Device trees, common trees, vendor blobs, and kernel sources are accepted only after clean bring-up, SELinux `enforcing`, and hardware verification per `DEVICE_SUPPORT.md`.

---

## 8. Contribution Guidelines

Axis Kuhlii welcomes contributors across documentation, design, AOSP engineering, and future device maintenance.

- Review `CONTRIBUTING.md`, `BRAND_GUIDELINES.md`, and `LICENSE_POLICY.md` in `axis_kuhlii_documentation` before submitting pull requests.
- Keep commits atomic, properly attributed, and free of unverified third-party binaries or unlicensed cherry-picks.
- **Maintainer Contact:** https://github.com/orgs/axiskuhlii/discussions

---

## 9. Community Information

Project web, source, and community channels:

- **GitHub Organization:** https://github.com/axiskuhlii
- **Website:** https://axiskuhlii.github.io/axis_kuhlii_website/
- **Issue Tracker:** GitHub Issues on public repositories under https://github.com/axiskuhlii
- **Chat / Community Forum:** https://github.com/orgs/axiskuhlii/discussions
- **Telegram:** https://t.me/axiskuhliiofficial

---

## 10. License and Attribution Policy

Axis Kuhlii respects all upstream open-source licenses:

- **Project-original documentation, tooling, and custom Android Java/Kotlin components:** Apache License 2.0 (unless noted otherwise in the specific component).
- **Public documentation & wallpapers (`axis_kuhlii_documentation` `*.md`, `guidelines/`, `wallpapers/`):** Creative Commons Attribution-ShareAlike 4.0 (`CC BY-SA 4.0`); official brand marks (`logos/`, `icons/`, `social/`, `bootanimation/`) are licensed under `CC BY-ND 4.0` subject to `BRAND_GUIDELINES.md`.
- **Linux kernel and GPL-covered components:** GNU General Public License v2.0 (GPL-2.0) or the component's respective upstream license.
- **Third-party & upstream AOSP / ROM references:** Original copyright notices, `NOTICE` files, and license headers are strictly preserved. No third-party artwork, proprietary blobs, or documentation may be copied without explicit permission or license compatibility.

See [LICENSE_POLICY.md](https://github.com/axiskuhlii/axis_kuhlii_documentation/blob/master/LICENSE_POLICY.md) in `axis_kuhlii_documentation` for full compliance rules.
