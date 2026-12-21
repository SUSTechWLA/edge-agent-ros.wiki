[[/images/section-runtime.png|alt=模型协作]]

# 本地推理、云端复核与控制权

[工程索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home) · [自主委托实测](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Adaptive-Missions) · [模型使用手册](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/model.md) · [Model Adapter](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/model_provider/README.md) · [SDD-070](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/specs/SDD-070-cloud-frontier-escalation-and-direct-control.md)

> **Wiki 09**　对照实验只允许本地小模型调用模拟站点工具。固定提示和请求上限后，逐步选择原子工具的循环未签收，调用预绑定流程的组签收 12/12 单。模型、工具粒度和任务权限需要一起报告。[原生循环与组件实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA)

## 根据运行环境选择模型

| 入口 | 使用的路由 | 确认方法 |
|---|---|---|
| 常规本地部署 | 默认文本模型为 Qwen3-1.7B。常规 Model Adapter 可通过 Ollama 请求本地模型 | 对照[默认表](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/model_provider/config/routes.json)和实际调用回执 |
| Orin NX 桌面限额仿真 | 单模型配置用 llama.cpp 直连，可显式选择 Ollama | 核查 [llama.cpp 路由](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/model_provider/llamacpp/routes.json)、进程和[同权重对照](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd192-llama.md) |
| SDD-194 独立模拟站点 | 本地、DeepSeek Flash 全云、端侧首答后按冲突复核 | 复核[站点配置](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/research/trek-194/model_provider/llamacpp/mission/routes.json)与[逐单记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/research/trek-194/docs/evidence/sdd194/tasks.csv) |

按完整别名查找配置。相同的 `qwen3:1.7b` 在不同路由表中可指向不同的提供者。直连请求转换为本地 `/v1/chat/completions`。配置列出云模型也需要独立的出站许可、凭据、配额和可用服务。别名由部署者登记，不能仅凭前缀推断服务商或上游版本。

## 一次任务何时需要调用模型

标定、探索和常规导航优先用[确定性技能](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/specs/SDD-074-deterministic-skill-workflows.md)。自主委托实验调用模型分解自由指令和理解检查反馈。在混合模式下，若首次提案遗漏目标、附加了业务或与真实库存冲突，才允许按角色各复核一次。未授权或无法确认时停办。起始断网只用本地。已提交请求若缺回执，须按原调用核实。

云端只应收到已批准的任务片段。外发策略须在任务和角色范围内检查原话、反馈、版本、拟发载荷及授权。密钥放在代码仓外，只读挂载到受信 Adapter。不要将真实现场内容用于本页的合成复测。上游协议和端点见[路由实现](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/model_provider/upstream.py)。

## 控制权与回退

[[/images/wiki-cloud-frontier-safety.png|alt=云端前沿大模型协同与三道不可旁路具身安全边界]]

模型给出建议后，执行方仍需检查工具绑定、任务许可和现场条件。Survey 受阻建议、[Frontier Harness](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/frontier_harness/README.md)和[有界控制](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/ros_adapter/frontier_direct_control.py)各有单独的接入点。开通云服务不授予设备控制权。实际运行前应核对租约、速度和空间限制、遥测新鲜度、物理遥控接管与停稳回执。上图是设计说明，不能替代实机验证。

切换提供者时先停止接单，保留调用记录和实际效果，核清每个未决操作，排空原实例。核对新路由后再启动。需要恢复本地时撤销外发许可，用原路由和本地服务重建。
