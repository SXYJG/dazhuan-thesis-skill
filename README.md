# 大专毕业论文工作流 · Graduation Project Agent

专为大专院校毕业论文设计的 Agent Skill，作者已实测可用。它以已完成或正在整理的毕设及学校要求为输入，辅助整理证据、定纲、撰写和审阅论文，不生成或代做毕设本体。它从学校要求、项目源码和已有成果出发，逐阶段整理能够核对的证据，再据此规划、写作和审阅论文或作品说明。没有证据的结果保留为待核实，不把计划、推断或参考范文当成项目事实。

## 五个阶段

1. 资料理解与缺口确认
2. 整理支撑材料、图表与真实文献
3. 制定证据绑定的大纲与写作任务
4. 分节写作、生成 Word 并复核版式
5. 全文终审、修订和复核

Python 负责提取、索引和规则校验；Agent 负责阅读原件、理解要求和判断证据。每次只运行指定阶段，不自动推进。程序通过不等同于论文通过学校审核。

## 下载与使用

先下载并解压 [完整 Skill 压缩包](graduation-project-agent.zip)。压缩包内包含 `SKILL.md`、使用协议、五阶段源码和测试。请把解压后的目录命名为 `graduation-project-agent`。

### 从第一阶段开始

先阅读 压缩包内的 `SKILL.md` 和 `references/stage1.md`。在 IDE 里打开**外层工作区**，而不是只打开 Skill 目录。把学校要求和已有毕设放进单独的「学生资料」文件夹；Skill 和运行产物与它并列：

```text
外层工作区/
├── graduation-project-agent/   # Skill 源码
├── 学生资料/                    # 学校要求、已有毕设与真实证据
└── 运行产物/                    # 工作流输出
```

安装与材料格式对应的 Python 依赖（见 `requirements.txt`）。如果终端当前位于 Skill 的仓库根目录，运行：

```bash
python -B -m workflow_v2.stage1 prepare --project-root "../学生资料" --output-root "../运行产物" --run-id "demo-001"
```

阅读原始资料，按协议填写生成目录中的 `agent_analysis.json`，再使用相同参数运行 `finalize`。后续入口见 SKILL.md。Word 输出要做实际渲染与逐页复核；没有复核，不视为排版验收完成。

仓库保留部分旧工作流代码用于历史参考；当前入口是 `workflow_v2.stage1` 至 `workflow_v2.stage5`，不要使用旧入口贯通写作。
