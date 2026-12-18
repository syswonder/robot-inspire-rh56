# robot-inspire-rh56

*[English](./README.md)*

因时机器人（Inspire Robots）RH56DFX-2R 五指灵巧手（右手，6 轴，USB 串口
Modbus RTU）的 Robonix 部署仓库——独立灵巧手，无机械臂、无移动底盘、无相机。
通过 pilot 接收语音或文本指令完成手指“跳舞”。

参照 `robot-linkerbot-linker_hand_o6` 的做法，本仓库是部署**装配仓库**：
`robonix_manifest.yaml` 列出要启动的全部软件包及运行配置，`soma.yaml` + `urdf/`
是 `robonix-soma` 提供、pilot 使用的本体描述，`.env.example` 是 LLM 凭据模板。
与 O6 一样，手部 primitive 和 skill 通过 `url:` 从各自软件包仓库拉取并构建到
`rbnx-boot/cache/`。仓库内旧的 `primitives/`、`skills/` 副本仅为回退保留，
manifest 不再引用。

## 演示

[![Inspire RH56DFX-2R 灵巧手](./assets/robot.jpg)](./assets/demo.mp4)

因时 RH56DFX-2R 灵巧手产品图（因时机器人官方 RH56DFX 系列图，见
[assets/README.md](./assets/README.md)）。实机 RH56DFX-2R 灵巧手手指舞短视频：
[assets/demo.mp4](./assets/demo.mp4)（3.3 秒，H.264，无音轨）。

---

## 1. 能做什么

| 能力 | 工具 | 示例指令 |
|---|---|---|
| 手指舞 | `gesture_dance` | “跳个舞” / “wiggle your fingers for 5 seconds” |
| 静态手势 | `show_gesture` | “比个耶” / “握拳” / “指一下” / “张开手” |
| 单轴位置 / 速度 / 力矩 | 手部 primitive 契约 | （编程调用） |
| 读取轴状态 | `state_joint` / `state_finger` 流 | （编程调用） |

它不能到达、抓取、移动或看见任何东西：本部署没有机械臂也没有相机。
`soma.yaml` 的 `cannot_do` 已明确写出这一点，避免 pilot 尝试物体操作。

---

## 2. 软件包清单

清单顺序即启动顺序。下表中的名称与 `robonix_manifest.yaml` 的 `- name:` 一致，
也是 `rbnx caps` 显示的名称。

| Section | 名称 | 来源 |
|---|---|---|
| `primitive` | `inspire_hand` | [primitive-inspire-rh56-hand-rbnx](https://github.com/syswonder/primitive-inspire-rh56-hand-rbnx) |
| `skill` | `hand_gesture` | [skill-hand-gesture-rbnx](https://github.com/syswonder/skill-hand-gesture-rbnx) |
| `skill` | `hand_pose` | [skill-hand-pose-rbnx](https://github.com/syswonder/skill-hand-pose-rbnx) |

primitive 拥有 USB 串口，提供全部 9 条 `robonix/primitive/hand/*` 契约（info、
move_finger、move_joint、单轴/单指速度与力矩限位、状态流）。RH56 的 Modbus RTU
后端已 vendor 在包内，构建无需下载厂商 SDK。

skill 是**独立通用包**，复用自 `syswonder/skill-hand-gesture-rbnx`（已按当前
包规范适配：`transport: mcp`、自包含 uv 构建）。它不绑定任何特定机器人：作为
纯消费者通过 atlas 发现 primitive，在激活时从 `hand/info` 读取轴顺序，驱动
6 轴舞蹈向量。它暴露一个 MCP 工具
`robonix/skill/hand_gesture/gesture_dance`（`duration_s`，默认 3 s，上限 30 s），
boot 后保持 `INACTIVE`，首次 MCP 调用时才即时激活。

`hand_pose` 是第二个独立通用包，来自 `syswonder/skill-hand-pose-rbnx`。它暴露
一个 MCP 工具 `robonix/skill/hand_pose/show_gesture`，支持九个保守静态姿势
（`open`、`fist`、`point`、`peace`、`three`、`thumbs_up`、`six`、`claw`、
`relaxed`），每个姿势保持 `hold_s` 秒（默认 2 s，上限 10 s）后手回到张开。

---

## 3. 部署事实

| 项目 | 内容 |
|---|---|
| 计算平台 | Linux `x86_64`，原生运行（无需 Docker/ROS 2）；已验证：`rbnx 1.1.0`（71b85571）+ 本地 `robonix` 源码树 |
| 硬件 | 因时机器人 RH56DFX-2R（右手、无腕、非触觉）五指灵巧手（6 轴）；CH340 USB 串口 `/dev/ttyUSB0`，Modbus RTU 115200 8N1，从站 1。无机械臂、底盘、相机、雷达、IMU |
| 坐标系 | 根 `hand_base_link`（`urdf/inspire_rh56_right.urdf`）；链 `thumb_base_link→thumb_link→thumb_3→thumb_4`、`{index,middle,ring,pinky}_link→*_2`，以及 `palm_link` 与固定指腹/指尖 links。无 `base_link`/`odom`（台式固定安装的手）。唯一坐标系来源：Soma `get_urdf` → client Vitals（无 ROS 2 TF） |
| 安全边界 | 串口需 `dialout`/ACL 权限；六轴契约归一化 `[0,1]` 严格校验（不做 clamp），原始行程通过 `axis_angle_ranges` 标定；力上限 `init_force_g=200` g、`max_force_g=1000` g、`max_speed_raw=1000`；`on_init`/`on_shutdown` 不写 `ANGLE_SET`；无自主运动/看门狗指令（无新指令时手保持上次指令姿态）；手本体无硬件急停输入——需断电/拔线停止；首次真机运动测试需操作者确认 |

---

## 4. 前置条件

- **硬件**：因时 RH56 灵巧手经 CH340 USB 串口接入为 `/dev/ttyUSB0`，且当前用户
  可读写（`dialout` 组或 ACL）：`ls -l /dev/ttyUSB0`。否则把用户加入 `dialout` 或
  执行 `sudo setfacl -m u:$USER:rw /dev/ttyUSB0`。
- **`robonix-cli`**（`rbnx`，在 1.1.0 上验证）在 `PATH` 中，且已 `rbnx setup`
  注册 robonix 源码树。
- **`uv`** 在 `PATH` 中（包 venv 依赖默认走清华 TUNA 镜像，可用 `UV_INDEX_URL`
  覆盖）。
- **LLM 端点**（供 pilot）。复制 `.env.example` → `.env` 并填写 `VLM_BASE_URL` /
  `VLM_API_KEY` / `VLM_MODEL`。无需图像输入——本部署无相机，模型只做文本规划。

---

## 5. 配置——运行前要检查的内容

### 5.1 串口设备与权限

RH56 在 CH340 设备上固定 **115200 8N1、Modbus RTU、从站地址 1**。先关掉串口上的
其它控制程序——厂商 GUI 或其它驱动占用 `/dev/ttyUSB0` 会导致 init 失败。
primitive 自身不提权。

### 5.2 清单参数

可调项都在 `robonix_manifest.yaml` 的 `inspire_hand` `config:` 块中（详见
`primitive-inspire-rh56-hand-rbnx` 的 `config.spec`）：

- `port` — 串口设备，默认 `/dev/ttyUSB0`。
- `baudrate` / `slave_id` — 默认 `115200` / `1`（RH56 固定）。
- `publish_rate_hz` — 状态流轮询频率，默认 `10.0`。
- `init_force_g` — init 时写入的保守 `FORCE_SET` 上限（g），用于防碰撞，默认
  `200`（`null` 表示不改动手的当前值）。
- `max_force_g` / `max_speed_raw` — 归一化力矩/速度限位 `1.0` 对应的原始寄存器
  上限。
- `read_timeout_s` — 串口读窗口，默认 `0.5`。
- `axis_angle_ranges` — 每轴原始行程端点，默认弯曲轴 `[1000, 0]`、
  `thumb_rotate` `[0, 1000]`。

skill 无配置项（`config: {}`）——舞蹈时长是每次调用的参数。

### 5.3 不同本体的限位

每个物理本体（左手/右手、不同 RH56 变体、拇指旋转方向或行程不同的单体）都通过
primitive 配置标定，而不是改代码：

- `axis_angle_ranges`：每个轴的原始 `ANGLE_SET` 端点 `[raw_at_0, raw_at_1]`
  （0..1000）——缩小行程以设置软件机械限位、翻转极性、或匹配单体标定。
  `thumb_rotate` 方向需在实机上确认。
- `max_force_g` / `max_speed_raw`：归一化力矩/速度限位对应的原始寄存器上限。
- `init_force_g`：init 时写入的保守 `FORCE_SET` 上限。

每个本体需保持 `urdf/inspire_rh56_right.urdf` 的关节限位、`soma.yaml` 的组件
与 primitive 的 `axis_angle_ranges` 一致。

---

## 6. 构建与运行

### 6.1 每次会话启动

```bash
rbnx build -f robonix_manifest.yaml     # 拉取并构建 primitive + skill（venv、依赖、codegen）
rbnx boot  -f robonix_manifest.yaml     # 启动整套栈，直到 Ctrl-C
```

然后在另一个 shell：

```bash
rbnx caps -v                # 查看所有能力及其 provider 状态
# 软件包仓库各自在根目录运行 `rbnx validate .`：
# primitive-inspire-rh56-hand-rbnx / skill-hand-gesture-rbnx
rbnx inspect
rbnx logs -t inspire_hand
rbnx shutdown -f robonix_manifest.yaml
```

`rbnx build` 摘要必须为 `Failed: 0`、`Skipped: 0`、`Built == Total`。

### 6.2 无动作验收

`robonix_manifest.no-motion.yaml` 是去掉 `inspire_hand` primitive 的同一系统——
启动时不打开串口、不接触手：

```bash
rbnx boot -v -f robonix_manifest.no-motion.yaml
rbnx caps -v
rbnx inspect
rbnx shutdown -f robonix_manifest.no-motion.yaml
```

### 6.3 完整部署

`rbnx boot -v -f robonix_manifest.yaml` 会访问串口：init 读取寄存器并写入
200 g `FORCE_SET` 上限，但**不写** `ANGLE_SET`，不会让手运动。

未经操作者确认，**不要**对真手发送 `move_joint` / `move_finger` /
`set_*_limits`，也不要调用通用手势技能。

### 6.4 修改软件包后

`url:` 软件包会克隆到 `rbnx-boot/cache/<仓库名>/`。修改 `branch:`/tag 或包内容
后，强制重新拉取并清理重建（先停栈——`rbnx clean -f` 会同时清运行状态）：

```bash
rbnx clean -f robonix_manifest.yaml --cache
rbnx build -f robonix_manifest.yaml
```

---

## 7. 本体模型

`soma.yaml` 描述单个部件——手，根为 `hand_base_link`，包含六个主动轴及
`inspire_hand` primitive 实例导出的 9 条契约。该文件原样提供给 pilot 作为本体
上下文。

`urdf/inspire_rh56_right.urdf` 是独立右手网格模型，改编自
[`ookkshirsagar/rh56dfx_description`](https://github.com/ookkshirsagar/rh56dfx_description)
（MIT；网格源自因时官方 CAD）：6 个主动关节 + 机械耦合的 `<mimic>` 远端指节
（共 12 个旋转关节），重命名为 primitive/soma 轴名并移除可选腕部。35 links、
34 joints、70 个 STL 网格引用（约 25 MB）。关节树、范围与来源见
[urdf/README.md](./urdf/README.md)。

`soma.yaml` 未声明 footprint：这不是移动本体，没有可驱动底盘。独立
`hand_base_link` 是坐标树唯一根。

---

## 8. 仓库布局

```
robot-inspire-rh56/
├── robonix_manifest.yaml            # 启动什么，用什么配置
├── robonix_manifest.no-motion.yaml  # 同一系统，不含手部 primitive
├── soma.yaml                        # 提供给 pilot 的本体模型
├── LICENSE                          # MulanPSL-2.0
├── .env.example                     # LLM 端点凭据模板
├── README.md / README_CN.md         # 英文 / 中文说明
├── urdf/
│   ├── inspire_rh56_right.urdf      # 独立右手模型，根 hand_base_link
│   ├── meshes/right/                # 视觉/碰撞 STL 网格
│   ├── LICENSE.rh56dfx_description  # 上游 MIT 许可证（CAD/网格来源）
│   └── README.md                    # URDF 来源、关节树、范围
├── primitives/                      # 旧的仓库内副本（仅回退用，manifest 不再引用）
├── skills/                          # 旧的仓库内副本（仅回退用，manifest 不再引用）
├── services/                        # 空（.gitkeep）
├── config/                          # 空（.gitkeep）
└── assets/                          # robot.jpg（目录预览图）+ demo.mp4（演示视频）
```

`rbnx-boot/`、`rbnx-build/`、`logs/`、`processes.json` 已 git 忽略。
`primitives/`、`skills/` 暂时保留，便于回退到旧的 `path:` 布局；独立仓库发布验证
后再用单独提交删除。

---

## 9. 单位

所有手部数值按轴归一化到 **[0, 1]**：位置 `0` = 张开/伸展，`1` = 弯曲/收拢
（`thumb_rotate`：`0` = 中立，`1` = 完全对掌）；速度/力矩限位 `0` = 最小，
`1` = 最大。RH56 固件的原始 `ANGLE_SET`（`0` = 弯曲，`1000` = 张开）及逐本体
`axis_angle_ranges` 转换都在 primitive 包内完成。配置中的力值（`init_force_g`、
`max_force_g`）单位为克，原始 `FORCE_SET` 寄存器同单位。

---

## 10. 安全说明

- `on_init` 不写 `ANGLE_SET`，启动不会改变手部姿态。
- `on_shutdown` 只停止轮询并关闭串口，不下发任何运动指令。
- `init_force_g=200` 会把六轴 `FORCE_SET` 限到 200 g（原值 500 g，拇指旋转
  259 g），用于防碰撞。实测 100 g 时小指从完全张开做大角度弯曲会卡住不动；
  200 g 下六轴全行程稳定（含完整 0..1 手指舞实测）。
- 契约非法请求一律拒绝（`ok=false` + 原因），不做 clamp。
- 手本体无硬件急停输入：需断电/拔线停止。首次运行前固定好手；手指舞会同时
  驱动五指。
- 运行期间保持手指周围无人和杂物。
- 复用技能或在真机上做运动测试前必须经过操作者确认。

---

## 11. 故障排查

| 现象 | 可能原因 | 处理 |
|---|---|---|
| `/dev/ttyUSB0` 不存在或权限不足 | 手未插好、设备名不对、用户不在 dialout/无 ACL | 检查 `ls -l /dev/ttyUSB0`；加入 `dialout` 或 `sudo setfacl -m u:$USER:rw /dev/ttyUSB0` |
| primitive init 失败 / 无寄存器响应 | 其它程序（厂商 GUI、旧栈、其它驱动）占着串口 | 停掉其它控制程序；用 `fuser /dev/ttyUSB0` 确认 |
| 小指从完全张开做大角度弯曲卡住 | `init_force_g` 过低（实测 100 g 会卡） | 保持 `init_force_g: 200`（六轴已验证），或谨慎提高 |
| boot 后 `hand_gesture` 仍是 INACTIVE | 正常——技能首次 MCP 调用时才懒激活 | 经 pilot/client 调用工具即可，无需操作 |
| `unknown contract: robonix/skill/hand_gesture/gesture_dance` | atlas 启动时部署清单未声明该 skill 包 | 保持 `robonix_manifest.yaml` 的 `skill:` 条目并重启栈 |
| client Vitals 里没有手模型 | 部署的 `system.soma.robot_yaml` 未指向本仓库 `soma.yaml` | 将 `system.soma.robot_yaml` 指向 `robot-inspire-rh56/soma.yaml` 并重启 |
| boot 组件数偏少 / 端口冲突 | 旧栈遗留孤儿进程 | `rbnx shutdown -f robonix_manifest.yaml`，用 `ss -ltnp` 查端口后重启 |

---

## 12. 许可与来源

- 部署仓库：**MulanPSL-2.0**（见 [LICENSE](./LICENSE)）。
- 手部 primitive `primitive-inspire-rh56-hand-rbnx`：**MulanPSL-2.0**（见其
  `LICENSE`）。
- 技能 `skill-hand-gesture-rbnx`：**MulanPSL-2.0**，来自
  `syswonder/skill-hand-gesture-rbnx`（见其 `LICENSE`）。
- URDF 与 STL 网格：改编自 `ookkshirsagar/rh56dfx_description`（MIT，见
  `urdf/LICENSE.rh56dfx_description`）；STL 网格仍受因时机器人使用条款约束。
- `assets/robot.jpg`：因时机器人官方 RH56DFX 系列产品图（裁剪自
  [RH56DFXbanner04.jpg](https://inspire-robots.com/tu/lqs/RH56DFX/RH56DFXbanner04.jpg)
  第一张小图）；版权归因时机器人所有，仅作产品预览，不适用 MulanPSL-2.0。
  `assets/demo.mp4` 为本机 RH56DFX-2R 实拍。
