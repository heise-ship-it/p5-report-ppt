# 怪盗漫画风小组汇报 PPT Skill

一款用于自动制作校园小组作业、课题答辩与项目成果展示 PPT 的 AI Skill，将红黑白灰漫画版式、倾斜卡片与强对比章节节奏相结合。

## 核心功能

- 自动生成汇报 PPT 大纲和文案
- 红黑白灰漫画风视觉设计
- 章节分隔与倾斜卡片网格排版
- 支持课题介绍、成员分工、研究内容、结果展示
- 支持可编辑 PPTX 输出
- 自动检查排版及文字遮挡

## 安装方法

前往 [Releases](../../releases) 页面下载可编辑母版 `p5-report-ppt.pptx`；将 `p5-report-slides` 文件夹整体导入支持 Skills 功能的 AI 助手即可使用。

> 说明：可编辑母版含内嵌视频与展示字体，体积较大（约 120 MB），因此放在 Releases 附件中分发，不进入仓库源码。

## 目录结构

```
p5-report-slides-skill/
├── README.md
└── p5-report-slides/
    ├── SKILL.md                       # 技能入口：触发条件、生成规则与校验要求
    ├── agents/openai.yaml             # 展示名、默认提示词与图标配置
    ├── assets/
    │   ├── icon.svg                   # 技能图标
    │   └── reference.pptx              # 12 页 16:9 可编辑参考母版（本地留存，Release 分发）
    └── references/
        └── design-playbook.md         # 配色、字体、逐页蓝图与内容适配规则
```

## 使用示例

使用本 Skill，帮我制作一份 12 页的小组汇报 PPT，包含课题介绍、成员分工、研究内容和结果展示。

## 当前版本

V1.0.0
