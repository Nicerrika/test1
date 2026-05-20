# Knowledge 目录说明

这个目录保存测试设计知识，不保存完整测试用例正文。

## 必需文件

- `graph-index.yaml`：根据用户输入路由到具体工具/产品图谱。
- `graphs/*.json`：每个工具/产品自己的知识图谱。
- `design-guides/*.yaml`：具体功能或测试点的测试设计注意事项。

## 建议保留文件

- `pending-updates/`：待用户确认的知识更新草案。

## 可选文件

- `bug-patterns.yaml`：有可复用历史缺陷模式时再填充。
- `feedback.yaml`：需要长期记录用户反馈时再填充。
- `graph.json`：兼容入口文件，不存正式图谱内容。

## 设计原则

- 新工具/产品创建独立图谱文件，例如 `graphs/dashboard.json`。
- 功能或测试点的详细注意事项放到 `design-guides/*.yaml`。
- 不把所有知识塞进一个大 `graph.json`。
- 不把所有完整测试用例写入图谱。
- 用户确认后才把待更新草案合并进正式图谱。
