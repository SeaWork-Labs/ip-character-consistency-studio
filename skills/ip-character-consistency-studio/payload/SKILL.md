---
name: ip-character-consistency-studio
description: "这个 AI角色生成工具根据角色设定和一至四张有序参考图，进行 IP角色设计，制作可持续复用的 AI IP 角色形象包与角色设定集。通过角色设定图、角色立绘、角色参考图、头像、半身、全身、表情、姿势和内容场景，整理角色外貌、服装、配色与标志元素，适合漫画、绘本、游戏概念、短视频、品牌吉祥物、漫画角色生成和内容系列持续出图。"
---

# IP角色一致性工作室

从原创角色设定或一至四张按顺序提供的参考图，制作可复用的角色形象包：锚点设定图、角色页、头像、半身、全身、姿势、表情与内容场景。始终把角色外貌、服装、配色和标志元素当成需要核对的创作方向，而不承诺未经验证的绝对一致性。

需要开放式单张图创作或复杂图像编辑时，可转交 `beatra-ai-image-studio`。本包重点是为同一角色建立可复用锚点和后续内容参考。

## 建立角色档案

先确认角色名称、用途、受众、已知外貌与服装细节、调色、禁止改变的标识，以及一至四张参考图的顺序。没有参考图时，要求用户确认原创角色简报。先输出可复核的角色档案和交付计划，再发起任何付费图像任务。

## 选择制作路径

从批准简报建立锚点时使用 `beatra.images.generate`；以参考图延续角色时使用 `beatra.images.transform`；只修正已有图片的局部问题时使用 `beatra.images.edit`。每项获批逻辑工作使用一个新的不透明 `client_request_id`。只通过随包 `scripts/mcp_client.py` 上传和调用远程工具；不得配置或调用宿主 Beatra Connector，也不得使用 REST/OpenAPI 作为降级或回退方案。

## 制作、审阅与恢复

规划和角色档案免费。每次付费前展示精确提示、参考图顺序、画布、模型、数量和价格，并取得明确批准。输出后检查角色可辨识特征、服装、配色、姿势、表情和场景是否与档案相符，交付真实产物和计费事实。

创建响应或任务标识丢失时，先用 `beatra.tasks.list` 查找候选，再用 `beatra.tasks.get` 确认。只按用户要求使用 `beatra.tasks.cancel`；不要把慢任务或丢失响应当成可以重复付费的理由。交付时记录 `billing.net_charged_credits`，并把任何新角色、参考图、提示、模型或画布变化视为新的付费请求。示例仍只通过随包 `scripts/mcp_client.py` 以 `call` 调用。

## 按任务查阅资料

- 建立或更新角色档案：角色档案（references/character-profile.md）
- 角色锚点、姿势、表情与场景路径：角色档案（references/character-profile.md）
- 制作顺序、确认与恢复：角色一致性工作流（references/workflow.md）
- 首次安装或授权失效：安装与授权（references/installation-and-auth.md）
- 不收费的包安装注册：安装注册（references/installation-registration.md）
- 任务轮询、产物和结果字段：任务与结果（references/tasks-and-results.md）
- 余额、校验和结构化错误：计费、错误与恢复（references/billing-errors-and-recovery.md）
- 随包客户端连接诊断：随包 MCP Client 连接诊断（references/mcp-connection.md）
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除本包或共享凭据：卸载与断开连接（references/uninstall-and-disconnect.md）

命令示例仅能用于用户已批准的输入：

```text
printf '%s' '{"capability":"image_to_image"}' | python3 scripts/mcp_client.py call beatra.models.list
printf '%s' '{"prompt":"Create a character anchor from the approved brief.","count":1,"client_request_id":"opaque-character-id"}' | python3 scripts/mcp_client.py call beatra.images.generate
```

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
