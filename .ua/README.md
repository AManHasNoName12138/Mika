# Mika 中文知识图谱

[源码导览](STUDY_GUIDE.md) · [查看预览](preview.png) · [分析报告](analysis-report.json) · [校验结果](validation-report.json)

本图谱覆盖 Mika **0.1.73**，基于 [`study-notes` 合并提交 `085ea2f7`](https://github.com/AManHasNoName12138/Mika/commit/085ea2f7d036bb6d91949d15e01db9d27bbe0f05) 生成。该提交已合入 [上游 `main` 的 `35e2c485`](https://github.com/wangzan101/Mika/commit/35e2c485a9fa56d48c6aa841818905e9aa8857c1)。

**5,857 个文件、35,774 个节点、101,080 条关系、10 个架构层、15 步中文导览**。

首次阅读可以从[一条消息如何变成任务](STUDY_GUIDE.md)开始。想找某项功能的实现时，在查看器中搜索 `DeskToolExecutor`、`TaskRun` 或 `AgentLoop`，沿导入、调用和测试关系查看关联文件。

## 交互查看

在已安装 Understand Anything 的环境中，从仓库根目录运行 `/understand-dashboard`。也可在仓库根目录使用 Node.js 22 或更高版本启动固定版本的独立查看器。

```bash
npx --yes https://github.com/Egonex-AI/Understand-Anything/releases/download/v2.9.8/understand-anything-viewer.tgz "$PWD"
```

在本机浏览器中打开启动日志给出的完整地址，保留 `?token=...` 参数。图谱较大，GitHub 的文件预览可能无法直接显示完整 JSON。

<details>
<summary>从固定版本的工具源码启动查看器</summary>

需要 Node.js 22 或更高版本及 pnpm 10 或更高版本。以下命令从 Mika 仓库根目录开始，在同级目录准备工具。

```bash
MIKA_REPO="$PWD"
cd ..
git clone https://github.com/Egonex-AI/Understand-Anything.git understand-anything
cd understand-anything
git checkout a6ea4024767df85ce4f99140d4f12ecfc5a81eb6
cd understand-anything-plugin
pnpm install --frozen-lockfile
pnpm --filter @understand-anything/core build
cd packages/dashboard
GRAPH_DIR="$MIKA_REPO" pnpm exec vite --host 127.0.0.1
```

</details>

## 数据与校验

| 文件 | 内容 |
| --- | --- |
| [knowledge-graph.json](knowledge-graph.json) | 节点、关系、架构层及导览 |
| [STUDY_GUIDE.md](STUDY_GUIDE.md) | 可在 GitHub 阅读的流程图、源码链接与验证场景 |
| [analysis-report.json](analysis-report.json) | 生成过程、解析范围、批次记录与已知限制 |
| [validation-report.json](validation-report.json) | 文件覆盖、节点与边类型、源码行号、内部导入及指纹核对结果 |
| [graph-review.json](graph-review.json) | 技能内置检查结果和无连接节点清单 |
| [viewer-check.json](viewer-check.json) | Chromium 加载图谱和中文导览的检查结果 |
| [preview.png](preview.png) | 当前图谱的查看器截图 |
| [fingerprints.json](fingerprints.json) | 下一次增量分析使用的文件指纹 |
| [intermediate/scan-result.json](intermediate/scan-result.json) | 文件清单及内部导入映射 |
| [meta.json](meta.json) | 被分析的源码提交和时间 |
| [config.json](config.json) | 中文输出偏好，关闭自动更新 |
| [.understandignore](.understandignore) | 排除的二进制类型和生成目录 |

[旧版入门指南](https://github.com/AManHasNoName12138/Mika/blob/9d1b9c899649abe28cd24b3ba357186cdce5a474/docs/UA_ONBOARDING.md) 对应上次分析的源码布局。0.1.73 的目录、任务入口与配套程序请参考本次[源码导览](STUDY_GUIDE.md)。

## 覆盖范围

采用 [Understand Anything 的 understand 技能](https://github.com/Egonex-AI/Understand-Anything/blob/a6ea4024767df85ce4f99140d4f12ecfc5a81eb6/understand-anything-plugin/skills/understand/SKILL.md)，版本 `2.9.8`，工具提交 `a6ea4024767df85ce4f99140d4f12ecfc5a81eb6`。本次全量扫描保留了测试、配置、文档和资源，按工具默认规则及仓库忽略规则排除二进制资源、生成目录等内容。

- 扫描范围内的 5,857 个文件均有文件节点和内容指纹。6,242 条内部导入关系已与扫描清单逐条核对。
- 内置结构提取器对 1,626 个文件没有返回符号结构，主要是 XML、HTML 和文本。它们仍可按文件浏览。图谱另用 Kotlin 2.1.20 的语法树核对声明和行号。
- 类与函数经过筛选。`calls` 包含静态候选，运行时回调、重载和动态分发需结合实现核实。`tested_by` 表示测试关联，无法据此计算覆盖率。
- 223 个节点缺少可验证的关系，仍可按文件名和架构层查找。具体清单见[内置检查结果](graph-review.json)。

## 更新

在仓库根目录运行 `python3 .ua/validate.py` 可复核图谱、扫描清单与当前源码。重新分析时使用 `/understand --language zh`，需要全量重建时加 `--full`。更新后请一并核对学习路线、预览和报告。

`meta.json` 的 `gitCommitHash` 指向被分析的源码提交。后续仅提交图谱产物的提交不会改变这个基准。
