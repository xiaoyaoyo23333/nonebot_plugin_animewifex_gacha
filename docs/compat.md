# 兼容性

> 回到 [README](../README.md)

插件通过「能力探测 + 逐级回退」的方式编写，不绑定任何特定 NoneBot2 / 适配器版本。

## 能力探测表

| 能力 | 处理方式 |
| --- | --- |
| bot / event 获取 | 一律用依赖注入（`bot: Bot, event: Event`），不碰 `matcher.bot` / `matcher.event`——后者在 2.4+ 已不存在 |
| 机器人自身账号 | `bot.self_id`，不依赖 `Event.get_self_id()`（2.4+ 已移除） |
| 群聊判定 | `get_session_type()` → 事件 `message_type` 字段 → `group_id` 属性 |
| 发送者昵称 | `get_user_name()` → `sender.card` / `sender.nickname` → `member.card` / `user.display_name` →（官方接口）`author.username` |
| 消息段构造 | 从事件取适配器的消息段类再调其 `text()` / `at()` / `image()`，缺失则按标准字段直接构造 |
| @ 目标解析 | OneBot 按 `segment.type == "at"` + `data["qq"]`；官方接口按 `mention_user` + `data["user_id"]`，两者都认 |
| 本地图片 | OneBot 用 `image(file=…)`；官方接口用 `file_image(Path)`（它的 `image()` 只收 URL） |
| 引用回复 | OneBot 用 `reply()`；官方接口用 `reference()`，且引用的 id 取 `message_scene.ext` 的 `msg_idx`（`REFIDX_xxx`） |
| 内联按钮 | 仅官方接口支持：`markdown` + `keyboard` 段；markdown 权限不足时自动降级成纯文本 |
| 自选序号 | `3` 与 `/3` 都表示「选第 3 个」（`+3` / `＋3` **不认**） |
| 命令别名 | **仅官方接口**：`pick_up` = `pick up`、`更换pick_up` = `更换pick up`、`up_on` = `up on` |
| 拟人化延迟 | OneBot 按长度自适应等 2～8 秒；官方接口**跳过**等待，收到就秒回 |
| pydantic | 同时兼容 v1（`__fields__` / `parse_obj_as` / `.copy()`）与 v2（`model_fields` / `TypeAdapter` / `.model_copy()`） |

## 已验证的运行环境

| Python | NoneBot2 | OneBot 适配器 | pydantic | 集成测试 | 端到端 |
| --- | --- | --- | --- | --- | --- |
| **3.11.9** | **2.4.2** | nonebot-adapter-onebot 2.4.3 | 2.14.1 | ✅ 326 | ✅ 67 |
| **3.11.9** | 2.4.2 | nonebot-adapter-onebot 2.4.3 | 1.10.26 | ✅ 326 | ✅ 67 |
| 3.11.9 | 2.5.0 | nonebot-adapter-onebot 2.4.6 | 2.14.1 | ✅ 326 | ✅ 67 |
| 3.12.10 | 2.4.2 | nonebot-adapter-onebot 2.4.3 | 2.14.1 | ✅ 326 | ✅ 67 |
| 3.12.10 | 2.4.2 | nonebot-adapter-onebot 2.4.3 | 1.10.26 | ✅ 326 | ✅ 67 |
| 3.12.10 | 2.5.0 | nonebot-adapter-onebot 2.4.6 | 2.14.1 | ✅ 326 | ✅ 67 |

- 另有 **QQ 官方接口**（`nonebot-adapter-qq` 1.7.4）的专门测试 **175 项**：
  用真实的 `nonebot.adapters.qq` 群消息事件 / 消息段 / Bot 驱动插件，
  校验官方接口下产出的消息段确实是 `file_image` / `reference` 这些官方段类型；
- 源码语法经 `ast.parse(feature_version=...)` 校验，**Python 3.9 – 3.12 均可解析**；
- 官方适配器要求 NoneBot2 ≥ 2.5.0，所以官方接口只在
  **Python 3.12.10 / NoneBot2 2.5.0 / pydantic 2.14.1 / nonebot-adapter-qq 1.7.4** 上验证；
- ⚠️ 官方接口那组测试是在**本机用真实适配器的事件与消息段**跑的，
  **没有**连真实的 QQ 开放平台账号联调过。上线前请先在自己的沙箱群实测一遍。

## Windows 注意事项

1. **时区数据（tzdata）**：Windows 的 Python 默认不带 IANA 时区库。未安装时插件不会崩溃，
   会退化为固定 UTC+8——默认时区本就是东八区，「今天」的判断依然正确；
   但若把 `ANIMEWIFEX_GACHA_TIMEZONE` 改成带夏令时的时区，请务必 `pip install tzdata`。
   也可用环境变量 `TZ=Asia/Shanghai` 指定。

2. **数据目录是相对路径**：默认的 `data/animewifex_gacha` 相对于 **NoneBot2 的启动目录（CWD）**。
   用计划任务 / NSSM / 快捷方式启动且 CWD 不是项目根目录时，数据会落到别处，
   建议显式指定 `ANIMEWIFEX_GACHA_DATA_DIR=D:/nonebot-bot/data/animewifex_gacha`。

3. **本地图库文件名**：支持中文与 `!`、`空格` 等字符（`作品名!角色名.jpg`）。
