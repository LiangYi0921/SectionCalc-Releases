<p align="center">
  <img src="images/logo.png" alt="SectionCalc Logo" width="128" />
</p>

<h1 align="center">SectionCalc</h1>

<p align="center">
  <strong>High-Precision Engineering Cross-Section Property, FEM Torsion &amp; Capacity Calculator</strong><br/>
  <strong>高精度工程截面特性、有限元扭转与承载力计算软件</strong>
</p>

<p align="center">
  <a href="https://github.com/LiangYi0921/SectionCalc-Releases/releases">
    <img src="https://img.shields.io/badge/Version-v1.2.0-0ea5e9?style=flat-square" alt="Version v1.2.0" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-22c55e?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Database-69%2C670%20Steel%20Profiles-f59e0b?style=flat-square" alt="Steel Library" />
  <img src="https://img.shields.io/badge/Verified-ANSYS%202024%20R2%20MAPDL-8b5cf6?style=flat-square" alt="ANSYS Verified" />
</p>

---

## Download / 下载

Pre-built standalone binaries (including the offline **69,670-profile** international steel database `section_library.db`) are published on the **[Releases](https://github.com/LiangYi0921/SectionCalc-Releases/releases)** page:

| Platform | Package | Quick Start |
|---|---|---|
| **Windows x64** | `SectionCalc_v1.2.0_Win64_Portable.zip` (~11.5 MB) | Unzip and double-click `SectionCalc.exe` (Native Win32 + DirectX 11, no installation needed). |
| **macOS (Apple Silicon)** | `SectionCalc-macOS-arm64.dmg` (~12 MB) | Open `.dmg`, drag `SectionCalc.app` to `Applications`. If Gatekeeper prompts on first launch, run once in Terminal:<br/>`xattr -cr /Applications/SectionCalc.app` |
| **Linux x86_64** | `SectionCalc-linux-x86_64.tar.gz` (~11 MB) | Extract and run `./SectionCalc` (`section_library.db` is bundled next to the binary).<br/>Ubuntu/Debian runtime libs: `sudo apt install libglfw3 libsqlite3-0 libpng16-16` |

---

## Screenshots / 软件界面

### Steel Library & St. Venant FEM Torsion (English / 中文)
<p align="center">
  <img src="images/steel_en.png" alt="SectionCalc Steel Library (EN)" width="49%" />
  <img src="images/steel_zh.png" alt="SectionCalc Steel Library (ZH)" width="49%" />
</p>

### Composite / RC Sections (2D P-M & 3D P-M-M) & Aluminum Extrusions
<p align="center">
  <img src="images/composite_en.png" alt="Composite and RC Sections" width="49%" />
  <img src="images/aluminum_en.png" alt="Aluminum Extrusion Profiles" width="49%" />
</p>

---

## Key Features / 核心功能

### 1. International Steel Section Library (Offline)
- Built-in SQLite catalog (`section_library.db`): **807 series, 69,670 profiles, 26 countries, 204 standards**, and 10 shape categories — works 100% offline out of the box.
- Includes latest Chinese standards (**GB/T 11263-2024**, **GB/T 6728-2025**, **GB/T 50018-2025**), **AISC**, **Eurocode / EN**, **BS**, **JIS**, **AS/NZS**, and more.
- **SmartSection Parametric Syntax**: type expressions like `BH400*200*8*12`, `BOX300*300*12`, `CHS200*10` for instant generation.

### 2. Extended Engineering Section Generators
- **Lattice Columns (13 types)**: 2/3/4-limb laced/battened columns with GB 50017 converted slenderness.
- **Concrete-Steel Composite & RC (12 types)**: Circular / Rectangular / Double-Skin / Octagonal CFST, SRC Encased H & Cross-H, PECC Column, Composite T-Beam, Double Steel Plate Shear Wall, RC Rectangular / Circular Columns & T-Beam — with automatic/custom rebar layouts, **2D P-M interaction curves**, **3D P-M-M failure surfaces**, and **conforming multi-material FEM torsion**.
- **Cold-Formed Steel & Corrugated Sheets (18 types)**: Lipped C, Plain U, Z, Sloped-Lip Z, Sigma, Hat/Omega, Double-C, Cold-Formed Angle, Trapezoidal / Re-entrant / Sinusoidal / Standing-Seam / Cellular decks with Winter effective-width local buckling checks.
- **Aluminum Alloy Extrusions (11 types)**: T-Slot frames, Curtain-Wall mullions, Heatsinks, Extruded I/C/L/T/Z/Tubes across 6 structural aluminum alloys.

### 3. High-Precision Mechanics & Built-in 2D FEM Engine (`v1.2.0`)
- **Exact Analytical Geometry**: Green's-theorem line/arc boundary integration for $A, I_x, I_y, I_{xy}, I_u, I_v, W, Z_p, S$.
- **Built-in Conforming 2D Mesher**: Powered by `Clipper2` + `CDT` + Ruppert quality refinement (zero external DLLs, fast 5–60 ms meshing).
- **Quadratic P2 FEM St. Venant Torsion**: 6-node quadratic triangles + 6-point Gauss quadrature + `Eigen::SimplicialLDLT` sparse solver for $J, C_w, W_t$, shear center $(x_s, y_s)$, warping function $\omega$, and 14 scalar/vector/principal-stress contour visualizations.

### 4. Design Code Checks & Professional Reports
- **Capacity & DCR Evaluation**: **GB 50017 / GB 50429**, **AISC 360 LRFD**, and **Eurocode 3 / 9**.
- **CAD & Document Export**:
  - **AutoCAD AC1018 DXF** import & export (TrueColor field contours, concrete hatch, material layers)
  - **Vector SVG** with smooth field contours & colorbar
  - **Word (`.docx`) & Native PDF Calculation Reports** with embedded field contours, vector flow plots, 2D P-M curves, and 3D P-M-M surfaces
  - One-click copyable **TSV / Markdown / JSON** tables
- **Modern Bilingual UI**: English / 中文, 6 themes (Dark CAD, Light, System, etc.), Retina/HiDPI scaling, hover-wheel dropdowns, and keyboard table navigation.

---

## ANSYS 2024 R2 MAPDL Verification Summary (`v1.2.0`)

Verified directly against **ANSYS 2024 R2 MAPDL** (`MESH200` + `SECTYPE,BEAM,MESH` for homogeneous profiles, and 3D `SOLID186` free-warping multi-material models for composite torsional rigidity $GJ_{\text{eff}}$):

### Homogeneous Steel & CFS Profiles (St. Venant $J$ & Warping $C_w$)

| Section | $J$ SectionCalc (mm⁴) | $J$ ANSYS 24.2 (mm⁴) | $J$ Diff | $C_w$ Diff | Status |
|---|---:|---:|---:|---:|---|
| Rolled H `HW200×200` (r=13) | 2.9846e+05 | 2.9900e+05 | -0.180% | +0.014% | PASS |
| Welded `BH400×200×8×12` | 2.9111e+05 | 2.9099e+05 | +0.042% | -0.004% | PASS |
| Welded `BOX300×300×12` | 2.9242e+08 | 2.9238e+08 | +0.014% | +0.580% | PASS |
| `CHS 200×10` | 5.4005e+07 | 5.4020e+07 | -0.028% | ~0 | PASS |
| Channel `C200×73×7×11` | 8.9108e+04 | 8.9204e+04 | -0.107% | -0.004% | PASS |
| Equal Angle `L100×100×10` | 6.6493e+04 | 6.6554e+04 | -0.092% | +0.029% | PASS |
| CFS Lipped `C200×70×20×2.0` | 994.88 | 995.00 | -0.012% | -0.001% | PASS |

### Multi-Material Composite & RC Sections (Torsional Rigidity $GJ_{\text{eff}}$)

| Composite Section | $GJ_{\text{eff}}$ SectionCalc (kN·m²) | $GJ_{\text{eff}}$ ANSYS 24.2 (kN·m²) | Diff | Status |
|---|---:|---:|---:|---|
| Circular CFST `D400×12` | 70,198.0 | 70,231.1 | -0.047% | PASS |
| Circular CFST `D400×12 + 8d20` | 71,266.0 | 71,312.5 | -0.065% | PASS |
| Rectangular CFST `500×500×14` | 232,680.0 | 232,737.4 | -0.025% | PASS |
| Double-Skin CFST `500×12 / 250×8` | 156,310.0 | 156,952.9 | -0.410% | PASS |
| Octagonal CFST `D400×12` | 76,076.0 | 76,076.7 | -0.001% | PASS |
| SRC Encased H `600×600 + H350×250` | 259,250.0 | 259,276.5 | -0.010% | PASS |
| SRC Cross-H `600×600` | 268,360.0 | 268,430.0 | -0.026% | PASS |
| PECC Column `H400×300×12×18` | 36,208.0 | 36,209.2 | -0.003% | PASS |
| Composite T-Beam `1500×120 + H400` | 12,985.0 | 13,006.4 | -0.165% | PASS |
| Double Steel Plate Wall `1000×300×12` | 187,880.0 | 187,875.5 | +0.002% | PASS |
| RC Rect Column `500×500 + 12d20` | 122,200.0 | 122,231.4 | -0.026% | PASS |

---

## Feedback & Contact / 反馈与联系

- **Bug Reports / Feature Requests**: Open an [Issue](https://github.com/LiangYi0921/SectionCalc-Releases/issues)
- **Author / 作者**: LiangYi · Hangzhou (梁意 · 杭州)
- **Email / 邮箱**: `16848615@qq.com`
