# 蝶之乡·梦蝶（CoC 7e）

[![Release](https://img.shields.io/github/v/release/fyzh2022/diceframe-coc-butterfly-manor-mengdie?style=flat-square&label=release)](https://github.com/fyzh2022/diceframe-coc-butterfly-manor-mengdie/releases)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](LICENSE)
[![DiceFrame](https://img.shields.io/badge/DiceFrame-content--pack-2f6f62?style=flat-square)](https://github.com/diceframe/diceframe)

![蝶之乡·梦蝶 封面](cover.jpg)

> 郝曼子爵寄来一张邀请函，请你们去蝶之乡做客。
>
> 八年前起，赴约的客人一茬接一茬地回来。个个都说子爵慷慨、体面、待客周到；个个都比去时更精神。

**《蝶之乡·梦蝶》是面向 DiceFrame 的 CoC 第七版原创短冒险内容包。** 4 人桌，约 6 小时，5 章、117 个节点、7 个结局。调查、社交、环境恐怖与少量战斗并重；真正要面对的不是地城里的怪物，而是一座把“正常”演得太好的古堡。

---

## 故事

蒸汽初兴的年代，好图曼是郝曼家的领地。古堡离咩木镇两小时马车，墙外是一片没人管的野花海；银白色的蝴蝶贴着花梢飞，所以这一带被人叫作**蝶之乡**。

子爵不定期寄出邀请函，请各色人物到古堡住一周。镇上说这是体面事。车马行的马车是子爵的，餐馆给子爵夫人的弟弟留了靠墙的位子，广场上的雕像十年了还亮得不像旧漆。

你们持银蝶火漆的邀请函赴约。进镇、进堡、入席；客房、走廊、花园、地窖、三楼。每一处都有人客气地告诉你们什么可以看、什么不必看。

第一夜过去，第二夜过去。第三天凌晨，花海深处那几株最高的花仍然一动不动。

## 为什么值得跑

- **不是线性地城。** 镇子与古堡同时开放，玩家自己决定先查人、先查宅，还是先坐下来把晚饭吃完。
- **恐怖落在日常上。** 餐桌上的餐具数量、走廊里第几盏灯暗了一格、花园里被反复踩实的草皮——线索先于怪物出现。
- **七个结局，不止“打赢”。** 封印、逃离、回程、活着回来、留下、被扔出门外、把证据带出去；玩家在天台做的每一个决定都算数。
- **CoC 7e 完整判定。** 技能检定、对抗、战斗、理智损失都走规则引擎；不是让 AI 随口说“你成功了”。
- **为 AI 守秘人写了手册。** 16 条常驻守秘人手册管叙事纪律、时间、知情边界、线索矩阵与常见错误；79 条地点／人物／道具卡按需检索，不把所有底牌一次塞进上下文。

## 内容清单

| 项目 | 数量 |
| --- | --- |
| 章节 | 5 章 |
| 冒险节点 | 117 个（含 45 个决策节点） |
| 结局 | 7 个 |
| 常驻守秘人手册 | 16 条 |
| 地点／人物／道具卡 | 79 条 |
| 世界种子事实 | 39 条 |
| 地图图钉 | 21 个，三带纵向布局 |
| 地图图标与背景 | 22 个 WebP 资源 |

![三带地图](maps/backgrounds/butterfly-manor-bg.webp)

## 适合谁

- 喜欢**调查、社交、环境细节**，愿意把一顿晚饭演完的 3–4 人桌。
- 接受 AI 守秘人自由叙述，但希望检定、伤害、理智和线索状态由引擎结算的桌。
- 想体验“看似待客、实为观察”的 CoC 短篇，而不是连续踢门战斗的桌。

不适合：只想要战术战斗、要求每条线索都写在明面上、或不能接受失踪儿童／尸体／精神控制等恐怖主题的桌。

> 内容提示：失踪儿童、尸体与银化、精神控制、密闭空间、被观察感。无露骨性描写，不以血腥渲染为卖点。开团前请与同桌确认边界。

## 安装与使用

### 通过 DiceFrame 在线内容包安装

1. 打开 DiceFrame →「管理 → 扩展中心 → 内容包」。
2. 搜索「蝶之乡·梦蝶」或插件 ID `coc-butterfly-manor-mengdie`。
3. 安装后启用；在「总览 → 创建新冒险」选择世界模板 **蝶之乡·梦蝶（CoC 7e）**。

### 通过 `.dfplugin` 本地安装

从 [Releases](https://github.com/fyzh2022/diceframe-coc-butterfly-manor-mengdie/releases) 下载 `蝶之乡-梦蝶-内容包-v4.0.6.dfplugin`，在「扩展中心 → 本地安装」选择文件，启用即可。

### 源码安装

把本仓库根目录整体放入 `data/plugin-packages/coc-butterfly-manor-mengdie/`，或直接指向本目录。目录名必须与 `plugin.json` 的 `id` 一致。

### 开始跑

- 推荐 4 人；单人可跑，但社交场景会明显变窄。
- 使用包内 4 张预生成角色卡，或自建调查员；邀请函会在序章站台的「侦查·普通」后进入背包。
- 第一次游玩建议让守秘人手册常驻；不要把 79 条地点卡一次性全开。
- 地图是阅读辅助，不是限制。玩家说“去后花园”，按剧情推进，不必逼他先点图钉。

## 仓库结构

```text
.
├── plugin.json                 # DiceFrame 内容包声明
├── config.schema.json          # 启用开关
├── README.md
├── LICENSE
├── cover.jpg
├── adventures/
│   └── butterfly-manor-mengdie/
│       ├── manifest.json
│       ├── adventure.json      # 117 节点冒险图
│       └── locales/zh-CN/
├── content/
│   ├── worlds/                 # 世界模板
│   └── lorebooks/              # 守秘人手册与检索卡
└── maps/
    ├── definitions/            # 三带地图
    ├── icons/
    └── backgrounds/
```

## 版本

当前版本 **4.0.6**（2026-12-09）。这是剧情与结构审计后的稳定版：镇口路线门控、餐馆中性路线、晚宴默认回房、NPC 真名／别名统一。

版本历史见 [CHANGELOG.md](CHANGELOG.md)。之后更新只需发布新的正式 Release；DiceFrame 会在安装时解析最新 Release 并固定到对应提交。

## 兼容性

- DiceFrame 4.x，冒险格式 `diceframe:adventure-graph-v2`。
- 规则：`freeform_coc`（CoC 7e）。
- 运行时：`core:legacy` ≥ 1。
- 语言：简体中文。

## 授权与声明

- 本作品为原创 CoC 7e 同人跑团模组，采用 **CC BY-NC 4.0**：允许转载、改编与带团，须署名并注明来源，不得用于商业用途。
- 与《克苏鲁的呼唤》及其权利方无隶属关系；不使用官方规则书正文、插图或商标素材。
- 包内地图、图标、封面与文本均为本作品创作或由作者确认可分发。

作者：fyzh2022 · 插件 ID：`coc-butterfly-manor-mengdie`
