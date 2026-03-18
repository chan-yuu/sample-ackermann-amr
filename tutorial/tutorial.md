# 使用 NVIDIA Omniverse 和 ROS 训练 ackermann 自主移动机器人实现自动驾驶

跟随本教程，学习如何结合 CAD 模板、NVIDIA Omniverse 扩展和机器人操作系统（ROS），构建并训练你自己的虚拟 ackermann 自主移动机器人（AMR）。

## 学习目标

* 学习将自主移动机器人（AMR）从概念到落地的完整流程
* 直观了解 USD 流水线如何工作
* 创建用于训练 AMR 的 USD 场景
* 使用机器人操作系统（ROS）2 手动控制 AMR
* 编写用于训练 AMR 的 Omniverse 扩展
* 创建可自主控制机器人的 ROS 2 节点

## 前置条件

* Ubuntu 22.04
* Isaac Sim 2023.1.1 或更高版本
* ROS 2 Humble
* 克隆本仓库
* 安装 ROS 依赖。（可在仓库 `ros2_f1_tenth_trainer` 文件夹中运行 `prerequisites.sh`）

## 1 从概念到仿真

ackermann AMR 是一种像汽车一样转向和行驶的自主移动机器人。它有四个轮子，支持两轮或四轮驱动，前两轮负责转向。本教程将展示一个端到端工作流，用于在虚拟环境中训练 1/10 比例遥控车实现自动驾驶。

### 1.1 Ackermann AMR Onshape 模板

开发真实世界 AMR 的第一步是在 CAD 中建立模型。

#### 1.1.1 打开 OnShape ackermann AMR 模板

打开 OnShape <a href="https://cad.onshape.com/documents/836767cd08a2800e8a9d4cb0/w/91eb0ff38b3ab8b03ea0db77/e/9015511e4d7c44d4d48e3cf2?renderMode=0&uiState=65bd4308b58f851a1d4b4096" target="_blank">ackermann AMR 模板</a>

<figure style="text-align: center;">
    <img src="Images/OnShapeTemplate.png" alt="ackermann AMR Template" width="800"/>
    <figcaption>Onshape Ackermann AMR 模板</figcaption>
</figure>

ackermann AMR 模板让这件事变得简单；如果你想自定义模板，只需在参数表中输入车辆尺寸，然后把模型导入 Omniverse。若你使用的是基于 traxxas slash 的车辆（如 F1Tenth 平台），则无需修改，因为其悬挂几何已经匹配。

### 1.2 ackermann AMR 模板的 USD 流水线

Ackermann AMR 模板已通过 OnShape Importer 扩展直接导入 Omniverse。生成的 USD 文件包含几何体和基础关节定义，但离可仿真仍有差距。本节将演示一个强大的 USD 流水线，它会自动将导入的 ackermann AMR 模板模型准备为可仿真状态。

#### 1.2.1 打开 Isaac Sim

打开 Isaac Sim，并确认在 `ROS Bridge Extension` 下已选择 `omni.isaac.ros2_bridge`。

<figure style="text-align: center;">
    <img src="Images/Launch_Isaac.gif" alt="Launch Isaac Sim" width="800"/>
    <figcaption>启动 Isaac Sim</figcaption>
</figure>

#### 1.2.2 打开完整绑定的车辆

在屏幕底部内容浏览器标签页中，将 `/home/nvidia/source/sample-ackermann-amr/assets/` 输入地址栏（其中 *nvidia* 应替换为你的当前用户名）。这会打开本教程所需的一组资源。双击 *F1Tenth.usd* 文件并打开。

<figure style="text-align: center;">
  <img src="Images/Open_F1Tenth.gif" alt="Open F1Tenth.usd" width="800"/>
  <figcaption>打开 F1Tenth.usd</figcaption>
</figure>


#### 1.2.3 仿真车辆

按下 `play` 按钮开始仿真。`Shift+click` 选中车辆并拖动鼠标，可在仿真中与其交互。按 `stop` 按钮重置仿真。请注意仿真表现应正常，且没有警告或错误。

<figure style="text-align: center;">
    <img src="Images/F1Tenth_Simulation.gif" alt="Simulate F1Tenth.usd" width="800"/>
  <figcaption>仿真正常工作的车辆</figcaption>
</figure>

> **_NOTE_**: 如果你在任何时候编辑了该资源，它可能无法正常工作。若你的修改以增量（delta）形式出现在图层面板的 `Root Layer` 中，请注意该层就是为此特意保持为空；你可以删除该层中的所有 delta。若仍无效，直接重新打开 `F1Tenth.usd` 且不要保存更改。误保存了更改？请查看文末附录了解如何重置文件。

#### 1.2.4 静音所有图层

打开 Layer 标签页，逐个点击每层的 `eye` 图标，直到车辆完全消失。

<figure style="text-align: center;">
    <img src="Images/Mute_Layers.gif" alt="Mute All Layers in F1Tenth.usd" width="800"/>    
    <figcaption>在 F1Tenth.usd 中静音所有图层</figcaption>
</figure>

USD 图层不仅用于组织，更像“宏”！图层包含对 USD 场景树进行的修改（即 deltas）列表。在此示例中，我们先导入 CAD 模板，再由这些图层自动将其整理为可仿真状态。

> **_NOTE_**: 粗略来说，某一层中的 prim 属性值（opinions）优先于其下方图层。关于图层意见优先级（LIVRPS）的更多细节，请阅读 [USD Documentation](https://openusd.org/release/glossary.html#livrps-strength-ordering)

#### 1.2.5 取消静音 Full_Car_base.usd

点击 `Full_Car_base.usd` 的 `eye` 图标取消静音，让车辆显示出来。

选中 `Full_Car_base.usd` 并按 `F` 键使机器人适配到屏幕视图。

<figure style="text-align: center;">
    <img src="Images/Unmute_Full_Car_Base.gif" alt="Unmute Full_Car_Base.usd" width="800"/>    
    <figcaption>取消静音 Full_Car_Base.usd</figcaption>
</figure>

该图层由 OnShape 导入创建，是资源的基础层。按下 `play` 开始仿真后，你会发现车辆会直接掉落、关节绑定不正确，并且有不少错误。按下 `stop` 重置仿真。

#### 1.2.6 取消静音 Reparenting.usd、Mass_Properties.usd 和 Joint_Rigging.usd

取消静音 `Reparenting.usd`、`Mass_Properties.usd` 和 `Joint_Rigging.usd`。

展开 `Joint_Rigging.usd`，选择 `World` &rarr; `Full_Car`，然后按 `F` 键让 ackermann 机器人适配到屏幕。

<figure style="text-align: center;">
    <img src="Images/Unmute_Three.gif" alt="Unmute the Next Three Layers" width="800"/>    
    <figcaption>取消静音接下来的三层</figcaption>
</figure>

这些图层会重排场景树、应用正确的质量属性，并修复多个关节问题。

#### 1.2.7 仿真机器人

现在按 `play`；车辆应再次正常仿真且无错误。

<figure style="text-align: center;">
    <img src="Images/Bounce.gif" alt="Simulate Vehicle with Rigged Joints" width="800"/>    
    <figcaption>仿真已完成关节绑定的车辆</figcaption>
</figure>

#### 1.2.8 取消静音剩余图层

取消静音 `Materials.usd`、`Cameras.usd` 和 `Make_Asset.usd`。

<figure style="text-align: center;">
    <img src="Images/Unmute_Remaining.gif" alt="Unmute Remaining Layers" width="800"/>    
    <figcaption>取消静音剩余图层</figcaption>
</figure>

如果你用新的 CAD 导入替换 `Full_Car_Base.usd`，这些图层会把同样的修改应用到新模板版本，从而得到可直接在场景中驾驶的资源。

### 1.3 为 F1Tenth 车辆添加 ROS Isaac Sim bridge Action Graph

接下来，我们将为 `F1Tenth` 资源添加两个机器人操作系统（ROS）动作图，以便它能够向 ROS 发送图像并接收 ROS 控制。

#### 1.3.1 将 `ROS_Actiongraph.usd` 添加到流水线

从内容浏览器拖拽 `ROS_Actiongraph.usd`，并放入 **Layer** 窗口，确保其位于所有其他子层之上。

<figure style="text-align: center;">
    <img src="Images/Add_ActionGraphs.gif" alt="Add ROS Action Graphs to the Scene" width="800"/>    
    <figcaption>将 ROS Action Graph 添加到场景</figcaption>
</figure>

#### 1.3.2 查看场景变化

前往场景树，查看新增到场景中的两个 action graph 节点。

<figure style="text-align: center;">
    <img src="Images/Added_ActionGraphs.gif" alt="View Added Action Graphs in the Stage Tree" width="800"/>    
    <figcaption>在场景树中查看新增 Action Graph</figcaption>
</figure>

该图层像宏一样，将两个 action graph 添加到 *Full_Car* prim 下。`ROS_Sensors` 图会发布模板中的相机和传感器，供其他 ROS 节点订阅；`ROS_Ackermann_Drive` 图会监听 ROS 驾驶指令，从而让车辆被其他 ROS 节点控制。

> **_NOTE_**: 你可以直接打开 `F1Tenth_ROS.usd` 来快速对齐到当前进度。

### 1.4 创建赛道 USD 场景

现在车辆已可进行物理仿真，我们将创建一个带赛道的场景并把车辆加入其中。

#### 1.4.1 打开 `Racing_Grid_Start.usd`

在内容浏览器中找到 `Racing_Grid_Start.usd`，双击打开。

<figure style="text-align: center;">
    <img src="Images/Open_Racing_Grid_Start.gif" alt="Open Racing_Grid_Start.usd" width="800"/>    
    <figcaption>打开 Racing_Grid_Start.usd</figcaption>
</figure>

#### 1.4.2 将 `F1Tenth_ROS.usd` 添加到场景

将车辆添加到场景：从内容浏览器拖拽 `F1Tenth_ROS.usd` 资源，放入场景树窗口。

<figure style="text-align: center;">
    <img src="Images/Add_Car.gif" alt="Add the Car to the Scene" width="800"/>    
    <figcaption>将车辆添加到场景</figcaption>
</figure>

#### 1.4.3 将机器人旋转 90 度

在场景树中点击 `F1Tenth_ROS` prim，并在属性面板中将其 `Z` 轴旋转设置为 `-90`。

<figure style="text-align: center;">
    <img src="Images/Rotate_Car.gif" alt="Rotate the Car -90 degrees about the Z-axis" width="800"/>    
    <figcaption>绕 Z 轴将车辆旋转 -90 度</figcaption>
</figure>

#### 1.4.4 仿真机器人

你可以按 `play` 启动物理仿真，按 `stop` 重置仿真。请注意，车辆在接收到 ROS 消息前轮子会被锁住，因此仿真时不会自行滚动。

<figure style="text-align: center;">
    <img src="Images/Car_Simulation.gif" alt="Simulate the Car in the Scene" width="800"/>    
    <figcaption>在场景中仿真车辆</figcaption>
</figure>

> **_NOTE_**: 若要快速对齐到当前进度，请在内容浏览器中打开 `Racing_Grid.usd`。

### 1.5 编写 ROS 2 节点手动控制机器人

接下来，我们将用 Python 编写一个 ROS 2 节点来手动控制机器人。

> **_NOTE_**: 如果你是 Python 新手，请注意代码缩进至关重要！缩进定义作用域，缩进不正确代码将无法正常工作。你将插入的每行代码注释都已正确缩进；如果你从本教程复制粘贴代码，请与源码中的对应注释对齐，并再次检查缩进是否一致。

#### 1.5.1 在 Visual Studio Code 中打开 `sample-ackermann-amr` 文件夹

在终端运行以下命令，切换到 sample-ackermann-amr 目录并在 Visual Studio Code 中打开：

```bash
cd ~/source/sample-ackermann-amr/
code .code
```

<figure style="text-align: center;">
    <img src="Images/Open_VSCode.gif" alt="Launch VS Code" width="800"/>    
    <figcaption>启动 VS Code</figcaption>
</figure>

#### 1.5.2 打开 *teleop_ackermann_key_start*

接着，打开位于 *ros2_f1_tenth_trainer* 中的 *teleop_ackermann_key_start.py*。

<figure style="text-align: center;">
    <img src="Images/Open_Teleop.gif" alt="Open teleop_ackermann_key_start.py" width="800"/>
    <figcaption>打开 <em>teleop_ackermann_key_start.py</em></figcaption>
</figure>

该 ROS 节点使用 `pynput` 获取键盘事件。它检测按键并将其作为 ROS 消息发送，以便其他 ROS 节点监听并响应。

#### 1.5.3 响应按键

然后，在 `on_press` 函数中加入以下代码：

```python
# 1.5.3 Create ROS Messages based on keys pressed
if key.char == 'w':
    self.drive_msg.drive.speed = 2.0 # Drive Forward
elif key.char == 's':
    self.drive_msg.drive.speed = -2.0 # Drive Backward
elif key.char == 'a':
    self.drive_msg.drive.steering_angle = 0.523599  # Turn left by 30 degrees
elif key.char == 'd':
    self.drive_msg.drive.steering_angle = -0.523599  # Turn right by 30 degrees
```

这段代码会响应 `wasd` 键，控制车辆转向与行驶。

<details>
    <summary>Completed Code</summary>

```Python
def __init__(self):
    super().__init__('keyboard_teleop')
    # 1. Create the publisher and message
    self.publisher_ = self.create_publisher(AckermannDriveStamped, 'ackermann_cmd', 10)
    self.drive_msg = AckermannDriveStamped()
    self.listener = keyboard.Listener(on_press=self.on_press, on_release=self.on_release)
    self.listener.start()
    self.timer_period = 0.1  # seconds
    self.timer = self.create_timer(self.timer_period, self.publish_cmd)

def on_press(self, key):
    try:
        # 2. Create ROS Messages based on keys pressed
        if key.char == 'w':
            self.drive_msg.drive.speed = 2.0 # Drive Forward
        elif key.char == 's':
            self.drive_msg.drive.speed = -2.0 # Drive Backward
        elif key.char == 'a':
            self.drive_msg.drive.steering_angle = 0.523599  # Turn left by 30 degrees
        elif key.char == 'd':
            self.drive_msg.drive.steering_angle = -0.523599  # Turn right by 30 degrees
    except AttributeError:
        pass

def on_release(self, key):
    try:
        # 3. If no keys are pressed, stop the car
        if key.char in ['w', 's']:
            self.drive_msg.drive.speed = 0.0 # stop driving
        elif key.char in ['a', 'd']:
            self.drive_msg.drive.steering_angle = 0.0 # stop turning
    except AttributeError:
        pass

def publish_cmd(self):
    # 4. Publish the Message
    self.drive_msg.header.frame_id = "f1_tenth"
    self.drive_msg.header.stamp = self.get_clock().now().to_msg()
    self.publisher_.publish(self.drive_msg)
```
</details>

#### 1.5.4 启动 ROS 节点

要运行 ROS2 节点，打开终端并执行以下命令：

```bash
cd ~/source/sample-ackermann-amr/ros2_f1_tenth_trainer
```

然后用以下命令启动 ROS2 节点：

```bash
python3 teleop_ackermann_key_start.py
```

如果遇到问题，可直接运行完成版代码：

```bash
python3 teleop_ackermann_key.py
```

#### 1.5.5 切换到追踪相机

点击视口左上角的相机图标，切换到 `Cameras` &rarr; `camera_chase`。

<figure style="text-align: center;">
    <img src="Images/Chase_Camera.gif" alt="Change to the chase camera" width="800"/>
    <figcaption>切换到追踪相机</em></figcaption>
</figure>

#### 1.5.6 启动 Omniverse 仿真

打开 Omniverse，点击 `play` 按钮或按 `spacebar` 启动物理仿真。

<figure style="text-align: center;">
    <img src="Images/1_5_6_Start_Simulation.gif" alt="Start the simulation" width="800"/>
    <figcaption>启动仿真</em></figcaption>
</figure>

#### 1.5.7 在场景中驾驶车辆

使用 `wasd` 键在场景中驾驶车辆。

<figure style="text-align: center;">
    <img src="Images/1_5_7_Drive_Car.gif" alt="Drive the car with the WASD keys" width="800"/>
    <figcaption>使用 WASD 键驾驶车辆</em></figcaption>
</figure>

注意：如果你当前选中了终端或文本框等文本输入控件，它会捕获按键输入。

> **_NOTE_**: 驾驶时车辆会打滑吗？将此材质应用到你场景中的所有地面平面，否则摩擦力只有预期的一半！

#### 1.5.8 停止仿真

点击 `stop` 按钮或按 `spacebar` 停止并重置仿真。

<figure style="text-align: center;">
    <img src="Images/1_5_8_Stop_Simulation.gif" alt="Stop the simulation" width="800"/>
    <figcaption>停止仿真</em></figcaption>
</figure>

#### 1.5.9 停止 ROS 节点

选中 ROS 节点所在终端并按 `ctrl + c` 停止节点。

> **_CHALLENGE_**: 请记住，`teleop_ackermann_key.py` 会在你采集用于 AI 模型训练的标注数据时用于驾驶车辆。基于这一点，你会如何改进控制方式，让数据采集更容易？

## 2 编写 Omniverse 扩展以训练驾驶模型

现在我们已经能让机器人在环境中进行物理仿真，下一步是采集标注数据并训练一个可自主驾驶的模型。

### 2.1 Ackermann Trainer 扩展用户界面

本节我们将创建 Ackermann Trainer 扩展的图形用户界面。

#### 2.1.1 训练工作流概览

要为 AMR 训练一个基于计算机视觉的监督学习 AI，需要以下步骤：

* 从机器人相机采集图像。
* 给图像添加模型需要预测的标注
* 使用数据集训练模型
* 验证模型训练是否足够好
* 保存模型，以便真正用于驱动自主机器人！

以下是引导用户完成该流程的界面：

<figure style="text-align: center;">
    <img src="Images/Trainer_UI.png" alt="The Ackermann Trainer Window User Interface" width="600"/>
    <figcaption>Ackermann Trainer 窗口用户界面</figcaption>
</figure>

窗口控件说明如下。

1. `Capture` 按钮用于抓取当前视口、保存副本并在界面中显示。
2. 抓取到的视口图像会显示在这里。
3. 点击抓取图像可将点击坐标写入该图像作为标注。
4. `Count` 显示当前已加载数据集中标注图像数量。
5. `Train` 按钮每次训练一个 epoch
6. `Evaluate` 会持续抓取当前视口并用当前模型进行评估。
7. 每次 `Evaluate` 迭代，预测点会显示为绿色圆点。再次点击 `Evaluate` 可停止评估。
8. `Model Path` 属性决定模型加载与保存的文件名。
9. `Load Model` 按钮加载模型。
10. `Save Model` 按钮保存模型。

#### 2.1.2 将视口抓取到文件

接下来我们编写其中大部分 UI 元素代码。在 VS Code 中进入 *exts/omni.sample.ackermann_amr_trainer/omni/sample/ackermann_amr_trainer*，打开 `ackermann_trainer_window_start.py`，找到 `capture_image` 函数。输入以下代码片段将视口抓取到文件：

```python
# 2.1.2 Capture the Viewport to File
viewport = get_active_viewport()
capture_viewport_to_file(viewport, file_path=file_path)
```

当你点击 `Capture` 按钮时，会调用 `OnCapture`。`OnCapture` 会异步调用 `capture_image`，随后调用 `replace_image`。

#### 2.1.3 更新 UI 缩略图

在 `replace_image` 函数中，将 `self.file_name` 填入 `ui.Image()` 构造函数，如下所示：

```python
# 2.1.3 Update the image from the capture
ui.Image(self.file_path)
```

`replace_image` 函数会重绘缩略图及其标注。

#### 2.1.4 将标注加入数据集

界面中显示的图像可点击，点击时会触发 `onMouseReleased`。加入以下代码，捕获点击坐标并将图像及其标注加入模型数据集。

```python
# 2.1.4 Capture Click Position
self.click_x, self.click_y = canvas.screen_to_canvas(x, y)

# 2.1.4 Add Image to Dataset
self.file_path = self.model.add_item(self.click_y,
                                     self.click_x,
                                     self.file_path)
```

> **_NOTE_**: `add_item` 函数是 `ackermann_amr_model` 的成员，将在 2.2 节讨论。

#### 2.1.5 更新图像标注

接下来回到 `replace_image`，设置红色标注点的 `x` 和 `y` 位置。做法是在红点上方和左侧的 spacer 中加入 `self.click_x` 与 `self.click_y`：

```python
# 2.1.5 Set Annotation Y-Position
ui.Spacer()
with ui.HStack(height=self.click_y):
    # 2.1.5 Set Annotation Z-Position
    ui.Spacer(width=self.click_x)
    style = {"Circle": {"background_color": cl("#cc0000"),
                        "border_color": cl("#cc0000"),
                        "border_width": 2}}
    ui.Circle(width=10,
                height=10,
                alignment=ui.
                Alignment.LEFT_TOP,
                style=style)
```

这样就会在用户点击处绘制红点。

#### 2.1.6 训练模型

接下来，在 `train` 函数中添加以下代码以训练模型：

```python
# 2.1.6 Train AI Model
self.model.train()
```

此函数每次执行会训练模型一个 epoch。

> **_NOTE_**: 模型及训练函数会在 2.2 节讨论

#### 2.1.7 评估模型

将视口抓取代码添加到 `on_update`：

```python
# 2.1.7 Capture the Viewport to Buffer
viewport_api = get_active_viewport()
capture_viewport_to_buffer(viewport_api, self.on_viewport_captured)
```

这会把视口抓取到缓冲区并调用 `on_viewport_captured`。在 `on_viewport_captured` 中添加以下代码，评估该次抓取的视口图像：

```python
# 2.1.7 Evaluate Viewport Image
self.prediction_y, self.prediction_x = self.model.Evaluate(buffer,
                                                            buffer_size,
                                                            width,
                                                            height,
                                                            self.thumbnail_width,
                                                            self.thumbnail_height)
```

> **_NOTE_**: `Evaluate` 函数位于 `ackermann_amr_model`，将在 2.2 节讨论。

本扩展中的模型评估功能可通过切换按钮启停。开启时，扩展每 30 帧将当前视口送入 AI 模型，并持续在窗口缩略图上标注预测坐标；关闭时不执行评估。

#### 2.1.8 加载和保存模型

该流程最后一步是加载和保存模型，使用如下函数（分别绑定 `load` 与 `save` 按钮回调）：

```python
# 2.1.8 Load the Model
def onLoadModel(self):
    self.model.load(self.model_path_model.as_string) 

# 2.1.8 Save the Model
def onSaveModel(self):
    self.model.save(self.model_path_model.as_string)
```

<details>    
    <summary>Completed Code</summary> 

```python    
def __init__(self, *args, **kwargs):
    self.file_path = ""
    self.click_x = 0
    self.click_y = 0
    self.prediction_x = 0
    self.prediction_y = 0
    self.thumbnail_height = 300
    self.thumbnail_width = 600

    # Configure Directory Where Data Will Be Saved
    self.save_dir = tempfile.gettempdir()
    self.save_dir = os.path.join(self.save_dir, 'road_following')
    if not os.path.exists(self.save_dir):
        os.mkdir(self.save_dir)

    self.save_dir = os.path.join(self.save_dir, 'apex')
    if not os.path.exists(self.save_dir):
        os.mkdir(self.save_dir)
    
    # Initialize AI Model
    self.model = ackermann_amr_model(self.thumbnail_height,
                                        self.thumbnail_width,
                                        self.save_dir)

    self.update_stream = omni.kit.app.get_app().get_update_event_stream()
    self.frame_update_count = 0

    self.ov_update = None

    self.build_ui()

# Capture Image
def onCapture(self):
    # Get Filename
    filename = '%s.png' % (str(uuid.uuid1()))
    self.file_path = os.path.join(self.save_dir, filename)

    # Request Image Capture Asynchronously
    asyncio.ensure_future(self.capture_image(self.replace_image,
                                                self.file_path))

# Capture the Viewport to File
async def capture_image(self, on_complete_fn: callable, file_path) -> str:
    # 2.1.2 Capture the Viewport to File
    viewport = get_active_viewport()
    capture_viewport_to_file(viewport, file_path=file_path)

    # Wait for the Capture to Complete
    if on_complete_fn:
        await omni.kit.app.get_app().next_update_async()
        await omni.kit.app.get_app().next_update_async()
        # Update the User Interface
        on_complete_fn()

# Thumbnail Clicked Callback
def onMouseReleased(self, x, y, button, modifier, canvas):

    # 2.1.4 Capture Click Position
    self.click_x, self.click_y = canvas.screen_to_canvas(x, y)

    # 2.1.4 Add Image to Dataset
    self.file_path = self.model.add_item(self.click_y,
                                            self.click_x,
                                            self.file_path)

    # Update Image Annotation        
    self.replace_image()

    # Update Count
    self.count_model.set_value(str(len(self.model.dataset)))

# Replace the Thumbnail with the latest image
def replace_image(self):

    counter = 0
    while not os.path.exists(self.file_path) and counter < 10:
        time.sleep(0.1)
        counter += 1

    with self.ClickableCanvas:
        with ui.ZStack():
            # 2.1.3 Update the image from the capture
            ui.Image(self.file_path)
            with ui.VStack():
                # 2.1.5 Set Annotation Y-Position
                ui.Spacer()
                with ui.HStack():
                    # 2.1.5 Set Annotation Z-Position
                    ui.Spacer(width=self.click_x)
                    style = {"Circle": {"background_color": cl("#cc0000"),
                                        "border_color": cl("#cc0000"),
                                        "border_width": 2}}
                    ui.Circle(width=10,
                                height=10,
                                alignment=ui.
                                Alignment.LEFT_TOP,
                                style=style)
            # Add Prediction Dot
            with ui.VStack():
                ui.Spacer(height=self.prediction_y)
                with ui.HStack():
                    ui.Spacer(width=self.prediction_x)
                    style = {"Circle": {"background_color": cl("#00cc00"),
                                        "border_color": cl("#00cc00"),
                                        "border_width": 2}}
                    ui.Circle(width=10,
                                height=10,
                                alignment=ui.Alignment.LEFT_TOP,
                                style=style)

# Train the AI Model
def train(self):

    self.train_button.enabled = False

    # 2.1.6 Train AI Model
    self.model.train()

    self.train_button.enabled = True
    carb.log_info("Training Complete")

# Turn Evaluation On and Off
def toggle_eval(self, model):
    # Toggle Evaluation On and Off
    if self.eval_model.get_value_as_bool():
        self.ov_update = self.update_stream.create_subscription_to_pop(
            self.on_update,
            name="Eval_Subscription")
    else:
        self.ov_update.unsubscribe()

# Omniverse Update Callback
def on_update(self, e: carb.events.IEvent):
    # Capture the Viewport Every 30 Frames
    self.frame_update_count += 1

    if self.frame_update_count % 30 == 0:
        self.frame_update_count = 1
        # 2.1.7 Capture the Viewport to Buffer
        viewport_api = get_active_viewport()
        capture_viewport_to_buffer(viewport_api, self.on_viewport_captured)

# Evaluate the Viewport with the AI Model
def on_viewport_captured(self, buffer, buffer_size, width, height, format):

    # 2.1.7 Evaluate Viewport Image
    self.prediction_y, self.prediction_x = self.model.Evaluate(buffer,
                                                                buffer_size,
                                                                width,
                                                                height,
                                                                self.thumbnail_width,
                                                                self.thumbnail_height)

    self.replace_image()

# 2.1.8 Load Model
def onLoadModel(self):
    self.model.load(self.model_path_model.as_string) 

# 2.1.8 Save Model
def onSaveModel(self):
    self.model.save(self.model_path_model.as_string)

# Build the UI
def build_ui(self):
    # Build UI
    self._window = ui.Window("Ackermann AMR Trainer", width=600, height=500)
    with self._window.frame:
        with ui.ScrollingFrame():
            with ui.VStack():
                ui.Spacer(height=40)
                # Capture Image
                with ui.HStack(height=self.thumbnail_height):
                    with ui.HStack():
                        ui.Spacer()
                        self.ClickableCanvas = ui.CanvasFrame(
                            draggable=False,
                            width=self.thumbnail_width,
                            height=self.thumbnail_height)
                        self.ClickableCanvas.set_mouse_released_fn(
                            lambda x, y, b, m, c=self.ClickableCanvas:
                            self.onMouseReleased(x, y, b, m, c))
                        ui.Spacer()

                # Capture Button
                with ui.HStack(height=40):
                    ui.Spacer()
                    ui.Button(
                        "Capture",
                        clicked_fn=lambda: self.onCapture(), 
                        style={"margin": 5}, 
                        height=30,
                        width=self.thumbnail_width)
                    ui.Spacer()

                # Count Widget
                with ui.HStack(height=40):
                    ui.Spacer()
                    ui.Label(
                        'Count: ',
                        style={"margin": 5},
                        width=self.thumbnail_width/2,
                        alignment=ui.Alignment.RIGHT_CENTER)
                    self.count_model = ui.SimpleStringModel(
                        str(len(self.model.dataset)))
                    ui.StringField(
                        self.count_model,
                        style={"margin": 5},
                        height=30,
                        width=self.thumbnail_width/2)
                    ui.Spacer()

                # Train and Eval Buttons
                with ui.HStack(height=40):                       
                    ui.Spacer()
                    self.train_button = ui.Button(
                        "Train",
                        clicked_fn=lambda: self.train(),
                        style={"margin": 5},
                        height=30,
                        width=self.thumbnail_width/2)
                    self.eval_button = ui.ToolButton(
                        text="Evaluate",
                        style={"margin": 5},
                        height=30,
                        width=self.thumbnail_width/2)
                    self.eval_model = self.eval_button.model
                    self.eval_model.add_value_changed_fn(
                        lambda m: self.toggle_eval(m))
                    ui.Spacer()

                # Model File Path Widget
                with ui.HStack(height=40):
                    ui.Spacer()
                    ui.Label(
                        'model path: ',
                        style={"margin": 5},
                        height=30, width=self.thumbnail_width/2,
                        alignment=ui.Alignment.RIGHT_CENTER)
                    self.model_path_model = ui.SimpleStringModel(
                        'road_following_model.pth')
                    ui.StringField(
                        self.model_path_model,
                        style={"margin": 5},
                        height=30,
                        width=self.thumbnail_width/2)
                    ui.Spacer()

                # Model Load and Save Buttons
                with ui.HStack(height=40):
                    ui.Spacer()
                    ui.Button(
                        "load model",
                        clicked_fn=lambda: self.onLoadModel(),
                        style={"margin": 5},
                        height=30,
                        width=self.thumbnail_width/2)
                    ui.Button(
                        "save model",
                        clicked_fn=lambda: self.onSaveModel(),
                        style={"margin": 5},
                        height=30,
                        width=self.thumbnail_width/2)
                    ui.Spacer()

                ui.Spacer()
```

</details>

### 2.2 用于训练与驱动 AMR 的 Pytorch 模型

有了清晰的用户界面来引导训练流程后，扩展开发的下一步是实现 AI 模型及其训练和评估函数。

#### 2.2.1 打开 `ackermann_amr_policy_start.py`

在 `exts/omni.sample.ackermann_amr_trainer/omni/sample/ackermann_amr_trainer` 文件夹中打开 `ackermann_amr_policy_start.py`。这个类定义了 AI 模型的结构。本例使用了基于 resnet18 的典型全连接模型。若你想深入了解神经网络原理，强烈推荐 Deep Learning Institute 的 [*Getting Started With Deep Learning*](https://courses.nvidia.com/courses/course-v1:DLI+S-FX-01+V1/)。该 AI 策略的主要组成包括：

1. 基础模型
2. 层之间的连接方式
3. 节点激活方式
4. 图像处理方式
5. 前向传播方式

#### 2.2.2 添加图像处理变换

要进行图像预处理，请在 `ackermann_amr_policy.__init__(self)` 中添加以下代码：

```python
# 2.3.2 Image Processing Transform
self.transform = transforms.Compose([transforms.ColorJitter(0.2,
                                                            0.2,
                                                            0.2,
                                                            0.2),
                                        transforms.Resize((224,
                                                           224)),
                                        transforms.Normalize([0.485,
                                                              0.456,
                                                              0.406],
                                                             [0.229,
                                                              0.224,
                                                              0.225])])
```

该代码会调整图像亮度、对比度、饱和度和色相以提升训练效果，同时还会调整图像尺寸并进行归一化。

<details>
    <summary>Completed Code</summary>

```python
def __init__(self):
    super().__init__()
    # Initialize Base Model
    full_model = resnet18(weights=ResNet18_Weights.DEFAULT)

    # Configure Layer Connections
    self.model = nn.Sequential(*list(full_model.children())[:-1])
    self.fc = nn.Linear(512, 2)

    # Node Activation Function
    self.sigma = nn.Tanh()

    # 6.3.2 Image Processing Transform
    self.transform = transforms.Compose([transforms.ColorJitter(0.2,
                                                                0.2,
                                                                0.2,
                                                                0.2),
                                            transforms.Resize((224,
                                                            224)),
                                            transforms.Normalize([0.485,
                                                                0.456,
                                                                0.406],
                                                                [0.229,
                                                                0.224,
                                                                0.225])])
```

</details>

#### 2.2.3 打开 `ackermann_amr_data_start`

打开 `ackermann_amr_data_start.py`。该类用于存储标注图像，并将其提供给模型。

#### 2.2.4 将标注前置到图像文件名

在 `Add_Item` 函数中插入以下代码，在图像加入数据集时把坐标写入文件名前缀：

```python
# 2.2.4 Prepend file name with x and y coordinates for later loading
file_name = Path(file_path).stem
file_directory = os.path.dirname(file_path)
file_name = '%d_%d_%s.png' % (col, row, file_name)
full_path = os.path.join(file_directory, file_name)
os.rename(file_path, full_path)
file_path = full_path

return full_path
```

这就是标注与图像关联的方式，因此在你重新加载扩展时仍能读入数据集。

<details>
    <summary>Completed Code</summary>

```python
# Adding an image to the dataset
def Add_Item(self, row, col, width, height, file_path):
    # Read the image from file
    image = torchvision.io.read_image(file_path)

    # Save the image raw data
    self._raw_images.append((image[:-1]/255).float().unsqueeze(0))

    # Convert from `click` coordinates to image coordinates
    x, y = self.rowcol2xy(row, col, height, width)

    # Process and save click annotation
    col_ratio = float(col/width)
    row_ratio = float(row/height)
    self._raw_click.append([row, col])
    self._raw_ratio.append([row_ratio, col_ratio])
    self._raw_coords.append([x, y])

    # Convert data to pytorch-compatible values
    self._click_tensor = torch.from_numpy(
        np.array(self._raw_click)).float().to(self.device)
    self._ratio_tensor = torch.from_numpy(
        np.array(self._raw_ratio)).float().to(self.device)
    self._coords_tensor = torch.from_numpy(
        np.array(self._raw_coords)).float().to(self.device)
    self._image_tensor = torch.cat(self._raw_images, dim=0).to(self.device)
    self._total_length = self._image_tensor.shape[0]

    # 2.2.4 Prepend file name with x and y coordinates for later loading
    file_name = Path(file_path).stem
    file_directory = os.path.dirname(file_path)
    file_name = '%d_%d_%s.png' % (col, row, file_name)
    full_path = os.path.join(file_directory, file_name)
    os.rename(file_path, full_path)
    file_path = full_path

    return full_path
```
</details>

#### 2.2.5 打开 `ackermann_amr_model_start`

最后，`ackermann_amr_model` 负责训练并评估可驱动 AMR 的 AI 模型。

#### 2.2.6 在 `train` 函数中加载训练数据

在 `train` 函数中添加以下代码，加载标注数据集：

```python
# 2.2.6 Load Training Data
loader = DataLoader(self.dataset, batch_size=10, shuffle=True)
```

数据加载完成后，训练循环即可正确训练模型。

#### 2.2.7 将视口抓取加载到 GPU

在 `evaluate` 函数中添加以下代码，将捕获的视口缓冲区转换为 pytorch 可用图像并传到 GPU：

```python
# 2.2.7 Load the viewport capture from buffer and add it to the GPU
img = PIL.Image.frombuffer('RGBA',
                           (source_width, source_height),
                           content.contents)
tensor_image = transforms.functional.to_tensor(img)
image = tensor_image[:3, ...].to(self.device)
```

至此，你的模型已完成。

<details>
    <summary>Completed Code</summary>

```python
# Train Model
def train(self):

    time.sleep(0.1)

    mse = torch.nn.MSELoss(reduction='mean')
    optimizer = optim.Adam(self.model.parameters(),
                            lr=1E-4,
                            weight_decay=1E-5)

    # 2.2.6 Load Training Data
    loader = DataLoader(self.dataset, batch_size=10, shuffle=True)

    self.model.train()
    temp_losses = []
    for images, coords in loader:
        prediction = self.model(images)
        optimizer.zero_grad()
        loss = mse(prediction, coords)
        loss.backward()
        optimizer.step()
        temp_losses.append(loss.detach().item())
    print(np.mean(temp_losses))

# Evaluate Model
def Evaluate(self,
                buffer,
                buffer_size,
                source_width,
                source_height,
                dest_width,
                dest_height):
    try:
        ctypes.pythonapi.PyCapsule_GetPointer.restype = ctypes.POINTER(
            ctypes.c_byte * buffer_size)
        ctypes.pythonapi.PyCapsule_GetPointer.argtypes = [ctypes.py_object,
                                                            ctypes.c_char_p]
        content = ctypes.pythonapi.PyCapsule_GetPointer(buffer, None)
    except Exception as e:
        carb.log_error(f"Failed to capture viewport: {e}")
        return

    # Evaluate Model
    self.model.eval()

    # 2.2.7 Load the viewport capture from buffer and add it to the GPU
    img = PIL.Image.frombuffer('RGBA',
                                (source_width, source_height),
                                content.contents)
    tensor_image = transforms.functional.to_tensor(img)
    image = tensor_image[:3, ...].to(self.device)

    mean = torch.Tensor([0.485, 0.456, 0.406]).cuda()
    std = torch.Tensor([0.229, 0.224, 0.225]).cuda()
    image.sub_(mean[:, None, None]).div_(std[:, None, None])
    img = image[None, ...]

    prediction = self.model(img)
    rows = dest_height
    cols = dest_width
    self.prediction_y, self.prediction_x = self.dataset.xy2rowcol(
        *prediction.squeeze().cpu(),
        num_rows=rows, num_cols=cols)

    carb.log_info(
        "prediction made: %.1f %.1f" % (
            self.prediction_x, self.prediction_y))

    return [self.prediction_y, self.prediction_x]
```
</details>

扩展现已完成。

### 2.3 采集数据

扩展完成后，你就可以用它采集带标注的图像数据集。

#### 2.3.1 启动 ROS 节点

为启用车辆控制，打开终端并运行以下命令：

```bash
cd ~/source/sample-ackermann-amr/ros2_f1_tenth_trainer
python3 teleop_ackermann_key.py
```

#### 2.3.2 切换到左侧相机

打开 Omniverse，点击视口左上角相机图标，切换到 `Cameras` &rarr; `Camera_Left`

<figure style="text-align: center;">
    <img src="Images/Left_Camera.gif" alt="Change to the chase camera" width="600"/>
    <figcaption>切换到追踪相机</figcaption>
</figure>

#### 2.3.3 启动 Omniverse 仿真

点击 `play` 按钮或按 `spacebar` 启动物理仿真。

<figure style="text-align: center;">
    <img src="Images/1_5_6_Start_Simulation.gif" alt="Start the simulation" width="600"/>
    <figcaption>启动仿真</figcaption>
</figure>

#### 2.3.4 在场景中驾驶车辆

使用 `WASD` 键在场景中驾驶车辆。

<figure style="text-align: center;">
    <img src="Images/1_5_7_Drive_Car.gif" alt="Drive the car around the track" width="600"/>
    <figcaption>驾驶车辆绕赛道行驶</figcaption>
</figure>

#### 2.3.5 抓取一张图像

在 `Ackermann AMR Trainer` 中点击 `Capture` 按钮抓取一张图像。

<figure style="text-align: center;">
    <img src="Images/Capture.gif" alt="Capture one image" width="600"/>
    <figcaption>抓取一张图像_</figcaption>
</figure>

这会抓取当前视口并保存到临时目录。

#### 2.3.4 标注一张图像

点击图像中车辆应驶向的位置点。

<figure style="text-align: center;">
    <img src="Images/Annotate_Image.gif" alt="Annotate one image" width="600"/>
    <figcaption>标注一张图像</figcaption>
</figure>

这会把你点击的坐标写入图像作为标注。

#### 2.3.4 训练模型

点击 `Train` 按钮，将模型训练一个 epoch。

<figure style="text-align: center;">
    <img src="Images/Train_Model.gif" alt="Train the model for one epoch per click" width="600"/>
    <figcaption>每次点击训练一个 epoch</figcaption>
</figure>

当前模型 loss 会在控制台以 `information` 级别打印。

#### 2.3.5 保存模型

在 `Ackermann AMR Trainer` 扩展中点击 `save model` 按钮保存模型。

#### 2.3.6 打开/关闭评估

点击 `Evaluate` 按钮开启模型评估；再次点击可关闭。

<figure style="text-align: center;">
    <img src="Images/Evaluate.gif" alt="Click the evaluate button to turn evaluation on and off" width="600"/>
    <figcaption>点击 evaluate 按钮打开或关闭评估</figcaption>
</figure>

> **_WARNING_**: 评估时送入模型的是视口，而不是扩展中的缩略图。如果你在评估期间驾驶车辆，绿点显示的是车辆**当前位置**的预测，而不是扩展缩略图中展示的位置。

> **_Challenge_**: 试试看你能否训练出可控制机器人的模型。它不必完美，只需能根据车辆位置大致正确判断“更偏左”或“更偏右”。如下一节所示，配合合适控制器代码，不完美模型也能很好工作。通常可用模型需要约 400 张标注图像并训练 5-10 个 epoch。训练时要同时沿理想与非理想路线行驶，既教会机器人理想路径，也教会它偏离后如何回到赛道。

## 3 创建 ROS 2 节点自动控制车辆

当你拥有理论上可控车的训练模型后，下一步是将模型部署到真正控制机器人的 ROS 节点。

### 3.1 打开 `model_evaluate_start.py`

打开 `ros2_f1_tenth_trainer/model_evaluate_start.py`。该类初始化时会加载用户训练并保存的模型。随后它订阅 Isaac Sim 发布的视口图像，并据此预测用户会在图像上的点击位置。本节我们将基于该预测进行控制。

### 3.2 计算转向角

首先，在 `image_callback` 中，根据预测的 `x` 和 `y` 值计算原始转向角：

```python
# 3.2. Compute Steering Angle
forward = np.array([0.0, -1.0])

offset = np.array([0.0, 1.0])

traj = np.array([prediction_x.item(), prediction_y.item()]) - offset

unit_traj = traj / np.linalg.norm(traj)
unit_forward = forward / np.linalg.norm(forward)
steering_angle = np.arccos(np.dot(unit_traj, unit_forward)) / 2.0 - np.deg2rad(15.0)
```

这里我们使用前向向量与“从底部中心点到标注点”向量的点积来计算转向角。

<figure style="text-align: center;">
    <img src="Images/Steering_Angle.png" alt="Steering Angle Schematic" width="600"/>
    <figcaption>转向角示意图</figcaption>
</figure>

> **_Tip_**  请注意最后一行对转向角做了几项调整：先减半，再偏置十五度。这些修正会显著影响你让车辆高速稳定行驶的成功率！由于训练赛道只有左转，模型对左侧存在偏置。我们引入反向偏置帮助车辆直行并在需要时右转。你也许可以找到更好的偏置值！另外，我们发现车辆在大角度转弯时有时无法恢复，因此用缩放系数缩小所有角度以让行驶更平稳。同样，这个系数你也可能找到更优取值。

### 3.3 创建并发送 ROS 消息

其次，通过如下代码创建并发送 ROS 消息：

```python
# 2. Create and Send Message
msg = AckermannDriveStamped()

msg.header.frame_id = "f1_tenth"
msg.header.stamp = self.get_clock().now().to_msg()
msg.drive.steering_angle =  steering_angle

# Challenge: Increase the drive speed as much as you can! 
msg.drive.speed = 2.0

self.publisher.publish(msg)
```

这段代码与键盘控制车辆时的代码非常相似。区别在于这里不读取键盘输入，而是用模型预测值来决定转向与油门。

<details>
    <summary>Completed Code</summary>

```Python
def image_callback(self, msg):

    width = msg.width
    height = msg.height

    # Evaluate Model
    self.model.eval()
    img = PIL.Image.frombuffer('RGB', (width, height), msg.data.tobytes())
    tensor_image = transforms.functional.to_tensor(img)
    image = tensor_image[:3, ...].to(self.device)

    mean = torch.Tensor([0.485, 0.456, 0.406]).cuda()
    std = torch.Tensor([0.229, 0.224, 0.225]).cuda()
    image.sub_(mean[:, None, None]).div_(std[:, None, None])
    img = image[None, ...]

    prediction = self.model(img)

    prediction_x, prediction_y = self.xy2rowcol(*prediction.squeeze().cpu())

    # 1. Compute Steering Angle
    forward = np.array([0.0, -1.0])

    offset = np.array([0.0, 1.0])

    traj = np.array([prediction_x.item(), prediction_y.item()]) - offset

    import math
    unit_traj = traj / np.linalg.norm(traj)
    unit_forward = forward / np.linalg.norm(forward)
    steering_angle = np.arccos(np.dot(unit_traj, unit_forward)) / 2.0 - np.deg2rad(15.0)

    # 2. Create and Send Message
    msg = AckermannDriveStamped()

    msg.header.frame_id = "f1_tenth"
    msg.header.stamp = self.get_clock().now().to_msg()
    msg.drive.steering_angle =  steering_angle

    # Challenge: Increase the drive speed as much as you can!
    msg.drive.speed = 2.0

    self.publisher.publish(msg)
```
</details>

### 3.4 运行模型

要运行模型，请将 `road_following_model.pth` 替换为你训练好的模型，然后在 `ros2_f1_tenth_trainer` 目录执行以下命令并启动 Omniverse 仿真。

```bash
python3 model_evaluate_start.py
```

> **_NOTE_**: 如有需要，请使用最终代码：`model_evalaute.py`。

#### 3.5 启动仿真

打开 Omniverse，点击 `play` 图标或按 `spacebar` 启动仿真。

<figure style="text-align: center;">
    <img src="Images/1_5_6_Start_Simulation.gif" alt="Start the simulation and watch the robot drive itself!" width="600"/>
    <figcaption>启动仿真并观看机器人自动驾驶！</figcaption>
</figure>

> **_Challenge_**: 提高行驶速度会显著影响圈速。你最多能提高到多少？能否把恒定车速改为可变车速？

## 结论

请花一点时间回顾你刚完成的工作：你已经把一个 ackermann AMR 从概念变成了能在虚拟赛道上自主行驶的智能体。你还使用了 ROS，因此可以将这个通过合成数据训练出的模型部署到真实机器人。做得很棒！

## 附录：如何回滚你对本仓库所做的修改

如果你修改了某个文件后项目无法正常工作，又不确定如何处理，可以直接将仓库回退到初始状态。

打开终端并输入以下命令进入 git 仓库：

```bash
cd ~/source/sample-ackermann-amr
```

若你想保留新建文件，同时回退仓库原有文件的修改：

```bash
git reset
```

若你希望将仓库完全重置到原始状态，请使用以下命令：

```bash
git clean
```
