# Venkateswara Fiber Technologies (VF Technologies)

> **Powering a Better Tomorrow.**  
> High-precision backend telecom engineering, OSP fiber planning, and structural network deployment solutions for US broadband operators, utility cooperatives, and turnkey contractors.

[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-r160-black?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-014BAA?style=flat-square)](#)
[![Theme](https://img.shields.io/badge/Palette-Royal%20Blue%20%7C%20Light%20Cream-014BAA?style=flat-square)](#design-system--palette)

---

## 1. Overview

**Venkateswara Fiber Technologies Private Limited (VF Technologies)** is a specialized telecommunications engineering partner delivering backend design, spatial data analysis, and structural validation for the broadband infrastructure that powers modern North American connectivity. 

Operating from **Madhapur, Hyderabad, India** with dedicated time-zone alignment for US telecom clients, VF Technologies bridges the gap between field surveys and construction readiness. We translate raw photogrammetry, field measurements, and GIS spatial data into permit-approved construction packages, utility-compliant make-ready designs, and NESC Grade B/C certified pole loading digital twins.

This digital platform unites:
- A scoped, high-performance **Three.js WebGL 3D canvas** with interactive slide-based telemetry.
- An editorial, conversion-focused **Liquid-Glass B2B architecture** designed specifically for telecom procurement officers and engineering directors.
- Dedicated multi-page specifications for four core disciplines: Research & Permitting, Design/Drafting, OSP Fiber, and Pole Loading Analysis.

---

## 2. Why It Exists

Modern broadband expansion—driven by federal initiatives (BEAD, RDOF) and private 10G FTTH rollouts—faces severe engineering bottlenecks in the US:
- **Make-Ready Queues & Utility Backlogs**: Joint-use pole attachment requests often stall due to improper clearance calculations and structural rejections.
- **Overnight Engineering Turnarounds**: US field crews collecting daytime photogrammetry need processed make-ready analysis and AutoCAD packages ready for staking by the following morning.
- **Complex Permitting Jurisdictions**: Navigating state DOT, municipal right-of-way (ROW), railroad, and joint-use utility regulations requires precision research to eliminate permit re-submittals.
- **Rejection of Generic SaaS Templates**: Engineering directors and utility managers look for technical credibility, toolchain mastery, and tangible past performance—not superficial stock animations or generic marketing claims.

VF Technologies exists to eliminate these delivery constraints by acting as an overseas backend extension of US engineering teams, providing 100% QA-verified, construction-ready deliverables at scale.

---

## 3. Tech Stack

### Web & Platform Architecture
| Layer | Technologies |
|:---|:---|
| **Build & Tooling** | Vite 5.4+ with Rollup multi-page HTML bundling |
| **3D & WebGL Engine** | Three.js (r160+), Custom GLSL Shaders, Post-Processing Passes, Orbit Controls |
| **Motion & Interactivity** | Sakuga VFX (`<sakuga-button>`, `<sakuga-toast>`, `SakugaFX` spring/canvas effects), IntersectionObserver pausing, passive scroll bindings |
| **Styling & UI** | Custom Liquid-Glass design system, CSS Grid/Flexbox, `Space Grotesk` & `Playfair Display` typography |
| **Testing & Verification** | Automated Playwright Test Suite (`tests/`) covering cross-browser responsiveness and form logic |

### Telecom Engineering Ecosystem
The platform integrates and showcases our production engineering toolchain:
- **Frontier**: Field asset capture, pole reconnaissance, existing attachment documentation, and route verification.
- **Katapult Pro**: Photogrammetry processing, mid-span clearance auditing, pole attachment modeling, and make-ready workflows.
- **AutoCAD**: High-precision Construction Drawing (CD) packages, strand maps, traffic control plans, and permit schematics.
- **O-Calc Pro**: 3D structural digital twin modeling, wind/ice load vector calculations, and NESC Grade B/C certifications.
- **QGIS**: Geospatial fiber route analysis, parcel boundary validation, municipal GIS overlay, and spatial network inventory mapping.
- **ARAMIS**: Automated telecommunication route asset management, infrastructure inventory, and OSP strand mapping workflow integration.
- **FROG**: End-to-end fiber network engineering documentation, CAD design drafting, and broadband route deployment plansets.

---

## 4. Architecture

### 7-Stage Procurement Page Sequence
```
┌────────────────────────────────────────────────────────┐
│  01. Sticky Liquid-Glass Navbar + Sakuga VFX Buttons   │
├────────────────────────────────────────────────────────┤
│  02. Scoped 3D Three.js Hero Canvas & Telemetry Slides │
├────────────────────────────────────────────────────────┤
│  03. Know Our Company (#about) — Executive Story       │
├────────────────────────────────────────────────────────┤
│  04. Our Services Matrix (#services) — 4 Disciplines   │
├────────────────────────────────────────────────────────┤
│  05. Impact & Metrics Strip (#metrics) — Animated Telemetry│
├────────────────────────────────────────────────────────┤
│  06. Engineering Toolchain (#technology) — 7 Platforms │
├────────────────────────────────────────────────────────┤
│  07. Testimonials & Direct RFQ Contact Form            │
├────────────────────────────────────────────────────────┤
│  08. Executive Footer & Back-to-Top Floating Control   │
└────────────────────────────────────────────────────────┘
```

### Directory Structure
```
vfiber-ltd/
├── index.html                     # Primary 7-section single-page conversion application
├── services/                      # Dedicated technical review sub-pages
│   ├── research-permitting.html   # 01 // Research & Permitting specifications
│   ├── design-drafting.html       # 02 // Design / Drafting CD specifications
│   ├── osp-fiber.html             # 03 // OSP Fiber & FTTH architecture
│   └── pole-loading-analysis.html # 04 // O-Calc Pro structural engineering
├── public/
│   ├── button.js                  # Sakuga VFX primary/secondary button web component
│   ├── toast.js                   # Sakuga VFX status toast web component
│   ├── partners/                  # High-resolution toolchain logos (QGIS, ARAMIS, FROG, etc.)
│   ├── services/                  # Deliverables & service reference assets
│   ├── testimonials/              # Client leadership imagery
│   └── videos/                    # Synchronized hero telemetry background reels
├── src/
│   ├── config/
│   │   ├── siteMetrics.js         # Single source of truth for all contact info & metrics
│   │   ├── galleryManifest.js     # 7-stage engineering gallery items
│   │   └── servicesData.js        # Detailed discipline deliverable specs
│   ├── chapters/                  # Modular Three.js 3D camera & scene chapters
│   ├── shaders/                   # GLSL shaders for fiber optic pulses & materials
│   ├── site.js                    # Core runtime: filters, dropdowns, forms, observer
│   └── scroll.js                  # Document scroll & virtual easing interpolation
└── tests/                         # Playwright automated verification suites
```

### Key Engineering Standards
1. **Native Document Scroll**: Strictly maintains `overflow-y: auto` on `body, html` for frictionless mousewheel, trackpad, and touch scrolling.
2. **WebGL Context Management**: Canvas is strictly scoped to `#hero-webgl-container` and pauses rendering via `IntersectionObserver` when scrolled off-screen to preserve 100% GPU resources.
3. **Single Source of Truth**: All dynamic values (phone numbers, addresses, emails, metrics targets) hydrate from `src/config/siteMetrics.js`.

---

## 5. Contributing

We welcome contributions from engineers, designers, and telecom specialists to expand features, documentation, and performance.

### Local Development Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/srinath9121/vfiber-ltd.git
   cd vfiber-ltd
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Start Local Development Server**:
   ```bash
   npm run dev
   ```
   Access the live environment at `http://localhost:5173`.

4. **Run Production Build Validation**:
   ```bash
   npm run build
   ```
   Ensures all multi-page entry points compile cleanly without Rollup or asset resolution errors.

5. **Execute Automated Test Suite**:
   ```bash
   npx playwright test
   ```

### Contribution Guidelines
- **Branches**: Create feature branches from `main` using descriptive naming (`feat/new-discipline-card`, `fix/navbar-mobile-drawer`).
- **Style Consistency**: Retain the dual-tone Royal Blue (`#014BAA`) and Light Cream (`#F8F3F0`) palette. Do not add arbitrary external UI libraries or unapproved SaaS templates.
- **Verification**: Always verify changes locally across both desktop and mobile viewports before opening a pull request.
- **Commits**: Follow conventional commit conventions (`feat:`, `fix:`, `style:`, `docs:`, `perf:`).

---

## License & Legal

&copy; 2026 **Venkateswara Fiber Technologies Private Limited (VF Technologies)**. All rights reserved.  
*Powering a Better Tomorrow.*
