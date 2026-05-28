# DailyReporter Workflow

AI 行业日报自动化工作流，用于采集 RSS/公开来源资讯，筛选 AI 相关内容，生成结构化日报，并写入如流文档与消息通知。

## 最终产出

- 主工作流：`workflows/全流程3.json`
- 来源文件：本地最新全流程导出 `全流程 3.json`
- 修改时间：2026-03-16 16:00:20
- 原始导出 SHA-256：`14dea108b8e1d820d99ee5b9c2ffbe00851ce27964ee935830bb9cd3c1c90073`
- 仓库安全版 SHA-256：`16d7892eb7aed80554d9f8db0010a27483b5ad0d9d12918f3d0125bb5334a38f`

本地 `全流程.json`、`全流程 2.json`、`全流程 3.json` 内容完全一致；仓库中保留命名更清晰的 `workflows/全流程3.json`。仓库版仅移除了硬编码密钥，改为运行时环境变量。

## 目录结构

```text
.
├── .env.example                 # 运行环境变量示例，不包含真实密钥
├── workflows/
│   └── 全流程3.json              # 可直接导入 n8n 的完整工作流
├── docs/
│   ├── 日报工作流使用说明.md      # 配置、上线和排查说明
│   └── 日报机器人提示词.md        # 资讯分类与整理提示词
├── modules/
│   ├── 测试_日报生成模块.json
│   ├── 读取今日新闻数据_节点.json
│   └── 模拟数据_测试节点.json
└── examples/
    └── 日报Markdown格式范例.md
```

## 使用方式

1. 在 n8n 中导入 `workflows/全流程3.json`。
2. 按 `docs/日报工作流使用说明.md` 配置如流文档 API、消息群组、数据表和模型节点。
3. 配置运行环境或 n8n 凭据：
   - `DEEPSEEK_API_KEY`：DeepSeek API Key
   - `BOS_AK` / `BOS_SK`：HTML 看板上传 BOS 所需密钥
4. 检查自定义节点/凭据是否已在目标 n8n 环境中可用：
   - `CUSTOM.infoflowMessage`
   - `CUSTOM.kuDoc`
   - `CUSTOM.searchTable`
   - `CUSTOM.lmChatOfficial`
5. 手动执行一次日报链路，确认读取数据、生成 Markdown、创建文档和消息通知都正常。
6. 确认无误后启用定时触发。

## 安全说明

仓库不提交本地 `.claude` 配置、历史重复导出、缓存、日志和环境变量文件。工作流中的真实 API Token、密钥和私有环境配置应通过 n8n 凭据或运行环境变量配置，不应写入 Git。

`.env.example` 只保留变量名。真实 `DEEPSEEK_API_KEY`、`BOS_AK`、`BOS_SK` 请在 n8n 运行环境或凭据中配置。
