# 蝶之乡·梦蝶（CoC 7e）

[![Release](https://img.shields.io/github/v/release/fyzh2022/diceframe-coc-butterfly-manor-mengdie?style=flat-square&label=release)](https://github.com/fyzh2022/diceframe-coc-butterfly-manor-mengdie/releases)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](LICENSE)
[![DiceFrame](https://img.shields.io/badge/DiceFrame-content--pack-2f6f62?style=flat-square)](https://github.com/diceframe/diceframe)

![蝶之乡·梦蝶 封面](cover.jpg)

> 郝曼子爵寄来一张邀请函，请你们去蝶之乡做客。
>
> 八年前起，赴约的客人一茬接一茬地回来。个个都说子爵慷慨、体面、待客周到；个个都比去时更精神。

**《蝶之乡·梦蝶》是面向 DiceFrame 的 CoC 第七版原创短冒险内容包。** （包含部分ai生成，内容还不够完善正在测试）7 个结局。包含调查、社交、环境恐怖与少量战斗

---

## 故事


蒸汽的轰鸣已经席卷世界，只有好图曼那片野花海没被工业碰过，银白色的蝴蝶贴着花梢飞，所以这一带被人叫作**蝶之乡**。
美丽的景色吸引了不少的游客，而作为此地的主人郝曼子爵常常分发邀请函邀请客人前来做客，
持银蝶火漆邀请函赴约的客人一茬接一茬地前往，每个过去的客人都对那里赞不绝口，
直到今天，
你也收到了邀请。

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
