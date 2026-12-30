# DSH 工作记忆

> 首次记录：2026-12-23；最近更新：2026-12-30。仅记录插件名称与简要使用习惯，方便换电脑后快速恢复。

## 记忆更新规则

- **仅在用户明确说“上传到 Git / 保存记忆到 Git”时，才更新本文件并提交上传。**
- 不在普通对话结束时自动记录或同步。
- 不记录密码、验证码、Token、API Key 或完整会话内容。

## 本机 DSH 环境

- Windows x64，DSH Desktop `0.3.0-rc.4`
- 当前 profile：`desktop`（`%USERPROFILE%\.dsh\profiles\desktop`）
- 已接入 WorkRally（通过 DSH 插件 `dsh-workrally` 自带的 WorkRally MCP，可使用创作台与创作技能）

## 已安装的插件

- `dshmarket`
- `billion-context`
- `dsh-mobile-plugin`
- `dsh-help-me-to-ask`
- `@nanmicoder/dsh-agent-teams`
- `dsh-purge-community`
- `dsh-infinite-gen-5`
- `dsh-workrally`
- `dsh-skillpie`（已安装，当前未启用）

## 使用习惯

- 使用简体中文沟通，偏好直接、可执行的结论，期望看到实际安装结果与验证信息。
- 安装或更新插件时优先读官方仓库说明、选用最新稳定版；先检查旧版本，尽量保留原设置原地迁移。
- DSH 的重启由用户本人操作，助手负责安装并向用户报告实际版本与 profile。
- 逆向分析使用 IG5（默认 Ghidra 引擎），以静态分析为主，不主动运行样本；样本路径直接给本机绝对路径。
- AI 创作使用 WorkRally（已接入 DSH）；生成类操作会消耗平台积分时，先确认参数再执行。
- 更换电脑时，让助手先读这份文档，按需重新安装插件；记忆仍在用户明确要求时才更新上传。
