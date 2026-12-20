# 数据、运行和独立复核

[中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [English](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [英文 PDF，18 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [下载公开复核包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [版本与校验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

## 如何核对一条结论

[公开研究版本 b00a24e](https://github.com/SUSTechWLA/edge-agent-ros/tree/b00a24ede2a202b078b783ba79d62c3e5eb35b21)与公开 main 的运行入口分开。先下载[公开复核包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip)，对照[校验值](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)，完整解压。也可在代码仓检出该提交。下面的命令从解压根目录运行，使用项目验证过的 Python 入口，不调用模型或实机。

~~~powershell
./scripts/project-python.ps1 -B tests/test_trek_offline.py -v
Push-Location research/trek-09
try {
    ../../scripts/project-python.ps1 -B -m tests.system.tro_live.demo
} finally {
    Pop-Location
}
~~~

在 Linux 上，从解压目录进入 research/trek-09，然后运行下列命令。

~~~sh
python3 -B -m unittest discover -s tests -p 'test_tro_*.py' -q
python3 -B -m tests.system.tro_live.demo
~~~

在公开版本的干净检出和公开 ZIP 的解压目录中分别复核了 118 项专项测试。解压后运行演示，站点确认 258 次动作、5 次充电、20 次异常复核和 58 项最终义务。重跑会产生新的操作标识。对照[站点报告](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/data/live/demo/report.json)核对数量、修订与效果，不要求不同运行的操作号逐字相等。

## 逐项回查

| 入口 | 提供的记录 |
|---|---|
| [阅读演示](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Replay-Guide) · [产品方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Product) | 在解压后的 docs/thesis/trek-09/product 目录打开 index.html 复盘 520 条事件，打开 views.html 比较 64 组图像布置。 |
| [研究实现](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/research/trek-09/README.md) · [证据目录](https://github.com/SUSTechWLA/edge-agent-ros/tree/b00a24ede2a202b078b783ba79d62c3e5eb35b21/research/trek-09/docs/evidence) | 程序、模拟站点、验收逻辑、逐单摘要与部分轨迹。 |
| [各项实验协议](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/testing/tro-overview.md) · [计分判据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) | 开发集、生成图、外部布局、真人语料和组件对照分别核验。 |
| [人工语料路径](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/data/unseen/README.md) · [事后弃答分析](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/data/unseen/abstention-report.md) | 原始语料的取得方法、来源、摘要和派生结果。复算时把目录变量设为 docs/thesis/trek-09/data/unseen。 |
| [OpenCode 原生回路](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/data/opencode/Report.md) | 2 个探针和 12 单矩阵。保留模型响应、工具记录、负测试和复核脚本。 |
| [分阶段系统记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/research/regression/README.md) · [本版试验边界](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion) | 原系统候选 6d9cfa9 在干净工作树分组跑过 21 个阶段。首次失败和复测分列。公开研究副本另测 repository 阶段和专项测试。 |

原系统候选与研究冻结版本按各自记录追溯。公开包未包含内部 Git 历史、原始标注员数据、现场传感器数据、外部模型和第三方运行环境。历史报告中的路径、部署依赖和下载要求以相应版本为准。公开包支持上面的测试与演示，未覆盖全部场景从零重跑。

[实机方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Field-Study) · [待验证项](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)
