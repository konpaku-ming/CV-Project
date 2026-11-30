# PushT RHP 可视化

这个仓库提供一个基于 `gym-pusht` 的交互式 PushT 环境。程序使用 RHP contact predictor 根据物体的短时目标运动预测接触点、推动方向和推动距离，并把预测结果叠加到 pygame 窗口中。按键后，程序会规划推杆到接触位置，执行一次推动，并检查实际接触是否符合预测。

## 环境要求

- Linux、macOS 或 Windows
- Python 3.10–3.12
- 可以打开 pygame 图形窗口的桌面会话
- 运行官方 RHP 预测器时需要仓库中提供的模型检查点

依赖清单位于 [`requirement_list.txt`](requirement_list.txt)。默认安装 CPU 版 PyTorch，不要求 CUDA。

## 安装

```bash
git clone https://github.com/konpaku-ming/CV-Project.git
cd CV-Project

python3 -m venv .venv-pusht
source .venv-pusht/bin/activate       # Windows PowerShell 使用 .venv-pusht\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirement_list.txt
```

在 Windows 上，如果系统禁止创建符号链接，检查点目录需要手动补齐。PowerShell 可以执行下面的命令。

```powershell
New-Item -ItemType Directory -Force third_party\Receding-Horizon-Pushing\RHP_OCP\checkpoints | Out-Null
Copy-Item -Recurse -Force `
  third_party\Receding-Horizon-Pushing\RHP_OCP\model_100 `
  third_party\Receding-Horizon-Pushing\RHP_OCP\checkpoints\model_100
```

Linux 和 macOS 可以检查模型路径是否存在。

```bash
ls third_party/Receding-Horizon-Pushing/RHP_OCP/checkpoints/model_100/checkpoint_epoch_149.pth
```

如果该命令找不到文件，可以直接复制模型目录。

```bash
mkdir -p third_party/Receding-Horizon-Pushing/RHP_OCP/checkpoints
cp -r third_party/Receding-Horizon-Pushing/RHP_OCP/model_100 \
  third_party/Receding-Horizon-Pushing/RHP_OCP/checkpoints/model_100
```

## 启动官方 RHP 预测

在仓库根目录运行下面的命令。

```bash
python pusht_rhp_visualize.py \
  --backend rhp \
  --rhp-root third_party/Receding-Horizon-Pushing
```

程序启动后会打开 PushT 窗口。鼠标控制推杆的位置，物体是场景中的 T 形块，目标区域由环境显示。

## 按键操作

| 按键 | 操作 |
| --- | --- |
| 鼠标 | 在没有执行预测推动时移动推杆 |
| `P` | 计算一次短时 flow 对应的 RHP 接触预测 |
| `E` | 执行当前预测的一次推动 |
| `A` | 自动重复预测、执行和重新规划，直到到达目标或达到次数上限 |
| `R` | 重置环境 |
| `S` | 将当前轨迹保存到 `data/pusht_rhp_episode.npz` |
| `Esc` | 退出程序 |

按下 `P` 后，窗口会显示参考 flow、预测接触点、推动方向、推动距离和最近的接触事件。按下 `E` 才会执行该预测。

## 其他启动方式

使用轻量的几何后端检查 PushT 可视化和执行流程，不加载 RHP 模型。

```bash
python pusht_rhp_visualize.py --backend geometry
```

使用不依赖模型的适配器冒烟后端。

```bash
python pusht_rhp_visualize.py --dry-run
```

同时显示官方 RHP 和几何后端的预测结果。

```bash
python pusht_rhp_visualize.py \
  --backend compare \
  --rhp-root third_party/Receding-Horizon-Pushing
```

## 常用参数

```bash
python pusht_rhp_visualize.py \
  --backend rhp \
  --rhp-root third_party/Receding-Horizon-Pushing \
  --points 64 \
  --flow-step 30 \
  --flow-angle-deg 10 \
  --max-replans 30 \
  --seed 0
```

- `--points` 设置 T 形块边界采样点数量。
- `--flow-step` 限制每次短时 flow 的最大平移像素数。
- `--flow-angle-deg` 限制每次短时 flow 的最大旋转角度。
- `--max-replans` 设置 `A` 键的最大重规划次数。
- `--damping` 设置 PushT 的 Pymunk 空间阻尼。
- `--save` 修改 `S` 键保存的轨迹路径。

## 可选的 BIT* flow planner

默认使用线性短时 flow planner，运行官方 RHP 预测不需要 Open3D 或 C++ 规划器。若需要让 BIT* 规划短时目标，额外安装 Open3D，并编译本地 `object_planner_py`。

```bash
python -m pip install open3d==0.19.0 scikit-build-core nanobind
python -m pip install -e third_party/Receding-Horizon-Pushing/third_part/new_object_planner
```

Linux 还需要 C++17 编译器、CMake 和 Eigen 3.3+。启动命令如下。

```bash
python pusht_rhp_visualize.py \
  --backend rhp \
  --rhp-root third_party/Receding-Horizon-Pushing \
  --flow-planner bitstar
```

## 常见问题

### `ModuleNotFoundError: No module named 'pygame'`

确认已经激活 `.venv-pusht`，然后重新执行依赖安装命令。

```bash
source .venv-pusht/bin/activate
python -m pip install -r requirement_list.txt
```

### `Unable to load the official RHP predictor`

确认 `--rhp-root` 指向包含 `RHP_OCP` 的目录，并确认下面的检查点文件存在。

```text
third_party/Receding-Horizon-Pushing/RHP_OCP/checkpoints/model_100/checkpoint_epoch_149.pth
```

### `pygame.error` 或窗口无法打开

程序需要图形桌面会话。通过 SSH 运行时需要配置 X11 forwarding，或者在本机桌面终端中运行。无窗口环境可以使用 `--help`、`--dry-run` 的导入检查或几何后端冒烟测试，但无法进行交互式可视化。

### RHP 预测可以显示，但推动没有发生

程序会先规划推杆到预测接触点，再检查接触事件。窗口顶部状态栏会显示 `TRANSIT`、`CONTACT`、`PUSH` 和阻塞原因。可以降低 `--flow-step`，或用 `R` 重置环境后重新按 `P` 和 `E`。
