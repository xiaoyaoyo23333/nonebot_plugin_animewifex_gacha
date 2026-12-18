# 数据存储

> 回到 [README](../README.md)

数据目录默认为 `<NoneBot2 data_dir>/animewifex_gacha`（全局 `data_dir` 未配置时为
`<项目目录>/data/animewifex_gacha`），可用 `ANIMEWIFEX_GACHA_DATA_DIR` 覆盖。

```text
animewifex_gacha/
├── config/
│   ├── <群号>.json          # 该群成员的老婆记录
│   ├── gacha_<群号>.json     # 该群的十连抽状态
│   ├── collection.json      # 收集进度记录（按用户一份，跨群共享）
│   ├── group_collection_<群标识>.json  # 该群的收集进度（群里所有人共用一份）
│   └── records.json         # 每日换老婆次数记录（仅 change 一个分区）
└── img/wife/                # 本地图库（可手动放图）
```

> ⚠️ `data_dir` 是**相对 NoneBot2 启动目录（CWD）**的。用计划任务 / NSSM 启动且
> CWD 不是项目根目录时，数据会落到别处——建议显式写绝对路径。

## 十连抽状态 `gacha_<群号>.json`

```json
{
  "u12345": {
    "pickup": "约会大作战!五河琴里.jpg",
    "count": 37,
    "ten_date": "2026-10-22",
    "single_count": 12,
    "single_pickup": true,
    "single_target": "约会大作战!五河琴里.jpg",
    "work_up": "约会大作战",
    "work_count": 4,
    "single_work_count": 0,
    "auto_pick_count": 1,
    "punish_until": "2026-11-01",
    "pending": {
      "kind": "gacha",
      "date": "2026-10-22",
      "options": ["轻小说!明日香.jpg"]
    },
    "up_history": [
      {"kind": "ten", "count": 37, "date": "2026-10-22", "img": "约会大作战!五河琴里.jpg"}
    ]
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `pickup` | 当前 Pick Up 老婆（图库文件名） |
| `count` | 十连抽距上次出 Pick Up 的累计抽数（出 UP 即清零） |
| `ten_date` | 最近一次十连的日期，用于「每天一次」限制，也是「单抽与十连二选一」的判定依据 |
| `single_count` | 单抽自己的累计抽数（与十连分开计，出 UP 即清零） |
| `single_pickup` | 是否把 Pick Up 运用到单抽（回答过「是」为 true） |
| `single_target` | `single_pickup` 这份答案绑定的 Pick Up 目标；与当前 `pickup` 不一致时答案作废 |
| `work_up` | 「up on」作品加权的**作品名**（图库原名），单抽与十连都按它算概率池 |
| `work_count` | 十连抽距上次命中作品池的累计抽数（命中即清零），驱动作品池的软保底 / 硬保底 |
| `single_work_count` | 单抽自己的作品池累计抽数（与十连分开计，命中即清零） |
| `ask` | 待回答的「是否运用至单抽」问题（跨天失效） |
| `pending` | 待用户回复数字选择的列表（`gacha`=十连结果 / `pickup`=Pick Up 候选），跨天失效 |
| `auto_pick_count` | 累计「十连超时被 bot 自动选择」的次数；攒够 3 次触发惩罚并清零 |
| `punish_until` | 惩罚截止日期（`YYYY-MM-DD`）；期间十连被拒、只能单抽，到期后自动恢复 |
| `up_history` | Pick Up 出货历史（最新在前，最多 10 条），每条是 `{"kind": "ten"\|"single", "count": 出货抽数, "date": "YYYY-MM-DD", "img": "出货时的角色.jpg"}` |

> `up_history` 里的 `img` 是后加的字段，早于它的旧记录没有它——
> 缺了就用当前 Pick Up 的角色名顶上。

## 收集进度 `collection.json`

按**用户**记一份、**跨群共享**：

```json
{
  "1001": ["约会大作战!五河琴里.jpg", "轻小说!明日香.jpg"]
}
```

- 键是用户 id（OneBot 是数字 QQ 号，官方接口是 openid）；
- 值是这个用户**真正抽到手**过的图库文件名，按收集先后排列（末尾是最近收集的那张）；
- 图库里已经删掉的图不再计入收集进度的分子，但仍保留在文件里（补回图库就自动重新算上）。

## 群收集进度 `group_collection_<群标识>.json`

**该群**的收集进度，群里所有人共用一份：

```json
{
  "约会大作战!五河琴里.jpg": {"name": "小明", "date": "2026-12-05"}
}
```

- 键是图库文件名，值里的 `name` 是**最近抽到这张的是谁**（给「（来自 xxx）」那行用）；
- 插入顺序即收集先后，末尾是最近收集到的那张。

## 老婆记录 `<群号>.json`

每个群一份，记录该群成员今天的老婆（`img` / `date` / `owner` / `locked` / `source`）。
`locked` 为 true 时表示这张是通过十连命中的 Pick Up，当天不可更换。

## 写入方式

JSON 均为**原子写入**（临时文件 + 替换），并对文件被外部改坏的情况做了降级处理
（非法条目丢弃并打日志）。每天零点后自动清理过期的次数记录
（`records.json` 里的换老婆次数）。
