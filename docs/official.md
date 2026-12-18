# QQ 开放平台官方接口

> 回到 [README](../README.md)

除了常见的 OneBot V11 实现（NapCat / LLOneBot / go-cqhttp 等），本插件也支持
**QQ 开放平台的官方机器人接口**（适配器 `nonebot-adapter-qq`）。
官方接口的消息体系与 OneBot 差别不小，插件里专门开了一个 `qq_official.py` 做适配，
**同一份代码两边都能跑**，OneBot 的行为完全不受影响。

## 接入步骤

**1. 装适配器**（可选依赖，只有用官方接口才需要）：

```bash
pip install nonebot-adapter-qq
```

官方适配器需要 HTTP 客户端驱动，`.env` 里要有：

```dotenv
DRIVER=~fastapi+~httpx+~websockets
```

**2. 注册适配器**（`bot.py`）：

```python
import nonebot
from nonebot.adapters.qq import Adapter as QQAdapter

nonebot.init()
driver = nonebot.get_driver()
driver.register_adapter(QQAdapter)
nonebot.run()
```

**3. 填机器人的凭据**（`.env`）：

```dotenv
QQ_BOTS='[{"id":"<AppID>","secret":"<机器人密钥>","intent":{"c2c_group_at_messages":true}}]'
```

- `id` 填 **AppID**（不是 QQ 号），`secret` 填开放平台「开发设置」里的**机器人密钥**；
  适配器会用这两样自动换取 access_token，**不需要**自己填令牌；
- 想收群聊消息必须开 `c2c_group_at_messages`，否则群里的消息根本收不到；
- 走 WebSocket（默认）不用配回调地址；走 WebHook 才需要 `"use_websocket": false`
  并在开放平台填 `https://你的域名/qq/webhook`；
- ⚠️ **别再走「改 API 地址」的沙箱路子**：`sandbox.api.sgroup.qq.com`、
  `api.sgroup.qq.com/sandbox/...`、`sandbox.api.bot.qq.com` 实测全部 404。

**4. 开放平台侧**：应用管理 → 机器人 → 创建机器人（群机器人选「群聊」场景），
并在「开发配置」里订阅群消息事件。沙箱机器人只有 2 个测试群。

**5. 在开放平台注册指令**（可选，但建议）：指令名不能带空格，中文没问题。

```text
/老婆帮助  /抽老婆  /查老婆  /换老婆  /十连抽老婆
/pick_up  /更换pick_up  /up_on  /收集进度  /出货记录
```

注册了才有指令面板；聊天里直接打裸命令（`收集进度` / `我的进度` / `进度`）也一样能触发。

## 官方接口与 OneBot 的差异（插件已自动处理）

| 能力 | OneBot V11 | QQ 官方接口 | 插件的处理 |
| --- | --- | --- | --- |
| @ 某人（接收） | `at` 段 / `qq` 键 | `mention_user` 段 / `user_id` 键 | 两边都认，自动切换 |
| @ 某人（发送） | `MessageSegment.at()` | **发不出 @ 标记** | 官方路径改用引用回复表达「回你」 |
| 本地图片（发送） | `MessageSegment.image(file=…)` | `MessageSegment.file_image(Path)` | 自动切换 |
| 引用回复 | `MessageSegment.reply()` | `MessageSegment.reference()`（引用的 id 要用 `REFIDX_xxx`） | 官方路径自动切换 |
| 内联按钮 | 无 | `markdown` + `keyboard` 段（**指令按钮** `action.type=2`） | 仅官方路径挂，按钮不可用时自动降级纯文本 |
| 昵称 | `sender.card` | `author.username` | 两边都取 |
| 群 / 用户 id | 数字 QQ 号 | `group_openid` / `member_openid` | 直接用，插件本来就按「群 + 用户」存 |
| 文本里的链接 | 允许 | **会被 QQ 拒收** | 官方模式下自动改写文案、摘掉链接 |
| 文字 + 图片同发 | 一条消息 | 一条消息（`msg_type=7` + `content`） | 官方路径同样是一条消息 |
| 命令前缀 | `COMMAND_START` | `COMMAND_START` + 额外认 `/` | 官方路径 `/抽老婆` 也能命中 |
| 带空格的命令名 | 直接用 | **指令名不能带空格**，只能注册 `/pick_up` | 官方路径额外认 `pick_up` / `更换pick_up` / `up_on` 下划线别名 |
| 收集进度指令名 | `收集进度` / `我的进度` / `进度` 都认 | 注册 `/收集进度`；聊天里打 `我的进度`、`进度` 也认 | 两边都认这三种写法 |
| 拟人化延迟 | 2～8 秒 | **秒回**（不等待） | 官方路径跳过延迟 |
| 超管身份 | `SUPERUSERS`（QQ 号） | openid / 群角色 | 见下方「官方接口下的超管」 |

## 引用回复

官方群里机器人是被 **@** 触发的，回复时用**引用原消息**来表达「这条是在回你」：

```
Bot ：[引用你那条「抽老婆」] 你今天的老婆是来自《轻小说》的明日香，请好好珍惜哦~
      [图片]
```

- **一条消息**：文字与图片在**同一条**里（`msg_type=7` 允许同时带 `content`）；
- **用引用，不用 @**：腾讯文档里 `<@member_openid>` 只是「**收到**消息」时 content 里的写法，
  **出站消息没有这种语法**；适配器把 `mention_user` 段渲染成 `<@openid>` 之后，
  QQ 会把它当**明文**显示（现场实测过，群里直接出现 `<@0FEC185EBDC2695CEE15601FF5D3BA53>`）。
- **引用的 id 用 `REFIDX_xxx`**：引用**非机器人消息**时，腾讯要求用事件
  `message_scene.ext` 里的 `msg_idx`，直接用事件 id 是引用不到的。
  拿不到这个值时插件退化成普通消息（不报错）；
- **正文不重复喊名字**：既然有引用块指明在回谁，正文里就不再来一遍
  （是「你今天的老婆是…」，不是「小明，你今天的老婆是…」）；**OneBot 那边没有引用块**，
  名字仍然照旧写在正文里。

> **带按钮的回复会用 markdown 排版**（标题 `##`、有序列表 `1.`、空行分段），
> 换行是**真换行符**——写成字面量两字符 `\n` 会被 QQ 当普通文字显示（已实测确认）。
> 官方路径下没有按钮时正文仍是普通文本，版式也跟着保持原样。

## 内联按钮

官方接口支持在 markdown 消息里挂**内联按钮**。插件用的全是**指令按钮**
（`action.type=2`）：点一下腾讯把命令**预填进输入框**（自动带上 @机器人），
用户改完再自己发送。

> **为什么不用回调按钮**（`action.type=1`，点一下直接生效）：
> 回调依赖 `INTERACTION_CREATE` 事件，而 `nonebot-adapter-qq` 的
> `Intents.interaction` **默认是 False**——没在 `.env` 里显式打开的话，
> 点击只会弹「请求第三方失败」。指令按钮不依赖任何事件订阅，开箱即用。

| 场景 | 按钮 | 点了输入框里会出现 |
| --- | --- | --- |
| 单抽老婆的结果 | `🔄换老婆` | `@机器人 /换老婆` |
| 单抽老婆的结果（已把 Pick Up 用进单抽时） | `🎯换pick up` | `@机器人 /pick_up `（补上角色名） |
| 单抽老婆的结果（**出了** Pick Up 时） | `📊出货记录` | `@机器人 /出货记录` |
| 十连抽老婆的结果 | `🎯换pick up` / `📊出货记录` / `👆自选老婆` | `@机器人 /pick_up ` / `/出货记录` / `/1` |
| 还没 pick up 就发十连 | `🔍pick up` | `@机器人 /pick_up ` |
| pick up 重名候选 | `1️⃣` `2️⃣` … | `@机器人 /1`（改成别的序号即可） |
| 「是否把 Pick Up 角色也用进单抽？」 | `✅是` `❌否` | `@机器人 /是` / `@机器人 /否` |

- **「📊出货记录」是整合进现有消息的**，不额外再发一条：十连挂在「十连抽老婆结果」
  那条上，单抽则挂在**出了 Pick Up** 那次的按钮消息上（没出货时不挂——没记录可看）；
- **为什么没有 1~10 十个数字按钮**：十个按钮占两行太占地方，改成**一个**
  「👆自选老婆」按钮——点了输入框里出现 `@机器人 /1`，改成 `/7` 再发就是选第 7 张；
- **单抽结果合成一条**：腾讯文档《发送群聊消息》的请求体里 `keyboard` 是**顶层独立字段**，
  所以「引用 + 文字 + 图片 + 按钮」可以**一条**发出去（`msg_type=7` + `media` + `keyboard`）。
  适配器自己发会优先判成 markdown（图片被丢），所以插件在这一条路径上自己组装请求体；
  服务端不认这种组合时（`22006` / `340069` 等）**自动退回**「先图文、后按钮」两条，
  并记住这个实例合成不了，不再每条都白试；
- 想手动关掉：`ANIMEWIFEX_GACHA_OFFICIAL_BUTTONS=false`。

> 2026/04/23 起腾讯已把**群聊自定义 Markdown** 开放给所有机器人，
> 不再需要单独申请 Markdown 模版权限；万一还是被拒（`304036` / `40034127`），
> 插件会**自动降级**成纯文本消息（功能不受影响），并记住这个实例用不了按钮。

## 下划线指令

QQ 开放平台的**「指令」名不允许带空格**——「/pick up」在开放平台上根本提交不上去，
只能注册成 `/pick_up`。所以官方接口下插件额外认一组**下划线别名**：

| 开放平台注册的指令 | 等价的写法 | 说明 |
| --- | --- | --- |
| `/pick_up` | `pick up` | 指定 Pick Up! 老婆 |
| `/更换pick_up` | `更换pick up` | 更换 Pick Up! 老婆 |
| `/up_on` | `up on` | 给整部作品加权 |

- `/pick_up 五河琴里` 与 `/pick up 五河琴里` **完全等价**；
  `/up_on 约会大作战` 与 `/up on 约会大作战` **完全等价**；
- 也可以省略参数前的空格：`/pick_up五河琴里`、`/up_on约会大作战` 同样认；
- **只在官方接口下生效**：OneBot 那边仍然只认带空格的写法，行为一点没变；
- 插件的按钮预填的也是下划线写法（`@机器人 /pick_up `），和开放平台的指令对得上。

## 四个坑（插件已规避）

- **本地图片必须走 `file_image(Path)`**：官方适配器的 `image()` 只收公网 URL，
  把本地路径当 URL 发过去，腾讯会去拉那个路径，报 `40093010 上传URL错误`；
- **图文同发失败要有兜底**：官方接口的富媒体要先上传换 `file_info`，上传失败时整条
  `send` 会直接抛异常。插件先按「一条消息」发，万一被拒再**自动降级**为
  「先发文字、再发图片」两条，图片失败也只记一条 warning，不会把已经发出去的文字弄丢；
- **富媒体消息必须带非空 `content`**：腾讯侧要求发媒体时 `content` 不能为空，
  适配器会把空 `content` 直接从请求体里剔掉（被判成「消息类型与内容不匹配」）。
  降级路径里插件会给媒体那条补一个空格占位；
- **发不出 @ 标记**：见上文「引用回复」，别再指望用 `mention_user` 段去 @ 人。

## 官方接口下的超管

官方接口的用户标识是 **openid**，与 `SUPERUSERS` 里的 QQ 号不是一套体系，
填 QQ 号永远匹配不上。插件按下面三条判定（任一命中即可）：

1. **群主 / 群管理员** —— 官方群消息事件里带 `author.member_role`，
   群主开箱即用，**不需要配任何东西**；
2. `ANIMEWIFEX_GACHA_OFFICIAL_SUPERUSERS` 里列出的 openid（逗号分隔）；
3. NoneBot2 的 `SUPERUSERS`（官方接口下一般匹配不上，保留兜底）。

普通用户被拒时，插件会把他的 openid 一并回显出来，方便直接抄进配置：

```
Bot ：这个指令只有超级用户才能用哦~（你的标识是 ABCDEF123456，
      可把它填进 .env 的 ANIMEWIFEX_GACHA_OFFICIAL_SUPERUSERS 后再试）
```

## 硬限制（平台侧，插件改不了）

- **群里必须 @ 机器人**：官方群机器人只推送被 @ 的消息，别人发「抽老婆」不带 @ 是收不到的；
- **不能主动私聊**：C2C 也需要用户先 @ 或主动打招呼；
- **一条消息只带一个引用、一个媒体主载荷**；
- **发不出去带链接的文本**：链接需要 ICP 备案与域名校验，插件已把含链接的文案改写成不含链接的说法；
- **IP 白名单**：新机器人默认强制启用，部署机的公网 IP 必须加进白名单，否则连不上网关；
- **主动消息有频控**：认证后 60 条/分，单关系 20 条/分，每个群每天最多 1000 条；
- **被动回复有时效**：5 分钟内有效，每条用户消息最多回 5 次。

## 和 OneBot V11 同时用

**可以同时装、同时跑**，两套适配器互不干扰：

```bash
pip install nonebot-adapter-onebot nonebot-adapter-qq
```

```python
import nonebot
from nonebot.adapters.onebot.v11 import Adapter as OneBotV11Adapter
from nonebot.adapters.qq import Adapter as QQAdapter

nonebot.init()
driver = nonebot.get_driver()
driver.register_adapter(OneBotV11Adapter)
driver.register_adapter(QQAdapter)
nonebot.run()
```

驱动要一次满足两边：`DRIVER=~fastapi+~httpx+~websockets` 一份就够。
端口也不冲突：官方接口的 WebSocket 模式与 OneBot 的正向 WS 都是**出站**连接，
不占本地端口；只有反向 WS（`/onebot/v11/ws`）和官方 Webhook（`/qq/webhook`）
才需要监听，而它们挂在同一个 FastAPI 服务上即可。

要留意三件事：

1. **这是两个不同的机器人身份**：OneBot 那边是普通 QQ 号，官方这边是 AppID 机器人；
2. **老婆数据不互通**：OneBot 的群 id 是数字群号，官方接口的是 `group_openid`（一串 GUID），
   插件按群分文件存，两边各算各的「今天的老婆」；
3. **同一个群里会答两遍**：插件不区分是哪个 bot 触发的，不想这样就把其中一个 bot 摘掉，
   或给插件开 `ANIMEWIFEX_GACHA_BLOCK_OTHER_PLUGINS=true` 独占命令。

超管配置两套并存：`SUPERUSERS`（QQ 号，给 OneBot 用）+
`ANIMEWIFEX_GACHA_OFFICIAL_SUPERUSERS`（openid，给官方接口用）。

## 排查

| 现象 | 处理 |
| --- | --- |
| 回复里冒出 `<@0FEC…>` 这种乱码 | 旧版插件发的 @ 标记；升级到 2026-11-22 那批版本并**重启 nb** |
| 回复没有按钮 | 群聊 markdown 2026/04/23 起已对所有机器人开放；仍报 304036 / 40034127 说明该机器人没权限，插件会自动发纯文本，功能不受影响 |
| 十连结果显示满屏 `\n` | 旧版把换行写成了字面量两字符；升级到 2026-11-22 那批版本并**重启 nb** |
| 按钮点了弹「请求第三方失败」 | 旧版用的是回调按钮，依赖 `INTERACTION_CREATE` 事件而它默认 False；升级到按钮全改成指令按钮的版本并**重启 nb** |
| 注册不了「/pick up」指令 | 指令名不允许带空格，改注册成 `/pick_up`、`/更换pick_up`、`/up_on` |
