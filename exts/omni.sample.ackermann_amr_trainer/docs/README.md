# ackermann AMR 训练器 [omni.sample.ackermann_AMR_Trainer]

<div style="text-align: center;">
    <img src="Images/ackermann_AMR_Trainer.png" alt="ackermann_AMR_Trainer" width="400"/>
</div>

这是一个示例扩展，用于在 NVIDIA Isaac Sim 中训练 AI 模型来驾驶基于 ackermann 的自主移动机器人（AMR）。完整源代码及资源可在[这里](https://github.com/NVIDIA-Omniverse/kit-extension-sample-ackermann-amr-trainer)找到。

## [教程](../../../tutorial/tutorial.md)

此扩展示例包含一个分步教程，用于展示其部分实现方式。[通过教程了解详细过程。](../../../tutorial/tutorial.md)

## 使用方法

要使用此示例，你需要安装 *Omniverse*、克隆此仓库，并配置 *Omniverse* 以包含提供的扩展。之后即可按如下说明使用该扩展。

### 安装 Omniverse Launcher 和 Omniverse 应用

1. 安装 *Omniverse Launcher*：[下载](https://www.nvidia.com/en-us/Omniverse/download)
2. 通过 Launcher 安装并启动一个 *Omniverse* 应用，例如 *Omniverse Code*。

## 将此扩展添加到你的 *Omniverse App*

### 直接从 Github 添加

要直接从 github 将此扩展添加到你的 Omniverse 应用：
1. 进入：Extension Manager &rarr; Hamburger Menu &rarr; Settings &rarr; Extension Search Paths

<div style="text-align: center;">
    <img src="Images/add-ext-search-path.gif" alt="extension search path" width="400"/>
</div>

2. 将以下地址添加为搜索路径：`git://github.com/NVIDIA-Omniverse/kit-extension-sample-spawn-prims.git?branch=main&dir=exts`

### 使用源码添加

#### 将源码添加到 Omniverse

1. Fork 并克隆此仓库，例如克隆到 `C:\projects\kit-extension-sample-ackermann-amr-trainer`
2. 在 *Omniverse App* 中打开扩展管理器：*Window* &rarr; *Extensions*。
3. 在 *Extension Manager Window* 中点击 *hamburger menu* &rarr; *settings*。
4. 在设置页中有一组 *Extension Search Paths*。点击 *plus* 按钮并添加克隆仓库的 `exts` 子目录。如果使用上面的示例路径，`exts` 文件夹应位于：`C:\projects\kit-extension-sample-ackermann-amr-trainer\exts`

<div style="text-align: center;">
    <img src="Images/add-ext-search-path.gif" alt="extension search path" width="400"/>
</div>

5. 现在你可以在左上角搜索框中找到 `omni.sample.ackermann_amr_trainer` 扩展，选择并启用它。
6. “ackermann AMR Trainer” 窗口会弹出。*Extension Manager* 会监听文件变更。你可以修改此扩展中的部分代码，并通过热重载立即看到效果。

#### 与 Omniverse 应用建立链接

为了获得更好的开发体验，建议创建一个名为 `app` 的文件夹链接，指向通过 *Omniverse Launcher* 安装的 *Omniverse Kit* 应用。仓库中已提供便捷脚本。

运行：

```bash
> link_app.bat
```

如果成功，你会在此仓库根目录看到 `app` 文件夹链接。

如果安装了多个 Omniverse 应用，脚本会选择推荐项。你也可以显式指定应用：

```bash
> link_app.bat --app code
```

你也可以直接传入路径来创建链接：

```bash
> link_app.bat --path "C:/Users/bob/AppData/Local/ov/pkg/create-2022.1.3"
```

## 使用扩展

### 打开场景

使用先前安装的 *Omniverse* 应用打开仓库 *Assets* 文件夹中的 *Racing_Grid.usd*。

### 激活 ackermann_AMR_Controller

点击 `+` 按钮激活 *ackermann_AMR_Controller* 扩展。

### 启动物理仿真

按下 `play` 按钮或键盘 `spacebar` 启动 Isaac Sim 仿真。按键盘向前箭头或手柄 `a` 键让小车前进。前进过程中在锥桶间进行转向控制。

### 采集标注数据

点击 `Capture` 按钮将当前视口保存到文件。然后在图像中点击你希望小车驶向的远处点位。系统会将你点击的 `x` 和 `y` 坐标前置到文件名中，从而重命名图像文件。

<div style="text-align: center;">
    <img src="Images/Annotate.gif" alt="Excel connected" width="400"/>
</div>

你可以在 `Count` 字段查看已采集图像数量。

> **_Note_**：请记住，你采集这些数据是为了教会 AI 驾驶！不要只沿着完美路线采集数据；还应采集偏离理想路线的数据，以便 AI 在稍微跑偏时学会回到正确轨迹。

### 训练模型

要训练模型，请在 `epochs` 字段中设置训练轮数。如果不确定设置多少，5 个 epoch 是一个不错的起点。

然后点击 `train` 按钮。训练过程中可在 Isaac Sim 命令行看到每个 epoch 的 loss，或在训练完成后在 Isaac Sim 控制台一次性查看全部输出。

如果你对 loss 不满意，只需再次点击 train 按钮，模型会按 `epochs` 字段指定的轮数继续训练。

### 加载与保存模型

可通过 `model path` 字段指定路径，并分别点击 `load model` 与 `save model` 来加载和保存模型。

保存后的模型可在后续会话中复用，或部署到 ROS 节点，让小车实现自动驾驶！
