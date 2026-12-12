<p align="center">
  <img src="images/logo.png" alt="SectionCalc Logo" width="128" />
</p>

<h1 align="center">SectionCalc</h1>

<p align="center">
  <strong>高精度工程截面特性、有限元扭转与承载力计算软件</strong><br/>
  <strong>High-Precision Engineering Cross-Section Property, FEM Torsion &amp; Capacity Calculator</strong>
</p>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/LiangYi0921/SectionCalc-Releases/releases">
    <img src="https://img.shields.io/badge/版本-v1.2.1-0ea5e9?style=flat-square" alt="版本 v1.2.1" />
  </a>
  <img src="https://img.shields.io/badge/平台-Windows%20%7C%20macOS%20%7C%20Linux-22c55e?style=flat-square" alt="平台" />
  <img src="https://img.shields.io/badge/型钢库-69%2C670%20种规格-f59e0b?style=flat-square" alt="型钢库" />
  <img src="https://img.shields.io/badge/精度验证-ANSYS%202024%20R2%20MAPDL-8b5cf6?style=flat-square" alt="ANSYS 验证" />
</p>

---

## 下载与快速开始

各平台绿色独立安装包（均内置离线 **69,670 种规格** 国际型钢数据库 `section_library.db`）请前往 **[Releases 发布页](https://github.com/LiangYi0921/SectionCalc-Releases/releases)** 下载：

| 平台 | 安装包 | 运行方式 |
|---|---|---|
| **Windows x64** | `SectionCalc_v1.2.1_Win64_Portable.zip` (~11.5 MB) | 解压后直接双击 `SectionCalc.exe` 即可运行（原生 Win32 + DirectX 11，免安装）。 |
| **macOS (Apple Silicon)** | `SectionCalc-macOS-arm64.dmg` (~12 MB) | 打开 `.dmg`，将 `SectionCalc.app` 拖入 `应用程序 (Applications)`。首次启动如遇系统 Gatekeeper 拦截，在终端执行一次：<br/>`xattr -cr /Applications/SectionCalc.app` |
| **Linux x86_64** | `SectionCalc-linux-x86_64.tar.gz` (~11 MB) | 解压后运行 `./SectionCalc`（已内置 `section_library.db`）。<br/>Ubuntu/Debian 运行库：`sudo apt install libglfw3 libsqlite3-0 libpng16-16` |

---

## 软件界面

### 中文界面
<p align="center">
  <img src="images/app_zh.png" alt="SectionCalc 主界面 (中文)" width="100%" />
</p>

### English Interface
<p align="center">
  <img src="images/app_en.png" alt="SectionCalc Main Window (English)" width="100%" />
</p>

---

## 核心功能

### 1. 离线国际型钢截面库
- 内置离线 SQLite 数据库（`section_library.db`）：涵盖 **807 个系列、69,670 种规格、26 个国家/地区、204 本规范**、10 大截面类别，开箱即用。
- 完整集成最新中国国标（**GB/T 11263-2024**、**GB/T 6728-2025**、**GB/T 50018-2025**）以及 **AISC**、**Eurocode / EN**、**BS**、**JIS**、**AS/NZS** 等国际标准。
- **SmartSection 参数化语法**：直接输入 `BH400*200*8*12`、`BOX300*300*12`、`CHS200*10` 等表达式即可即时生成截面。

### 2. 四大扩展工程截面生成器
- **格构柱（13 类）**：双肢/三肢/四肢缀条/缀板格构柱，自动计算 GB 50017 换算长细比。
- **混凝土/钢-混凝土组合截面（12 类）**：圆/方/矩形钢管混凝土（CFST）、中空夹层钢管混凝土、八边形 CFST、型钢混凝土柱（SRC 实腹/十字 H）、部分包覆钢-混凝土组合柱（PECC）、钢-混凝土组合 T 形梁、双钢板混凝土组合剪力墙、钢筋混凝土矩形/圆形柱及 T 形梁 — 支持自动/自定义配筋、**二维 P-M 相关曲线**、**三维 P-M-M 屈服曲面**及**共形多材料有限元扭转**。
- **冷弯薄壁型钢与压型钢板（18 类）**：卷边/无卷边槽钢、Z 型钢、斜卷边 Z、Sigma、礼帽型、冷弯角钢、开口/闭口楼承板与直立锁边板，支持 Winter 有效宽度法局部屈曲验算。
- **铝合金挤压型材（11 类）**：工业 T 型槽铝材、幕墙立柱、多齿散热器及标准挤压 I/C/L/T/Z/管材，内置 6 种结构铝合金牌号。

### 3. 自研内置 2D 有限元与高精度力学求解器（`v1.2.1`）
- **精确解析几何积分**：基于格林公式对直线与圆弧边界精确积分，计算 $A, I_x, I_y, I_{xy}, I_u, I_v, W, Z_p, S$。
- **内置共形 2D 网格引擎**：采用 `Clipper2` + `CDT` + Ruppert 质量加密算法（零外部 DLL 依赖，单截面 5–60 ms 极速剖分）。
- **二次 P2 圣维南扭转有限元**：6 节点二次三角形单元 + 6 点高斯积分 + `Eigen::SimplicialLDLT` 稀疏直接求解器，精确求解自由扭转常数 $J$、翘曲常数 $C_w$、抗扭模量 $W_t$、剪切中心 $(x_s, y_s)$、翘曲函数 $\omega$ 及 14 种标量/矢量/主应力场云图。

### 4. 规范承载力验算与专业报告导出
- **多规范承载力与应力比 (DCR) 验算**：支持 **GB 50017 / GB 50429**、**AISC 360 LRFD**、**Eurocode 3 / 9**。
- **CAD 与文档导出**：
  - **AutoCAD AC1018 DXF** 导入与导出（真彩色应力云图、混凝土填充、分图层管理）
  - **矢量 SVG**（含平滑云图与色阶条）
  - **Word (`.docx`) 与原生 PDF 计算书**（自动嵌入平滑场云图、流场矢量图、二维 P-M 曲线及三维 P-M-M 曲面）
  - 一键复制 **TSV（Excel）/ Markdown / JSON** 格式数据表
- **现代双语界面**：中英一键切换、6 套配色主题、Retina/高 DPI 自适应缩放、下拉框滚轮切换、数据表上下键快速浏览。

---

## ANSYS 2024 R2 MAPDL 精度对比验证（`v1.2.1`）

与本地 **ANSYS 2024 R2 MAPDL** 直接独立验证（均质截面采用 `MESH200` + `SECTYPE,BEAM,MESH`，多材料组合截面采用三维 `SOLID186` 自由翘曲模型求解有效抗扭刚度 $GJ_{\text{eff}}$）：

### 均质钢与冷弯薄壁截面（圣维南扭转 $J$ 与翘曲 $C_w$）

| 截面 | $J$ SectionCalc (mm⁴) | $J$ ANSYS 24.2 (mm⁴) | $J$ 误差 | $C_w$ 误差 | 结论 |
|---|---:|---:|---:|---:|---|
| 热轧 H 型钢 `HW200×200` (r=13) | 2.9846e+05 | 2.9900e+05 | -0.180% | +0.014% | 通过 |
| 焊接 H 型钢 `BH400×200×8×12` | 2.9111e+05 | 2.9099e+05 | +0.042% | -0.004% | 通过 |
| 焊接箱形 `BOX300×300×12` | 2.9242e+08 | 2.9238e+08 | +0.014% | +0.580% | 通过 |
| 圆管 `CHS 200×10` | 5.4005e+07 | 5.4020e+07 | -0.028% | ~0 | 通过 |
| 槽钢 `C200×73×7×11` | 8.9108e+04 | 8.9204e+04 | -0.107% | -0.004% | 通过 |
| 等边角钢 `L100×100×10` | 6.6493e+04 | 6.6554e+04 | -0.092% | +0.029% | 通过 |
| 冷弯卷边槽钢 `C200×70×20×2.0` | 994.88 | 995.00 | -0.012% | -0.001% | 通过 |

### 多材料组合与钢筋混凝土截面（有效抗扭刚度 $GJ_{\text{eff}}$）

| 组合截面 | $GJ_{\text{eff}}$ SectionCalc (kN·m²) | $GJ_{\text{eff}}$ ANSYS 24.2 (kN·m²) | 误差 | 结论 |
|---|---:|---:|---:|---|
| 圆钢管混凝土 `D400×12` | 70,198.0 | 70,231.1 | -0.047% | 通过 |
| 圆钢管混凝土 `D400×12 + 8d20` | 71,266.0 | 71,312.5 | -0.065% | 通过 |
| 方钢管混凝土 `500×500×14` | 232,680.0 | 232,737.4 | -0.025% | 通过 |
| 中空夹层钢管混凝土 `500×12 / 250×8` | 156,310.0 | 156,952.9 | -0.410% | 通过 |
| 八边形钢管混凝土 `D400×12` | 76,076.0 | 76,076.7 | -0.001% | 通过 |
| 型钢混凝土柱 `SRC 600×600 + H350×250` | 259,250.0 | 259,276.5 | -0.010% | 通过 |
| 十字型钢混凝土柱 `SRC Cross-H 600×600` | 268,360.0 | 268,430.0 | -0.026% | 通过 |
| 部分包覆组合柱 `PECC H400×300×12×18` | 36,208.0 | 36,209.2 | -0.003% | 通过 |
| 钢-混凝土组合 T 形梁 `1500×120 + H400` | 12,985.0 | 13,006.4 | -0.165% | 通过 |
| 双钢板混凝土剪力墙 `1000×300×12` | 187,880.0 | 187,875.5 | +0.002% | 通过 |
| 钢筋混凝土矩形柱 `500×500 + 12d20` | 122,200.0 | 122,231.4 | -0.026% | 通过 |

---

## 反馈与联系

- **问题反馈 / 功能建议**：提交 [GitHub Issue](https://github.com/LiangYi0921/SectionCalc-Releases/issues)
- **作者**：梁意 · 杭州 (LiangYi · Hangzhou)
- **联系邮箱**：`16848615@qq.com`
