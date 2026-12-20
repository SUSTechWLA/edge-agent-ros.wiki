[[/images/section-systems.png|alt=现场联调]]

# 实车上车指南、分支版本 Tag 治理与多 AI 开发规范

> **Wiki 09**　开放世界委托的实机研究尚未执行。开始前应独立记录变化时间、站点真值与接管条件，核对充电接触、电量和真实操作回执。研究复盘没有控制权限。[配对试验与停机条件](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Field-Study) · [产品接入顺序](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Product)

以下为历史工程指南。当前研究任务尚未完成实车验收，请结合对应版本的现场规程阅读。

[Edge Agent ROS](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home) · [板端操作手册](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/deploy/robot/README.md) · [代码仓工程规范总纲](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/engineering-governance.md)

---

## 一、实车硬件就绪确认与一键上车流程（LingAo 4WD + Jetson Orin NX）

当前 `v1.0.0` 已针对目标实车平台完成全链路对齐与 6 节点 ROS 2 容器闭环预演（[查看预演回执](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/artifacts/verification/sdd069-hardware-autonomy-readiness-20261129/rehearsal-summary.json)）：

- **计算与系统基线**：NVIDIA Jetson Orin NX Super 16GB · Ubuntu 22.04 ARM64 · 原生 **ROS 2 Humble**（`EDGE_ROS_DISTRO=humble`） · `ROS_DOMAIN_ID=61` · `ROS_LOCALHOST_ONLY=1`（防止园区 Wi-Fi 多机 DDS 广播风暴）。
- **传感器与底盘仲裁链**：
  - 双 Livox MID-360（`.210` 前视、` .211` 后视，支持 `PointCloud2` 与 `livox_ros_driver2/CustomMsg` 自动识别实时切片为 360 束 `/scan`，同时兼容底盘 `/obstacle_scan` 透传）；
  - 双 RealSense D435i RGB-D 相机 + 底盘里程计 `/lingao/odom`（`odom -> base_foot`）；
  - **绝不旁路原厂遥控安全链**：`edge_adapter_wheeled` 输出标准 `/cmd_vel` 接入原厂 `vehicle_mode_mux -> vehicle_web_remote (:7070)`，**现场安全员拨动物理遥控手柄或点击 `:7070` 急停可毫秒级无条件夺回底盘控制权**。

### 实车启动四步曲

```sh
# Step 1 · 构建与宿主机 ROS 2 Humble 同构的板端镜像
EDGE_ROS_DISTRO=humble EDGE_ROS_DOMAIN_ID=61 \
  docker compose -f compose.hardware.yaml -f compose/hardware-autonomy.yaml build core

# Step 2 · 确认底盘架空或开阔场安全员持遥控器就位，显式传入 attended_hardware 双重确认启动全栈
EDGE_ROS_DISTRO=humble \
EDGE_ROS_DOMAIN_ID=61 \
EDGE_ROS_LOCALHOST_ONLY=1 \
EDGE_HARDWARE_AUTONOMY_ACK=1 \
EDGE_OLLAMA_URL="http://127.0.0.1:11434" \
  docker compose -f compose.hardware.yaml -f compose/hardware-autonomy.yaml up -d

# Step 3 · 运行 ROS 2 计算图、QoS、Service 与 TF 预检（须返回 "ready": true）
docker compose -f compose.hardware.yaml -f compose/hardware-autonomy.yaml \
  exec edge-adapter-wheeled python3 -B -m ros_adapter.graph_inspector

# Step 4 · 打开 http://<板端IP>:8765/exploration-mission.html（顶栏显示「实车在线」）开始测试！
```

### 一键回退至零运动权限观察模式

```sh
docker compose -f compose.hardware.yaml -f compose/hardware-autonomy.yaml down
sh scripts/robot.sh observe
```

---

## 二、代码仓治理规范（面向全员与多 AI Coding Agent）

完整细则维护于 **[代码仓工程规范总纲](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/engineering-governance.md)**，以下为核心摘要：

### 1. 代码分层与根目录整洁红线
- **根目录严格限制为 9 个受管文件**（3 个 Git/Docker 点文件 + `AGENTS.md` / `CHANGELOG.md` / `CONTRIBUTING.md` / `README.md` + `compose.yaml` / `compose.hardware.yaml`），所有专项 Compose 覆盖层统一放入 [`compose/`](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/compose/README.md)。
- **单向包边界（`tests/test_package_boundaries.py`）**：`edge_contracts/`（仅标准库）← `agent/kernel/` ← 各业务提供者；纯算法模块禁止顶层 `import rclpy`。
- **多 AI 自动接入**：根目录 [`AGENTS.md`](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/AGENTS.md) 与 [`.github/copilot-instructions.md`](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/.github/copilot-instructions.md) 自动约束 Antigravity、Codex、GitHub Copilot、Cursor、Claude Code 等工具遵循先写 SDD、按消费者回归、附实测证据与回退入口的交付标准。

### 2. 双常驻分支 + 短期 PR 分支规范
- **`main`**：唯一研发真源分支，只接受来自 `feat/sdd-NNN-*`、`fix/sdd-NNN-*`、`docs/*` 短期分支且通过 `check_sdd.py` 与契约门禁的 PR。
- **`deploy/robot`**：纯净车端运行分支，**严禁手工直接修改**，仅由 `python3 scripts/release_robot.py <commit>` 从已合入 `main` 的验收提交单向投影生成（含 `ROBOT_SOURCE` 溯源指针）。

### 3. 语义化版本与大/小 Tag 管理规范
- **大版本里程碑 Tag（`v1.0.0`、`v2.0.0`…）**：每次重大能力闭环跨越、跨本体代际升级或公共契约大演进必打大 Tag（当前 `v1.0.0` 标志轮式全栈自主闭环与实车就绪完成）。
- **次版本特性 Tag（`v1.1.0`、`v1.2.0`…）**：向下兼容的新 SDD 特性包、新 SLAM/传感器适配或整轮实车外场调优沉淀。
- **补丁版本 Tag（`v1.0.1`、`v1.0.2`…）**：实车现场 Bug 修复与参数安全微调。
- **配套车端与外场命名空间 Tag**：`robot/v1.0.0`（锚定对应 `deploy/robot` 提交）、`field/<robot-id>/<date>-<slug>`（外场路测留档）。所有正式 `v*.*.*` 附注标签由 `python3 scripts/check_release.py` 强制校验与 `src/**/package.xml` `<version>` 完全一致，并触发 GitHub Actions 自动生成 Draft Release。

## 三、更新 Wiki

论文、首页与独立资源跟随 Wiki 仓库的修订记录。更新旧版工程资料时，请检出最新 Wiki、按页比对变更并检查图片与章节链接。旧版批量发布脚本会覆盖同名页面。

---

[项目首页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)　 · 　[研究论文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[English guide →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Edge-First-Deployment-and-Self-Test-Guide-EN)
