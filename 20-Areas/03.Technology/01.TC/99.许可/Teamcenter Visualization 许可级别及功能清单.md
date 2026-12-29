---
created: 2026-12-29T16:30:52
updated: 2026-12-29T16:41:29
---
# Teamcenter Visualization 许可级别及功能清单（官方校准版）

本文档基于西门子（Siemens）官方对 **Teamcenter Visualization** 四个核心许可级别（`Base` / `Standard` / `Professional` / `Mockup`）的产品说明与报价信息整理而成。

> **重要通用授权限制（适用于以下全部 4 个级别）**
>
> * **许可模式**：均为 **Concurrent Licensed（并发/浮动许可）**。
>
> * **使用模式限制**：仅允许在独立（Standalone）、非连接 Teamcenter（Non-Teamcenter connected）的模式下使用，**严禁用于任何连接 Teamcenter 的场景**。
>
> * **如需连接 Teamcenter**：必须改用 `Visualization` 子技术（Subtechnology）下以 **`TC`** 开头的命名用户许可（Named User Licensed）产品。

---

## 一、 核心许可级别定位总览

| 许可级别 | 许可模式 | 连接限制 | 定位描述 |
| :--- | :--- | :--- | :--- |
| **1. Base（基础版）** | Concurrent（并发） | 仅限独立离线 | 入门级可视化产品，提供强大的 2D 浏览/批注能力及基础 3D 查看功能（含 PMI 与基础剖切）。 |
| **2. Standard（标准版）** | Concurrent（并发） | 仅限独立离线 | 企业级多源数据（CAD/ERP/PDM/遗留系统）集成查看与协同环境，强化产品结构交互与 3D 批注。 |
| **3. Professional（专业版）** | Concurrent（并发） | 仅限独立离线 | 专业级可视化产品，在 Standard 基础上扩展高级 3D 分析、技术插图与内容创建（Authoring）能力。 |
| **4. Mockup（数字样机版）** | Concurrent（并发） | 仅限独立离线 | 高级数字样机（DMU）产品，在 Professional 基础上提供深度干涉/间隙分析、高级过滤、网格编辑与约束创建。 |

---

## 二、 模块号与目录价格清单（License + Maint Gold）

下表提取自报价系统（Extended License 栏位）：

| 许可级别                          | 模块号 (ProductId) | 产品名称 (Product Name)                   | License 价格 | Maint Gold 价格 | 总价 (License + Maint Gold) |
| :---------------------------- | :-------------- | :------------------------------------ | ---------: | ------------: | ------------------------: |
| **1. Base（基础版）==作者或客户用户自带==** | `VS21010`       | Teamcenter Visualization Base         |  13,328.37 |      3,918.54 |             **17,246.91** |
| **2. Standard（标准版）**          | `VS21125`       | Teamcenter Visualization Standard     |  53,590.59 |     15,755.63 |             **69,346.22** |
| **3. Professional（专业版）**      | `VS21100`       | Teamcenter Visualization Professional |  90,062.30 |     26,478.32 |            **116,540.62** |
| **4. Mockup（数字样机版）**          | `VS20530`       | Teamcenter Visualization Mockup       | 182,509.06 |     53,657.66 |            **236,166.72** |


---

## 三、 各级别详细功能清单（官方校准）

### 1. Teamcenter Visualization Base（基础版）

**产品定位**：面向企业内需要轻松查看各类 2D 图纸与 3D CAD 格式的广大终端用户，提供强大的 2D 浏览与批注能力以及基础 3D 查看功能。

* **2D 查看与审阅**
  * 支持访问 **30 多种 2D 文件格式**
  * 丰富的 2D 操作工具（平移、缩放、翻页等）
  * 2D 圈阅批注（2D Markups）
  * 2D 测量（2D Measurements）
  * 2D 图纸对比（2D Compare）
  * 支持将图像导出为常用格式（JPG、PNG、BMP、TIFF、HPGL 等）
* **3D 基础查看与协同**
  * 3D 模型浏览（3D View）与 **PMI 查看（PMI Viewing）**
  * 3D 视图操作工具（平移、缩放、旋转、适合窗口、框选缩放、定位/Seek）
  * **基础剖切（Basic Cross Sectioning）**
  * **基础测量（Basic Measurement）**
  * **点对点协同会议（Peer-to-Peer Conferencing）**

---

### 2. Teamcenter Visualization Standard（标准版）

**产品定位**：提供统一的集成查看环境，支持浏览来自 **CAD、ERP、PDM 及遗留系统**的多源数据。界面简单易学（普通 PC 与高性能工作站体验一致），无需复杂培训即可实现技术与非技术人员之间的顺畅协同。

* **继承 Base 版全部功能，并新增：**
  * 查看并与产品结构（Product Structure）进行交互
  * 直接读取 **VRML、STL 和 NX** 格式文件
  * 按 CAD 环境中定义的图层（Layers）控制模型可见性
  * **会话文件（Session files）**
  * **高级导航功能（Advanced navigation features）**
  * **3D 圈阅批注（3D Markup）**

---

### 3. Teamcenter Visualization Professional（专业版）

**产品定位**：在 **Standard** 级别全部功能的基础上，扩展了更高级的分析与内容创建（Authoring）功能。

* **继承 Standard 版全部功能，并新增：**
  * **深度 3D 分析与仿真查看**
    * 3D 对比（3D Comparison）
    * 动态 3D 剖切（Dynamic 3D cross-sectioning）
    * CAE 结果查看（CAE results viewing，JT 格式）
  * **技术插图与标注**
    * 引线与符号管理器（Callout and Symbol Manager）：用于为插图添加标注
    * 引导线编辑器（Thrustline Editor）：用于创建爆炸图中心引导线
    * 轮廓捕获（Outline Capture）：包含消隐线移除（hidden-line removal）
  * **装配体操作、外观与浏览**
    * 精确变换（Precise transformation）
    * 交互式操作器（Manipulators）：用于交互式平移、旋转与缩放
    * 外观编辑器（Appearance editor）
    * 爆炸图（Exploded View）
    * 飞行导航模式（Fly navigation mode）
    * 立体显示（Stereo Viewing）
  * **动画、运动与数据交换**
    * 运动文件回放（Motion file playback，VFM 文件）
    * 动画文件回放（Animation file playback）
    * 导出 **JT（含替代层级结构）、VRML、Nastran 和 PLM XML** 文件
    * 创建会话数据包（Create session packages）

---

### 4. Teamcenter Visualization Mockup（数字样机版）

**产品定位**：在 **Professional** 级别全部功能的基础上，进一步提供面向大型复杂装配体的深度分析、过滤、编辑与仿真验证能力。

* **继承 Professional 版全部功能，并新增：**
  * **文件格式支持**
    * 中性文件格式支持，包括 **VRML** 和 **STL**
    * 支持配合相应的可选 JT 转换器（JT translators）读取 **STEP、IGES 和 DXF**
  * **高级干涉与间隙分析**
    * 丰富的静态与动态间隙分析工具（Extensive static and dynamic clearance analysis tools）
  * **高级过滤与空间裁剪**
    * 高级属性与特性过滤（Advanced attribute and property filtering），用于控制几何体显示
    * 邻近过滤（Proximity filtering）与动态剖切（Dynamic cross sectioning）
    * 空间体积裁剪（Volume clipping）：支持裁剪长方体（Cuboid）内部或外部区域
  * **高级几何编辑与组织**
    * 丰富的几何体编辑工具，包括重新镶嵌（Re-tessellation）、减面（Decimation）及创建包络体（Shrink-wrap volumes）
    * 3D 分组（3D Grouping）
  * **运动与约束**
    * 运动捕获（Motion capture）：支持输出为相应的视频格式
    * 约束创建（Constraint Authoring）

---

## 四、 官方可选扩展插件对比（Optional Add-ons）

根据官方说明，**Professional** 与 **Mockup** 级别支持以下可选扩展插件：

| 可选扩展插件（Add-on） | Professional | Mockup |
| :--- | :---: | :---: |
| Teamcenter Visualization **Concept Desktop** | 支持 | 支持 |
| Teamcenter Visualization **Concept Showroom** | 支持 | 支持 |
| Teamcenter Visualization **Concept Showroom Render** | 支持 | 支持 |
| Teamcenter Visualization **Reporting** | 支持 | 支持 |
| Teamcenter Visualization **Illustration** | 支持 | 支持 |
| Teamcenter Visualization **Virtual Reality (VR)** | 支持 | 支持 |
| Teamcenter Visualization **Animation Creation** | 支持 | 支持 |
| Teamcenter Visualization **Path Planning** | — | 支持 |
| Teamcenter Visualization **Analysis** | — | 支持 |