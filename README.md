# 帧选 · Remotion 风格选择器

作者：晴沐智坊  
主页：https://www.licorxj.online/

这个包是给 SkillHub 使用的 Skill 定义。它指导 Agent 调用已安装的 `framepick` MCP，检索 Remotion 画风、动效和模板，并在用户确认后读取方案。

使用前需要在目标机器上另行部署帧选项目及其 MCP 服务，并在客户端注册名为 `framepick` 的 MCP。Skill 本身不携带本机绝对路径、浏览器缓存、选择记录、凭据、第三方素材库或完整 Remotion 工程。

帧选的选择流程是：检索参考 → 打开专属选择链接 → 等待用户确认 → 读取确认方案 → 由后续视频项目制作预览。选择风格不等于批准正式渲染或发布。
