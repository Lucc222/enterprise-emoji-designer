# Enterprise Emoji Designer

Design and package enterprise mascot emoji sticker sets for Feishu/Lark.

## Skill

`enterprise-emoji-designer` helps an agent turn a company mascot or character image into a complete enterprise emoji sticker set.

It guides the workflow from emoji list planning and style confirmation to batch generation, Feishu/Lark specification processing, copywriting, QA, and final package delivery.

Use this skill when users ask for:

- 企业表情包设计
- 表情贴图设计
- 企业吉祥物表情包
- 飞书企业表情素材包
- 基于角色图片生成一套表情包

## Install

Send this link to your agent:

```text
https://raw.githubusercontent.com/Lucc222/enterprise-emoji-designer/main/enterprise-emoji-designer/SKILL.md
```

Full package download:

```text
https://github.com/Lucc222/enterprise-emoji-designer/raw/main/enterprise-emoji-designer.zip
```

## Usage

Example prompts:

```text
使用 enterprise-emoji-designer，基于这张吉祥物图片设计一套飞书企业表情包。
```

```text
帮我做一套 18 张企业风和治愈风混合的表情贴图，并整理成符合飞书上传规范的素材包。
```

```text
根据这个角色形象，先生成 3 张表情包预览图，确认风格后再继续完整套图。
```

## Package Contents

```text
enterprise-emoji-designer/
├── SKILL.md
├── references/
│   ├── design_principles.md
│   ├── emoji_templates.md
│   └── feishu_spec.md
└── scripts/
    └── process_emoji_package.py
```

## Notes

- The workflow requires user confirmation at each major stage.
- The mascot or character features are analyzed per task and should not be stored as long-term memory.
- The included script helps process generated images into Feishu/Lark upload-ready dimensions and file formats.
