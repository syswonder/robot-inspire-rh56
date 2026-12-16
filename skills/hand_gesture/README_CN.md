# skills/hand_gesture — 通用六轴灵巧手"手指舞"技能（复用）

本目录是从官方仓库 [`syswonder/skill-hand-gesture-rbnx`](https://github.com/syswonder/skill-hand-gesture-rbnx)
（MulanPSL-2.0）**行为保持地复用**过来的通用六轴手部技能，按当前 Robonix
包规范做了最小适配：

- `package_manifest.yaml` 显式声明 `transport: mcp`；
- 移除了旧版命名空间私有 `driver.v1.toml`，生命周期 Driver 由框架自动提供
  （`robonix/lifecycle/driver`，从 manifest 省略）；
- `scripts/build.sh` / `scripts/start.sh` 改为自带 uv venv + `rbnx codegen --mcp`，
  不再依赖特定机器的 conda 环境；
- 原生 gRPC 通道在 `on_deactivate` / `on_shutdown` 关闭，`on_shutdown` 返回 `Ok()`；
- 文档改为通用六轴手说明（本部署消费方为 `inspire_hand`、因时 RH56）。

跳舞动作本身（起始位姿、摆幅 0.1、步长 0.1 s、范围 `_LO/_HI`、结束张开）
与上游完全一致。

## 能力

| 能力约定 | 传输 | 作用 |
|---|---|---|
| `robonix/skill/hand_gesture/gesture_dance` | MCP | 跳舞 `duration_s` 秒（默认 3，上限 30），结束后手张开 |

完整调用语义见 [`CAPABILITY.md`](./CAPABILITY.md)。

## 运行时依赖

技能是纯消费者，`on_activate` 经 atlas 发现并连接手部 primitive，全程 gRPC：

| 原语 | 用到的契约 |
|---|---|
| `inspire_hand`（`robonix/primitive/hand`） | `hand/info`、`hand/move_joint` |

原语未上线时 `on_activate` 返回 `Deferred` 等待重试。轴顺序在激活时从
`hand/info` 读取（thumb_bend, thumb_rotate, index, middle, ring, pinky）。

## 配置

无。manifest 中传 `config: {}`。

## 构建与启动

```bash
cd skills/hand_gesture
bash scripts/build.sh
rbnx validate .
```

`rbnx boot` 后技能停在 `INACTIVE`，首次 MCP 调用（经 executor/pilot）触发
`CMD_ACTIVATE`——这是预期状态。

## 安全

- 所有归一化目标最终由 `inspire_hand` primitive 按本体限位解释；本部署设置
  `init_force_g=200`（200 g 力度上限；实测 100 g 时小指大角度弯曲会卡住），
  意外指间接触会被力限保护。
- 跳舞为空载手势，开始前确认手周围无桌面/线缆/机械臂干涉。
- 结束或中途出错都会把手命令到张开位；`on_deactivate` 同样张开。
- 复用/真机执行前须经操作者确认（见仓库根 README）。

## 目录

```
package_manifest.yaml   config.spec   CAPABILITY.md   README.md   README_CN.md   LICENSE
scripts/{build.sh, start.sh}
capabilities/{gesture_dance.v1.toml, lib/hand_gesture/srv/GestureDance.srv}
hand_gesture_skill/{__init__.py, main.py, primitive_clients.py}
```

## License

MulanPSL-2.0（保留上游许可证，见 `LICENSE`）。
