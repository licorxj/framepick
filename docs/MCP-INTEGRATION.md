# MCP 集成说明

这个仓库包含 `framepick` Skill 的公开说明和客户端展示元数据。它不包含本机帧选选择器、第三方 Opus 素材库、浏览器缓存、选择记录或任何登录凭据。

要在另一台机器使用，需要先部署帧选选择器项目，再注册一个名为 `framepick` 的 stdio MCP 服务。MCP 服务需要提供以下工具：

- `search_library`
- `get_item`
- `read_source`
- `open_picker`
- `read_selection`
- `wait_selection`
- `list_history`

客户端配置中的命令和参数必须改成目标机器的实际路径。不要把包含本机绝对路径、Token、Cookie 或选择记录的配置提交到 Git。

建议工作流：

1. 用 `search_library` 分别检索画风、动效和模板。
2. 用 `get_item` 核对画幅、时长和镜头数。
3. 用 `open_picker` 打开本次项目的专属选择链接。
4. 等用户在网页中确认方案后，用同一个 `request_id` 调用 `read_selection` 或 `wait_selection`。
5. 读取确认结果中的设计备注、时间轴和源码版本，再在 Remotion 项目中制作预览。

确认风格只确定创作方向，不代表批准正式渲染或发布。
