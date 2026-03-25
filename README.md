# VRED-Datasmith-Fix

**中文** | [English](#english)

---

## 简介

Autodesk VRED 官方内置的 Datasmith 导出插件使用旧版 PySide2，在 VRED 2023 及以上版本中无法正常使用。本仓库提供已适配 **PySide6** 的插件版本，并修复了**中文界面下菜单无法显示**的问题。

在原版基础上新增了**导出选项窗口**，支持选择是否导出灯光、材质、变体、动画，以及支持**仅导出选中节点**。

导出的文件可直接通过 Unreal Engine 的 Datasmith 导入器导入，完整保留材质、灯光、变体、动画等数据。

## 系统要求

| 项目 | 要求 |
|------|------|
| VRED 版本 | **Professional** 2023 / 2024 / 2025 / 2026（Design 版不支持）|
| Unreal Engine | UE 5.0 及以上 |
| 操作系统 | Windows（中文/英文均可）|

## 安装步骤

### 第一步：找到插件路径

启动 VRED 后打开终端（**视图 → 终端**），找到这行日志：

```
Looking for script plugins in 'C:/Users/你的用户名/Documents/Autodesk/VRED-XX.X/ScriptPlugins'
```

这就是插件需要放置的目录。如果 `ScriptPlugins` 文件夹不存在，请手动新建。

### 第二步：放置插件文件

将本仓库的 `DatasmithExporter` 文件夹复制到上述路径中，最终结构如下：

```
ScriptPlugins/
  └── DatasmithExporter/
        ├── __init__.py
        ├── main.py
        ├── exporter.py
        ├── anim_exporter.py
        ├── mat.py
        ├── log.py
        ├── sanitizer.py
        └── utils.py
```

### 第三步：重启 VRED

完全关闭并重新启动 VRED。启动日志中出现以下内容说明安装成功：

```
[XX:XX:XX][    INFO] DatasmithExporter: Finished loading DatasmithExporter plugin version 4
```

## 使用方法

### 从 VRED 导出

1. 打开需要导出的场景
2. 点击菜单栏 **文件(&F) → 导出场景数据 → Export to Datasmith...**
3. 在弹出的选项窗口中选择要导出的内容（灯光、材质、变体、动画）和导出范围（全场景或仅选中节点）
4. 点击 **Export...** 选择保存路径完成导出

导出后会生成以下文件：

```
输出目录/
  ├── 场景名.fbx       # 几何体/场景数据
  ├── 场景名.lights    # 灯光数据（勾选后生成）
  ├── 场景名.mats      # 材质数据（勾选后生成）
  ├── 场景名.var       # 变体数据（勾选后生成）
  ├── 场景名.clips     # 动画片段（勾选后生成）
  └── Textures/        # 贴图文件夹（勾选材质后生成）
```

### 在 Unreal Engine 中导入

1. 打开 UE 项目，进入 **Edit → Plugins**，搜索 `Datasmith FBX Importer` 并启用，重启 UE
2. 点击顶部工具栏的 **Datasmith** 按钮
3. 文件类型选择 **VRED FBX (*.fbx)**
4. 选择导出的 `.fbx` 文件，UE 会自动识别同目录下的其他文件一并导入

## ⚠️ 导出前建议：优化模型以避免位移问题

将 FBX 模型导入 VRED 后，**强烈建议在导出到 UE 前先进行以下优化操作**，否则可能导致模型在 UE 中出现位置偏移或坐标轴异常。

**原因：** FBX 文件中常携带世界坐标变换信息（Pivot / Transform offset），VRED 在导出时会保留这些信息并写入 FBX，导致模型在 UE 中的位置和朝向与预期不符。

**优化步骤（在 VRED 中）：**

1. 全选场景中的所有节点
2. 菜单栏点击 **场景 → 优化场景**（或使用 **文件 → 优化场景**）
3. 在优化选项中勾选以下项目：
   - **重置变换** / Reset Transform
   - **合并节点** / Merge Nodes（可选）
4. 执行优化后再进行 Datasmith 导出

这样可以确保模型以原点为基准、坐标轴归零后导出，避免在 UE 中出现意外偏移。

---

## 常见问题

**Q：菜单里没有 Export to Datasmith 选项？**

检查 VRED 终端日志，确认插件是否成功加载（搜索 `DatasmithExporter`）。如果日志显示加载成功但菜单没有，请确认 VRED 版本是 Professional 而不是 Design。

**Q：启动时报 `ModuleNotFoundError: No module named 'PySide2'`？**

这是 VRED 自带的其他示例插件的报错，**不影响** DatasmithExporter 插件的正常使用，可以忽略。

**Q：导出到 UE 后模型位置偏移或朝向不对？**

请参考上方「导出前建议」章节，在 VRED 中先执行场景优化，清除模型的变换偏移信息后再导出。

**Q：VRED 2022 及以下版本能用吗？**

不能直接使用本仓库的版本。VRED 2022 及以下使用 PySide2，需要使用 Unreal Engine 安装目录中自带的原版插件：
```
[UE安装目录]/Engine/Plugins/Enterprise/DatasmithFBXImporter/Resources/VREDPlugin
```

## 声明

本仓库的插件代码原版权归 **Epic Games, Inc.** 所有，原文件来自 Unreal Engine 安装目录中的 VREDPlugin。

本仓库仅对原版插件进行了以下修改：
- 将 PySide2 适配为 PySide6（兼容 VRED 2023 及以上版本）
- 修复中文界面下菜单无法显示的问题
- 新增导出选项窗口（灯光、材质、变体、动画、选定导出）

使用本插件即代表你同意 Unreal Engine 最终用户许可协议（EULA）：
https://www.unrealengine.com/eula

---

<a name="english"></a>

[中文](#vred-datasmith-fix) | **English**

---

## Introduction

The Datasmith export plugin bundled with Autodesk VRED was built on the legacy PySide2 library, which is no longer available in VRED 2023 and later. This repository provides a **PySide6-compatible** version of the plugin, along with a fix for the missing menu entry on **Chinese-language VRED installations**.

An **export options dialog** has been added, allowing you to choose which data to include (lights, materials, variants, animations) and whether to export the full scene or selected nodes only.

The exported files can be imported directly into Unreal Engine via the Datasmith importer, preserving materials, lights, variants, animations, and more.

## Requirements

| Item | Requirement |
|------|-------------|
| VRED Version | **Professional** 2023 / 2024 / 2025 / 2026 (Design edition not supported) |
| Unreal Engine | UE 5.0 or later |
| OS | Windows (Chinese or English system) |

## Installation

### Step 1: Find the plugin directory

Launch VRED and open the terminal (**View → Terminal**). Look for this line in the log:

```
Looking for script plugins in 'C:/Users/YourName/Documents/Autodesk/VRED-XX.X/ScriptPlugins'
```

That is the directory where the plugin should be placed. If the `ScriptPlugins` folder does not exist, create it manually.

### Step 2: Place the plugin files

Copy the `DatasmithExporter` folder from this repository into that directory. The final structure should look like this:

```
ScriptPlugins/
  └── DatasmithExporter/
        ├── __init__.py
        ├── main.py
        ├── exporter.py
        ├── anim_exporter.py
        ├── mat.py
        ├── log.py
        ├── sanitizer.py
        └── utils.py
```

### Step 3: Restart VRED

Fully close and relaunch VRED. If the following line appears in the startup log, the plugin loaded successfully:

```
[XX:XX:XX][    INFO] DatasmithExporter: Finished loading DatasmithExporter plugin version 4
```

## Usage

### Exporting from VRED

1. Open the scene you want to export
2. Go to **File → Export Scene Data → Export to Datasmith...**
3. In the export options dialog, choose what to include (lights, materials, variants, animations) and the export scope (full scene or selected nodes only)
4. Click **Export...** and choose a save path

The following files will be generated depending on your selections:

```
output_directory/
  ├── scene.fbx       # Geometry / scene data
  ├── scene.lights    # Light data (if enabled)
  ├── scene.mats      # Material data (if enabled)
  ├── scene.var       # Variant data (if enabled)
  ├── scene.clips     # Animation clips (if enabled)
  └── Textures/       # Texture folder (if materials enabled)
```

### Importing into Unreal Engine

1. Open your UE project, go to **Edit → Plugins**, search for `Datasmith FBX Importer`, enable it, and restart UE
2. Click the **Datasmith** button in the main toolbar
3. Set the file type to **VRED FBX (*.fbx)**
4. Select the exported `.fbx` file — UE will automatically detect and import the companion files in the same directory

## ⚠️ Recommended: Optimize Your Model Before Exporting

After importing an FBX into VRED, it is **strongly recommended to optimize the scene before exporting to UE**. Skipping this step may result in the model appearing at an incorrect position or with a wrong orientation in Unreal Engine.

**Why:** FBX files often carry world-space transform data (pivot offsets, transform matrices) that VRED preserves on export. These offsets can cause unexpected displacement or axis misalignment when the file is imported into UE.

**How to optimize in VRED:**

1. Select all nodes in the scene
2. Go to **Scene → Optimize Scene** (or **File → Optimize Scene**)
3. In the optimization options, enable:
   - **Reset Transform**
   - **Merge Nodes** (optional)
4. Apply the optimization, then proceed with the Datasmith export

This ensures the model is exported with transforms zeroed out relative to the world origin, preventing any unexpected offsets in UE.

---

## FAQ

**Q: The "Export to Datasmith" menu entry is missing?**

Check the VRED terminal log to confirm the plugin loaded (search for `DatasmithExporter`). If it loaded successfully but the menu entry is still missing, make sure you are using VRED Professional, not VRED Design.

**Q: I see `ModuleNotFoundError: No module named 'PySide2'` on startup?**

This error comes from other example plugins bundled with VRED and does **not** affect the DatasmithExporter plugin. You can safely ignore it.

**Q: The model is offset or rotated incorrectly after importing into UE?**

Please refer to the "Recommended: Optimize Your Model" section above. Run the scene optimization in VRED to clear transform offsets before exporting.

**Q: Does this work with VRED 2022 or earlier?**

No. VRED 2022 and earlier use PySide2. For those versions, use the original plugin bundled with Unreal Engine:
```
[UE install dir]/Engine/Plugins/Enterprise/DatasmithFBXImporter/Resources/VREDPlugin
```

## Disclaimer

The plugin code in this repository is originally copyrighted by **Epic Games, Inc.**, sourced from the VREDPlugin included in the Unreal Engine installation directory.

This repository only applies the following modifications to the original plugin:
- Migrated from PySide2 to PySide6 (compatible with VRED 2023 and above)
- Fixed missing menu entry on Chinese-language VRED installations
- Added export options dialog (lights, materials, variants, animations, selected nodes export)

By using this plugin, you agree to the Unreal Engine End User License Agreement (EULA):
https://www.unrealengine.com/eula
