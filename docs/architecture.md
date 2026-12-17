# 代码结构

> 回到 [README](../README.md)

插件按「玩法 / 适配器」两层分开，两个 QQ 适配器（OneBot V11·V12 与
QQ 开放平台官方接口）各有自己的一份实现，互不干扰。

| 文件 | 职责 |
| --- | --- |
| `__init__.py` | **抽卡玩法** + 命令分发（抽老婆 / Pick Up / up on / 十连 / 存储） |
| `adapter.py` | **分派层**：按事件类型在 OneBot 与官方接口之间选 |
| `onebot.py` | OneBot V11 / V12 路径的实现（`at` 段、`reply` 段、`SUPERUSERS`…） |
| `qq_official.py` | QQ 开放平台官方接口路径的实现（`mention_user` 段、`reference` 段、按钮、markdown…） |
| `msgseg.py` | 两边**共用**的底层（消息段类型获取、消息组装、昵称回退） |
| `storage.py` | JSON 持久化 |
| `config.py` | 配置模型与环境变量前缀 |

## 依赖方向

```text
__init__.py → adapter.py → { onebot.py, qq_official.py } → msgseg.py
```

单向、无循环导入。

## 硬约束

- `__init__.py` 里**一行 `qq_official.` 都不许有**——官方专属逻辑一律搬到
  `qq_official.py`，OneBot 专属的搬到 `onebot.py`，共用的放 `msgseg.py`；
- 改完适配层必须跑 OneBot 的逐字节回归检查，确认 OneBot 行为没被改到；
- `qq_official.py` 模块级**刻意不 import `nonebot.adapters.qq`**——
  官方适配器是可选依赖，没装它的环境也必须能正常导入插件。

## 消息段

必须用适配器工厂构造（`MessageSegment` 在 2.4.2 / 2.5.0 里都是抽象类，
都没有 `text()` / `image()` 工厂）。插件的做法是**从事件取适配器的消息段子类**
再调用，基类缺工厂时另有按标准字段直接构造的兜底分支。

按钮文字统一带 emoji、最多 10 字符。

## 存储层

`storage.py` 的 `sanitize_gacha_state()` 是**白名单式过滤**——
新增状态字段时**必须**往里加，否则状态写进去会立刻被丢掉。
