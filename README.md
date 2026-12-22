# r.hydro.reliability

一个 [GRASS GIS](https://grass.osgeo.org/) 栅格模块，用于在 **DEM 高程误差** 与 **汇流累积阈值不确定性** 下评估河网（stream network）的可靠性。

- **作者**：Lizeshi
- **版本**：1.1.0
- **许可证**：GNU GPL v2 或更高版本（与 GRASS GIS 一致）

---

## 功能

对 DEM 施加空间相关的随机扰动，并在 Monte Carlo 框架下重复提取河网，从而回答"这条河段在多大程度上是稳定存在的"：

- 计算每个像元的**河网出现概率图**与**熵图**；
- 通过**阈值稳定窗口**（相对弹性 `|d ln D / d ln T|`）给出对阈值不敏感的推荐区间；
- 输出带属性的**分级矢量河网**（`p_mean` / `p_min` / `swing_width` / `strahler` / `priority`）；
- 反演低概率但位于凹谷底的**幽灵河段（ghost reach）**候选；
- 生成包含GRASS版本、区域、运行时间等信息的 **JSON 报告**。

## 方法链条

1. 空间相关高斯噪声扰动 DEM（相关长度可调）；
2. D8 / MFD 汇流累积（含阈值对数正态抖动）；
3. Monte Carlo 多次模拟 → 概率图 + 熵图；
4. 阈值稳定窗口（弹性 + 密度下限约束）；
5. 分级矢量河网 + 幽灵河段 + Strahler 分级 + JSON 报告。

## 依赖

GRASS GIS 8.4+（含 `grass.script`）与 `numpy`。无 scipy、无外部 GIS 依赖，相同 seed 输出可复现。

## 安装

从源码安装（把路径指向本仓库的 `src/raster/r.hydro.reliability` 目录）：

```bash
g.extension extension=r.hydro.reliability url=<本仓库 src/raster/r.hydro.reliability 的路径或 URL>
```

或将 `src/raster/r.hydro.reliability/` 复制到 GRASS addon 搜索路径后执行 `make`。

## 验证

- GRASS GIS **8.4.2**：28 项功能断言 + 5 个 gunittest 用例，全部通过；
- GRASS GIS **8.5.0**：栅格链路 14/14 通过（矢量属性表受 conda 版 SQLite 驱动限制未能端到端测试，所用 API 未变）；
- 代码质量：`flake8` 0 问题、`ruff check` 全过、`ruff format` 无差异。

## 官方提交

本模块已向 [OSGeo/grass-addons](https://github.com/OSGeo/grass-addons) 提交 Pull Request [#1954](https://github.com/OSGeo/grass-addons/pull/1954)，当前处于审核中。

## 目录结构

```
src/raster/r.hydro.reliability/
├── CMakeLists.txt
├── Makefile
├── r.hydro.reliability.py
├── r.hydro.reliability.html
├── r.hydro.reliability.md
└── testsuite/
    └── test_r_hydro_reliability.py
```
