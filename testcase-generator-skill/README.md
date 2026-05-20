# 测试用例生成 Skill 模板

这是一个轻量版“根据测试点生成测试用例”的 Skill 模板。

它的核心不是保存所有完整测试用例，而是沉淀可复用的测试设计资产：测试点、场景模式、覆盖策略、规则、风险、缺陷模式、设计指南和少量代表性用例索引。

## 目录结构

```text
testcase-generator-skill/
  SKILL.md
  README.md
  knowledge/
    README.md
    graph-index.yaml
    graph.json
    graphs/
      dashboard.json
      ppm.json
    design-guides/
      dashboard-filter.yaml
    bug-patterns.yaml
    feedback.yaml
    pending-updates/
  examples/
    input.md
    output.md
```

## 如何使用

1. 把整个目录放入你的 Agent 或 Skill 系统中。
2. 根据具体工具的 Skill 格式调整 `SKILL.md`。
3. 把具体功能的测试注意事项补充到 `knowledge/design-guides/`。
4. 如果有可复用历史缺陷模式，补充到 `knowledge/bug-patterns.yaml`。
5. 用 `examples/input.md` 和 `examples/output.md` 做第一次验证。

## 轻量运行链路

```text
测试点输入
-> 解析所属路径
-> 读取 graph-index.yaml 选择对应工具图谱
-> 检索该图谱中的测试设计知识
-> 生成测试用例
-> 覆盖度检查
-> 展示待沉淀知识摘要
-> 用户确认
-> 更新知识图谱
```

## 推荐知识图谱层级

按“领域 -> 产品/工具 -> 模块 -> 功能 -> 测试点”的方式组织知识。

不同工具或产品使用不同图谱文件：

```text
knowledge/graph-index.yaml       # 路由索引
knowledge/graphs/dashboard.json  # 看板图谱
knowledge/graphs/ppm.json        # PPM 图谱
```

`knowledge/graph.json` 只是兼容入口，不再集中保存所有图谱内容。

示例：

```text
工具
-> 看板
   -> 运营看板
      -> 白盒监视
         -> 筛选
            -> 提交人筛选
            -> 语言筛选
            -> 代码数量筛选
-> PPM
   -> 后续 PPM 相关模块
```

## 图谱应该保存什么

保存：

- `TestPoint`：测试点，例如代码数量筛选。
- `ScenarioPattern`：场景模式，例如组合筛选、重置、取消、条件残留回归。
- `CoverageStrategy`：覆盖策略，例如筛选类功能必须覆盖正常、异常、空值、边界、回归。
- `Rule`：规则，例如筛选结果必须与筛选条件一致。
- `Risk`：风险，例如筛选条件残留。
- `BugPattern`：缺陷模式，例如重置后接口仍携带旧参数。
- `TestCaseRef`：少量代表性用例索引。
- `DesignGuide`：具体功能或测试点的注意事项，用 YAML 保存。

不建议保存：

- 所有完整测试用例正文。
- 大段需求文档。
- 大量临时生成过程数据。

完整测试用例可以单独保存为 Markdown、Excel 或进入测试管理平台。

## 为什么这样设计

只存测试点会太薄，后续生成不知道“应该怎么测”。

存所有完整用例又会太重，图谱会膨胀，维护困难。

这个模板采用折中方案：

```text
图谱存测试设计经验
完整用例存在外部文件
生成时复用测试设计经验
```

例如已经沉淀过“筛选”功能的经验后，再输入：

```text
运营看板 -> 筛选 -> 代码数量
```

Skill 会复用已有的筛选类场景模式：

- 正常筛选
- 组合筛选
- 重置
- 取消
- 空值或无结果
- 边界值
- 条件残留回归

然后生成更完整的代码数量筛选用例。

同时会读取：

```text
knowledge/design-guides/dashboard-filter.yaml
```

这类 YAML 文件保存“筛选这个功能具体应该注意什么”，例如是否关注重置残留、组合筛选、代码数量边界值等。

## 图谱路由示例

输入：

```text
运营看板 -> 筛选 -> 代码数量
```

路由过程：

```text
命中 graph-index.yaml 中的关键词：运营看板、筛选
选择图谱：knowledge/graphs/dashboard.json
复用路径：工具 -> 看板 -> 运营看板 -> 白盒监视 -> 筛选
```

输入：

```text
PPM -> 项目列表 -> 搜索
```

路由过程：

```text
命中 graph-index.yaml 中的关键词：PPM
选择图谱：knowledge/graphs/ppm.json
如果 PPM 图谱中还没有项目列表模块，则生成待确认草案
```

## 新增工具流程

如果用户输入的测试点不属于任何已有图谱，Skill 不应该要求用户手工创建文件，而是应该生成新工具图谱草案。

示例输入：

```text
质量平台 -> 规则配置 -> 新增规则
```

如果 `graph-index.yaml` 中没有匹配图谱，Skill 应展示：

```text
未找到匹配图谱。

准备创建新图谱：
- 图谱名称：质量平台知识图谱
- 图谱文件：knowledge/graphs/quality-platform.json
- 所属领域：工具
- 产品/工具：质量平台
- 初始路径：工具 -> 质量平台 -> 规则配置
- 路由关键词：质量平台、规则配置、新增规则

是否创建？
1. 同意，创建新图谱并继续生成用例
2. 修改图谱名称或路径
3. 不创建，只生成用例
```

用户同意后，Skill 自动：

- 创建 `knowledge/graphs/quality-platform.json`
- 更新 `knowledge/graph-index.yaml`
- 必要时更新 `knowledge/graph.json` 兼容入口
- 将本次测试点的测试设计资产写入新图谱草案或正式图谱

## 批量输入建议

如果一次性输入大量测试点，不要直接写入正式知识图谱。

建议先生成 `knowledge/pending-updates/` 草案，并展示审核摘要：

```text
准备新增 TestPoint：N 个
准备新增 ScenarioPattern：N 个
准备新增 Rule：N 条
准备新增 Risk：N 个
低置信度路径：N 个
重复候选：N 个
冲突候选：N 个
```

用户确认后再分批合并。
