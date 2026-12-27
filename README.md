# Particle Life 3D — Ultra

[中文](#中文简介) | [English](#english)

---

## 中文简介

**Particle Life 3D — Ultra** 是一个单文件、零外部依赖的 3D 粒子生命（人工生命 / 涌现行为）实时模拟网页应用。通过自定义 **K×K 物种作用力矩阵**（吸引 / 排斥）配合短程强排斥与空间阻尼，最高可让 **20,000 个粒子** 在三维空间中自发涌现出蛇群、共生细胞、螺旋星云、晶格、捕食生态等复杂生命形态。

### 效果预览

| 软边界 + 3D 晶体球（弹性边界膜形变） | 周期环绕 + 生物辉光 + 3D 流光尾迹（穿膜涟漪） |
| :---: | :---: |
| ![软边界与3D晶体球](./assets/preview-soft.png) | ![周期环绕与生物辉光](./assets/preview-wrap.png) |

### 核心特性

- **自适应 GPU 加速与无痛回退**
  - **WebGPU 全管线（优先）**：基于共享内存分块的 Compute Shader 并行物理计算 + `rgba16float` HDR + ACES Filmic 色调映射，自动过滤软件模拟适配器。
  - **CPU + WebGL2 / WebGL1（兜底）**：在不支持 WebGPU 或无硬件加速的设备上自动回退至 3D 空间网格 CPU 物理引擎与 WebGL2/WebGL1 渲染，保证低配与无独显电脑同样可用。
- **高精度连续子步积分**
  - 支持 `0.1× ~ 3.0×` 连续变速模拟，通过物理子步细分、指数阻尼缩放、合力软饱和与排斥核关联限速，消除低速跳帧与高密聚集团震荡。
- **交互式 3D 边界膜（48×48 细网格）**
  - **软边界**：粒子挤压边界时薄膜沿法线产生平滑弹性鼓包与应力光晕；提供从属开关 **硬限位 (0.99)** 控制是否允许粒子短暂冲出边界框。
  - **周期环绕**：粒子穿越边界时在穿出面与穿入面同步激起细微的相位穿透涟漪。
- **三种 3D 视觉风格**
  - `生物辉光`（叠加发光 + HDR 色调映射）、`3D 晶体球`（精确球面深度遮挡与高光）、`有机细胞`（半透细胞质与发光细胞壁），支持 3D 流光尾迹与背面淡出 8×8 空间网格。
- **生态预设与交互编辑**
  - 内置 7 套生态预设（游动蛇群、共生细胞、螺旋星云、分子晶格、捕食生态、轨道壳层、随机涌现）、4 套配色方案与 2~8 种粒子种类。
  - 规则矩阵支持左右拖拽微调与直接输入，支持一键生成 URL Hash 分享链接。

### 快速使用

直接用现代浏览器（推荐新版 Chrome / Edge / Safari）打开 [Particle Life 3D.html](./Particle%20Life%203D.html) 即可运行，无需构建或安装任何依赖。

### 快捷操作

| 操作 | 功能 |
| :--- | :--- |
| 左键拖拽 | 旋转 3D 视角 |
| 滚轮 / 双指捏合 | 缩放视角（支持拉近至内部观察） |
| 右键 / `Shift` + 拖拽 | 3D 引力牵引 |
| 双击画布 / `F` | 重置视角 |
| `空格` | 暂停 / 继续 |
| `R` | 随机生成新规则 |
| `V` | 切换视觉风格 |
| `T` | 开关 3D 流光尾迹 |
| `H` | 纯净观赏模式（隐藏界面） |

---

## English

**Particle Life 3D — Ultra** is a zero-dependency, single-file 3D Particle Life (artificial life & emergent behavior) simulator built for modern browsers. By defining a **K×K interaction matrix** (attraction / repulsion) paired with short-range core repulsion and spatial damping, up to **20,000 particles** self-organize in 3D space into lifelike structures such as swimming snakes, symbiotic cells, spiral nebulae, molecular lattices, and predator-prey ecosystems.

### Preview

| Soft Boundary + 3D Crystal Spheres (Elastic Membrane) | Periodic Wrap + Bio-Glow + 3D Trails (Portal Ripples) |
| :---: | :---: |
| ![Soft Boundary and 3D Crystal Spheres](./assets/preview-soft.png) | ![Periodic Wrap and Bio-Glow](./assets/preview-wrap.png) |

### Key Features

- **Adaptive GPU Acceleration & Graceful Fallback**
  - **WebGPU Compute + Render Pipeline (Primary)**: Uses tiled shared-memory Compute Shaders for zero-copy physics simulation, paired with `rgba16float` HDR rendering and ACES Filmic tone mapping (software fallback adapters are automatically skipped).
  - **CPU 3D Spatial Grid + WebGL2 / WebGL1 (Fallback)**: Automatically falls back on devices without WebGPU so laptops without discrete GPUs can still run smoothly.
- **Smooth Sub-Stepped Physics**
  - Continuous time-step scaling (`0.1× – 3.0×`) with sub-stepping, exponential damping, soft force saturation, and `rMin`-coupled velocity clamping to prevent frame-skipping at low speeds and jitter in dense clusters.
- **Interactive 3D Boundary Membrane (48×48 Grid per Face)**
  - **Soft Boundary**: Smooth elastic outward deformation with stress highlights when particles press against the walls, plus a subordinate **Hard Clamp (0.99)** toggle.
  - **Periodic Wrap**: Fine dual-face portal ripples triggered wherever particles cross periodic boundaries.
- **Three Visual Styles**
  - **Bio-Glow** (additive HDR glow), **3D Crystal Spheres** (exact per-fragment spherical depth occlusion), and **Organic Membrane** (translucent cytoplasm + glowing cell wall), plus 3D motion trails and smart back-face-faded 8×8 spatial grid lines.
- **Interactive Matrix & Sharing**
  - Includes 7 ecosystem presets, 4 color palettes, 2–8 particle species, drag-to-tune matrix cells, and one-click URL hash sharing.

### Getting Started

Open [Particle Life 3D.html](./Particle%20Life%203D.html) directly in a modern browser (Chrome / Edge / Safari). No build step or server is required.

### Controls

| Input | Action |
| :--- | :--- |
| Left-drag | Orbit camera |
| Scroll / Pinch | Zoom in & out (supports close-up interior view) |
| Right-drag / `Shift` + Drag | 3D gravity attractor |
| Double-click / `F` | Reset camera |
| `Space` | Pause / Resume |
| `R` | Randomize rules |
| `V` | Cycle visual styles |
| `T` | Toggle 3D trails |
| `H` | Zen mode (hide UI) |
