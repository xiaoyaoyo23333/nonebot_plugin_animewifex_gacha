# nonebot_plugin_aniwifex_gacha

二次元老婆插件的 **Gacha 分支**：在「抽老婆 / 查老婆 / 换老婆」之上，
加一套**「十连抽老婆」卡池玩法**（Pick Up 提概率 + 120 抽保底），
外加「收集进度」「出货记录」「up on 整部作品加权」。

适合「每天抽个老婆 + 想要点抽卡仪式感」的群。

**作者**：xiaoyaoyo23333（移植）、MiniMax Code（AI 辅助开发与维护）、monbed（astrbot插件原作者）
**仓库**：<https://github.com/xiaoyaoyo23333/nonebot_plugin_animewifex_gacha>

## 更新记录

> 完整详细版见 [`docs/changelog.md`](docs/changelog.md)（从 `v3.0.0` 起逐条累积）。

- **2026121805** 文档措辞规范化：统一为中性技术表述
- **2026121804** 更新记录扩写：补齐 `v3.0.0` 起的完整历史
- **2026121803** README 精简（原 1368 行 → 273 行），深度内容挪到 [`docs/`](./docs)
- **2026121802** 卡池机制详解 + `up on` 使用示例（纯文档）
- **2026121801** 新增 `up on+作品名`：给整部作品提概率（共享 10% 概率池）
- **2026121002** README 重构（1337 → 1196 行）
- **2026121001** 新增作品名别名（`蔚蓝档案` = `Blue Archive`）
- **2026120903** 名字打错也能对上：归一化比较 + 相近名字建议
- **2026120902** `pick up 作品名` 会列出该作品下的老婆名
- **2026120901** 缺图引导不再记录缺失老婆（缺失清单整套下线）
- **2026120503** 收集进度拆成「个人 + 当前群聊」两块
- **2026120502** 出货记录改版式；单抽「图片 + 按钮」合成一条
- **2026120501** 新增 `出货记录`；收集进度条加长到 20 格
- **2026120302** `收集进度` 改名（原名「图鉴」）+ 称号阶梯
- **2026120301** 新增 `收集进度`（进度条 / 称号 / 历史回填）
- **2026112204** 拆分适配层（`adapter` / `onebot` / `qq_official` / `msgseg`）
- **2026112203** 版本号改用日期制 `YYYYMMDDNN`
- **2026112202**（= v3.8.0）官方路径认下划线指令（`pick_up` ≡ `pick up`）
- **2026112201**（= v3.7.0）按钮全改指令按钮；去掉 `+N`；新增「🔍pick up」
- **v3.6.0** 按钮布局与 markdown 排版（真换行 / emoji / 十连改两个按钮）
- **v3.5.0** 官方路径改引用回复；加内联按钮；官方路径取消拟人化延迟
- **v3.4.0** 官方路径图文一条消息同发；官方路径认斜杠命令
- **v3.3.0** @ 别人时不插嘴
- **v3.2.0** 新增 QQ 官方接口（QQ 开放平台）兼容
- **v3.1.0** 十连超时自动选择 + 兜底惩罚；「待扩充老婆」清单
- **v3.0.0** 首版：抽 / 查 / 换老婆 + 十连抽老婆卡池 + 拟人化延迟

> 版本号是日期制（`YYYYMMDDNN`），只用于识别版本，**不影响功能**。
> 升级 = 换文件 + 重启 nb。
> （`v3.1.0` ~ `v3.6.0` 当时只在本地改、没上传，日期是推断的，详见 changelog。）

## 快速开始

**1. 装**

```bash
nb-cli plugin install ./nonebot_plugin_aniwifex_gacha
```

或把目录复制到 `src/plugins/aniwifex_gacha/` 再启动 NoneBot2。

依赖 `aiohttp`（自带）、`tzdata`（Windows 上建议 `pip install tzdata`）、
`nonebot-adapter-qq`（只有用 QQ 官方接口才需要）。

**2. 放图**

图库放 `<数据目录>/img/wife/`，文件名统一 `作品名!角色名.jpg`：

```text
data/animewifex_gacha/img/wife/
├── 轻小说!明日香.jpg
└── 约会大作战!五河琴里.png
```

配套图库：<https://github.com/xiaoyaoyo23333/animewifex_repo_x-ver>，下载后整个丢进去即可。

- `!` 前是作品名，**不能省**——Pick Up 的重名判定、十连的《作品名》展示都靠它；
  漏了的文件插件不会删，只会 warning 提示改名。
- 增删图**不用重启**。

**3. 配**

默认配置直接能用。想改数据目录或关掉回复延迟：

```dotenv
ANIMEWIFEX_GACHA_DATA_DIR=D:/nonebot-bot/data/animewifex_gacha
ANIMEWIFEX_GACHA_REPLY_DELAY_MAX=0
```

**4. 试**

```
群友：抽老婆
Bot ：小明，你今天的老婆是来自《约会大作战》的五河琴里，请好好珍惜哦~ [图片]
```

只在群聊生效，私聊不触发。命令必须**整条发**（见下）。

## 指令

| 指令 | 作用 | 限制 |
| --- | --- | --- |
| `抽老婆` | 抽今天的老婆 | 每天一次；与十连二选一 |
| `查老婆 [@用户]` / `查老婆 昵称` | 查自己或别人的老婆 | — |
| `换老婆` | 丢弃当前老婆重抽 | 每天 3 次 |
| `pick up+角色名` | 指定 Pick Up 老婆（2%） | 图库里要有 |
| `pick up+作品名` | 列出该作品下的老婆名，回数字选 | 超过 10 位每次随机列 10 位 |
| `更换pick up+角色名` | 更换 Pick Up 老婆 | 同上 |
| `up on+作品名` | 给整部作品加权（10%） | 单抽十连都生效 |
| `十连抽老婆` | 十连抽卡 | 每天一次；与单抽二选一 |
| `出货记录` | 最近 Pick Up 出货时垫了多少抽 | — |
| `收集进度` / `我的进度` / `进度` | 收集进度（个人 + 群聊） | — |
| `老婆帮助` | 列出全部命令 | — |
| 数字 | 从候选 / 十连结果里选一个 | 需有待选列表 |
| 是 / 否 | 回答「是否把 Pick Up 用进单抽」 | 需有待答问题 |

**匹配规则**：只接受「命令」或「命令 + 空格 + 参数」。

| 消息 | 响应 |
| --- | --- |
| `抽老婆` / `up on 约会大作战` | ✅ |
| `帮我换老婆` / `换老婆啊` / `换老婆。` | ❌ |
| `@某同学 抽老婆` | ❌ 不插嘴（`查老婆 @某人` ✅） |

`pick up` / `up on` 的参数前可以**省空格**（`up on约会大作战` 也认）。
QQ 官方接口下还认下划线写法（`pick_up` / `up_on`），OneBot 不认。

## 玩法

### 抽老婆 / 换老婆

```
小明：抽老婆
Bot ：小明，你今天的老婆是来自《轻小说》的明日香，请好好珍惜哦~ [图片]
```

一整天再发 `抽老婆` 返回同一个人（幂等）。`换老婆` 每天 3 次，
但今天的老婆是十连抽到并锁定的话，换不了。

### pick up：指定一个角色

```
小明：pick up 五河琴里
Bot ：已将pick up!老婆设置成《约会大作战》五河琴里
      可随时发送“更换pick up+老婆名”更换pick up! 老婆
Bot ：是否将pick up!的角色一并运用至单抽？回复「是」或「否」

小明：是
Bot ：好的，之后的「抽老婆」也会按 Pick Up! 概率出图啦
```

那个角色在每抽里占 **2%**，剩下 98% 给图库其他人。
回答「是」后单抽也走这个概率。

### up on：给整部作品加权

```
小明：up on 约会大作战
Bot ：已开启up on!《约会大作战》
      该作品下 12 位老婆共享 10% 概率池（单抽与十连都生效）
```

整部作品占 **10%**，作品里的人平分这 10%。
再发一次别的作品名就是**更换**（不叠加）。

### 十连抽老婆

```
小明：十连抽老婆
Bot ：【十连抽老婆】结果：
      1.《约会大作战》五河琴里 🔖
      2.《轻小说》明日香
      3.《约会大作战》牧岛千咲 🔖
      ...
      已完成10次抽，剩余110次必出pick up!
      已完成十连抽老婆，回复数字以选取今天的老婆

小明：3
Bot ：小明，你今天的老婆是来自《约会大作战》的牧岛千咲（通过十连抽自选） [图片]
```

- **每天一次**，出不出 Pick Up 都能自选一张；出了就直接锁定，不用自选；
- **120 抽保底**：累计 119 抽没出，第 120 抽必出 Pick Up；
- **🔖** 标记的是 `up on` 作品池出的那张——它**只是普通结果**，
  照样要回数字自己选，不锁定、不计出货记录；
- 超过 2 分钟不回数字，bot 会替你随机选一张（可配置关闭）。

### 收集进度 / 出货记录

```
小明：收集进度
Bot ：【收集进度(个人)】11/2628 （0.42%）
      █░░░░░░░░░░░░░░░░░░░░
      称号：崭露头角，还差 2617 个老婆哦~
      最近收集：《哈基米》耄耋娘

      【收集进度(当前群聊)】11/2628 （0.42%）
      █░░░░░░░░░░░░░░░░░░░░
      最近收集：《哈基米》耄耋娘（来自 小明）
```

只算**真抽到手**的（十连里没选中的那 10 张不算，`pick up` 只是指定也不算）。

`出货记录` 看的是「每次 Pick Up 出货时垫了多少抽」。

## 卡池

抽一次卡按三段判定，**总和恒为 1**：

```
① 角色 Pick Up？ ──是──→ 出那个角色（2%）
② 命中作品池？   ──是──→ 从该作品全体随机选一位（10%）
③ 池外均分      ─────→ 其余角色（88%）
```

三段互斥，角色 UP 优先。**作品里有多少人不影响整体的 10%**——
12 人的作品每人约 0.9%，池子越大人均越低，但整体始终 10%。

⚠️ 所以 `up on` 的人反而比池外普通角色**更难单独出**。
`up on` 的意义是「整部作品更容易出」，
想要「某个人更容易出」得用 `pick up`。

> 20 万次抽取实测：2% / 9.85% / 88.15%，合计正好 100%。
> 角色 UP 即使在作品池里，总概率也还是 2%（不重复计权）。

## 配置

前缀 `ANIMEWIFEX_GACHA_`：

```dotenv
ANIMEWIFEX_GACHA_NEED_PREFIX=false          # 是否需要命令前缀
ANIMEWIFEX_GACHA_CHANGE_MAX_PER_DAY=3       # 每日换老婆次数
ANIMEWIFEX_GACHA_REPLY_DELAY_MIN=2          # 回复延迟下限（秒）
ANIMEWIFEX_GACHA_REPLY_DELAY_MAX=8          # 回复延迟上限（秒）；0=秒回
ANIMEWIFEX_GACHA_PICKUP_RATE=0.02           # 角色 Pick Up 概率（2%）
ANIMEWIFEX_GACHA_WORK_UP_RATE=0.10         # up on 作品池概率（10%）
ANIMEWIFEX_GACHA_PITY_LIMIT=120             # 累计多少次必出 Pick Up
ANIMEWIFEX_GACHA_TEN_DRAW_COUNT=10          # 一次十连几张
ANIMEWIFEX_GACHA_TEN_DRAW_AUTO_PICK_SECONDS=120  # 十连自选超时（秒）；0=关闭
ANIMEWIFEX_GACHA_TEN_DRAW_AUTO_PICK_LIMIT=3     # 超时几次触发惩罚；0=关闭
ANIMEWIFEX_GACHA_TEN_DRAW_PUNISH_DAYS=7         # 惩罚天数（期间只能单抽）
ANIMEWIFEX_GACHA_TIMEZONE=Asia/Shanghai     # 判定「今天」用的时区
ANIMEWIFEX_GACHA_COMMAND_PRIORITY=0         # 匹配器优先级，越小越先执行
ANIMEWIFEX_GACHA_BLOCK_OTHER_PLUGINS=false  # true=独占命令
ANIMEWIFEX_GACHA_DATA_DIR=                  # 数据目录
ANIMEWIFEX_GACHA_OFFICIAL_SUPERUSERS=        # 官方接口下的超管 openid
ANIMEWIFEX_GACHA_OFFICIAL_BUTTONS=true        # 官方接口下是否挂内联按钮
```

改完**重启 nb**。旧 Lite 版的 `ANIMEWIFEX_LITE_*` 仍会被读取（新前缀优先）。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 插件加载报错 / 时区异常 | `pip install tzdata` |
| 数据清零了 | 检查启动 CWD；`ANIMEWIFEX_GACHA_DATA_DIR` 写绝对路径 |
| 抽不出图 | 图库为空会有 warning；先放两张本地图验证链路 |
| 指令没反应 | 必须群里发；开了 `NEED_PREFIX` 就得用 `/抽老婆` |
| `pick up 五河琴里` 提示图库暂无 | 图库里没这张；按 `作品名!角色名.jpg` 放好 |
| 数字回复没反应 | 要有待选列表（Pick Up 候选 / 十连结果），且跨天失效 |
| 命令被别人插件抢了 | 保持 `ANIMEWIFEX_GACHA_COMMAND_PRIORITY=0`（默认） |
| 同一指令回了两次 | `ANIMEWIFEX_GACHA_BLOCK_OTHER_PLUGINS=true` 独占 |
| 完整版 / Lite 版和本插件同开 | 基础指令名相同，**必须只开一个** |
| Windows 上时区不对 | `pip install tzdata` |

## 进阶文档

细节都在 [`docs/`](./docs)：

| 文档 | 内容 |
| --- | --- |
| [卡池机制详解](docs/pool.md) | 三段式判定、实测数据、概率调参 |
| [QQ 官方接口](docs/official.md) | 开放平台接入、差异对照、按钮、限制 |
| [数据存储](docs/storage.md) | 各 JSON 文件结构与字段含义 |
| [兼容性](docs/compat.md) | 能力探测表、已验证环境矩阵 |
| [代码结构](docs/architecture.md) | 分层与模块职责 |
| [更新记录](docs/changelog.md) | 从 `v3.0.0` 起的完整详细更新记录 |

## 与 Lite 版 / 完整版的关系

| | 完整版 | Lite 版 | 本插件 |
| --- | --- | --- | --- |
| 包名 | `nonebot_plugin_animewifex` | `nonebot_plugin_animewifex_lite` | `nonebot_plugin_aniwifex_gacha` |
| 配置前缀 | `ANIMEWIFEX_` | `ANIMEWIFEX_LITE_` | `ANIMEWIFEX_GACHA_` |
| 数据目录 | `data/animewifex` | `data/animewifex_lite` | `data/animewifex_gacha` |
| 指令数 | 13 | 4 | **10** |
| 十连卡池 | ❌ | ❌ | ✅ |

数据完全隔离，但**基础指令名相同**（`抽老婆` / `查老婆` / `换老婆`），
同一实例里**只能启用一个**，否则会各答一遍。

从 Lite 版升级：把旧 `data/animewifex_lite` 拷到 `data/animewifex_gacha` 即可；
`.env` 里的 `ANIMEWIFEX_LITE_*` 仍会被兼容读取。

## 许可证与致谢

原作者 monbed（AstrBot 版）。移植与维护：xiaoyaoyo23333、MiniMax Code。
