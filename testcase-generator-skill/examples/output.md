# 示例输出

## 测试用例

| 用例ID | 模块 | 测试点 | 场景 | 前置条件 | 操作步骤 | 测试数据 | 预期结果 | 优先级 | 用例类型 | 关联规则 | 关联风险 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LOGIN-ERROR-001 | 登录 | 登录失败时需要展示错误提示 | 已注册账号输入错误密码 | 登录页可访问，账号已存在 | 1. 输入已注册账号。2. 输入错误密码。3. 点击登录。 | account=existing_user, password=wrong_password | 登录失败。用户停留在登录页。系统展示统一错误提示，不暴露账号是否存在。 | P1 | 异常 | rule_login_generic_error_message | risk_login_account_enumeration |
| LOGIN-ERROR-002 | 登录 | 登录失败时需要展示错误提示 | 不存在账号输入任意密码 | 登录页可访问 | 1. 输入不存在账号。2. 输入任意密码。3. 点击登录。 | account=not_existing_user, password=any_valid_format_password | 登录失败。用户停留在登录页。错误提示与“账号存在但密码错误”场景保持一致。 | P1 | 异常 | rule_login_generic_error_message | risk_login_account_enumeration |
| LOGIN-ERROR-003 | 登录 | 登录失败时需要展示错误提示 | 账号为空 | 登录页可访问 | 1. 账号输入框留空。2. 输入密码。3. 点击登录。 | account=空, password=valid_format_password | 登录失败。展示账号必填校验提示。如果前端要求拦截，则不发起登录请求。 | P1 | 空值 | rule_expected_result_must_be_verifiable | risk_login_account_enumeration |
| LOGIN-ERROR-004 | 登录 | 登录失败时需要展示错误提示 | 密码为空 | 登录页可访问 | 1. 输入账号。2. 密码输入框留空。3. 点击登录。 | account=existing_user, password=空 | 登录失败。展示密码必填校验提示。如果前端要求拦截，则不发起登录请求。 | P1 | 空值 | rule_expected_result_must_be_verifiable | risk_login_account_enumeration |

## 覆盖度检查

已覆盖：

- 异常流程
- 空值或缺失数据
- 账号枚举安全风险
- 登录错误提示不一致的回归风险

由于输入信息不足，暂未覆盖：

- 连续失败后的账号锁定
- 连续失败后的验证码
- 多因素认证失败

## 知识更新摘要

- 建议先确认是否满意，再更新知识图谱。
- 若用户同意，可将测试点挂到对应领域分支下，例如 `账号 -> 用户中心 -> 登录 -> 登录表单`。
- 新增“登录失败错误提示”测试点节点。
- 新增“密码错误”“账号不存在”“账号为空”“密码为空”场景节点。
- 将生成用例关联到 `rule_login_generic_error_message`。
- 将生成用例关联到 `risk_login_account_enumeration`。

## 轻量图谱沉淀建议

不要把所有完整测试用例写入图谱。建议只沉淀：

- 测试点：登录失败错误提示
- 场景模式：无效凭证、空账号、空密码
- 规则：登录失败应使用统一错误提示
- 风险：账号枚举风险
- 代表用例索引：保留 1-2 条用户确认过的代表用例引用
