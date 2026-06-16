# UXarray 涡度分析教程

<img src="thumbnails/thumbnail.png" alt="thumbnail" width="300"/>

[![nightly-build](https://github.com/ProjectPythia/uxarray-vorticity-cookbook/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/uxarray-vorticity-cookbook/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/uxarray-vorticity-cookbook/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/475509405.svg)](https://zenodo.org/badge/latestdoi/475509405)

> **译者的话**
>
> 本仓库是 [Project Pythia / uxarray-vorticity-cookbook](https://github.com/ProjectPythia/uxarray-vorticity-cookbook) 的中文翻译版。原项目由 [Pythia](https://projectpythia.org/) 社区维护，是一套面向地球科学与数据可视化领域的 Python 实战教程。
>
> 翻译的目标是让国内的气象、海洋、地球科学领域的同学和研究者能够更方便地学习和使用 UXarray 进行涡度分析。教程中涉及的技术术语尽量保留英文原文，以方便与原始文档和代码对照。代码部分保持不变，仅对 Markdown 文本和注释进行了翻译。
>
> 本翻译基于 LLM 自动翻译 + 人工校对完成，如有不当之处欢迎提 Issue 或 PR。
>
> —— [longtsing](https://github.com/longtsing)

---

## 关于本教程

本教程演示了如何使用 [UXarray](https://uxarray.readthedocs.io) 读取 MPAS 非结构化网格 NetCDF 数据集，从 10 米纬向和经向风分量计算相对涡度，并将结果可视化为全球和区域地图上的着色多边形图。

### 学习动机

MPAS (Model for Prediction Across Scales) 使用非结构化 Voronoi 网格，无法通过传统的网格感知工具进行处理。UXarray 为非结构化网格提供了与 xarray 兼容的接口，使得加载 MPAS 输出、应用微分算子（如涡度和散度）以及创建出版级可视化变得简单直接——所有操作均无需插值到规则的经纬度网格。

在本教程结束时，你将能够：

- 使用 `ux.open_dataset` 同时打开 MPAS 网格拓扑文件和诊断输出文件
- 从面中心变量中选择单个时间步
- 通过单次调用 `UxDataArray.curl` 计算相对涡度 (∂v/∂x − ∂u/∂y)
- 使用 `plot.polygons` 将结果渲染为带阴影的多边形图
- 使用 `subset.bounding_box` 提取区域子域

## 原作者

John Clyne

### 贡献者

<a href="https://github.com/ProjectPythia/uxarray-vorticity-cookbook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ProjectPythia/uxarray-vorticity-cookbook" />
</a>

## 教程结构

### 从 MPAS 数据计算涡度

该教程涵盖：

1. **加载数据集** — 使用 `ux.open_dataset` 打开一个包含 40,962 个单元格的 MPAS-Atmosphere 120 km 网格
2. **提取风分量** — 选择单个时间步的 `u10`（纬向）和 `v10`（经向）10 米风场
3. **计算涡度** — 调用 `u10.curl(v10)` 以获取相对涡度的垂直分量
4. **绘图** — 全球阴影多边形地图、u10/v10/涡度的并排对比，以及北大西洋区域放大图

## 如何运行

### 方式一：在线运行（推荐新手）

最简单的方式是通过 Binder 直接在浏览器中运行，无需安装任何软件：

1. 打开你感兴趣的 Notebook 页面
2. 点击页面右上角的 🚀 火箭图标
3. 选择 **"launch Binder"**
4. 等待环境加载完成后即可交互

> 如果你不熟悉 Jupyter Notebook 的操作，可以参考 [Jupyter 入门指南](https://foundations.projectpythia.org/foundations/getting-started-jupyter)。

### 方式二：本地运行

如果你想在本地机器上运行，请按以下步骤操作：

1. 克隆仓库

   ```bash
   git clone https://github.com/ProjectPythia/uxarray-vorticity-cookbook.git
   cd uxarray-vorticity-cookbook
   ```

2. 创建并激活 conda 环境

   ```bash
   conda env create -f environment.yml
   conda activate uxarray-vorticity-cookbook
   ```

3. 启动 JupyterLab

   ```bash
   cd notebooks/
   jupyter lab
   ```

首次运行建议先浏览 [Pythia Foundations](https://foundations.projectpythia.org) 中的 Python 和 Jupyter 基础内容。
