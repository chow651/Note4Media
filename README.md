<div align="center">

# 🎬 Note4Media

**音视频 → 结构化笔记。任何视频链接、播客链接、本地音视频文件，一键生成思维导图 + 章节摘要 + 核心观点。推荐配合 Obsidian、Notion 等笔记软件使用。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

[快速开始](#-快速开始) • [支持平台](#-支持的平台) • [使用示例](#-使用示例) • [常见问题](#-常见问题)

</div>

---

## ✨ 这是什么？

一个 AI agent skill，用自然语言把任何音视频变成结构化笔记。

```
你说：帮我生成这个视频的笔记 https://www.youtube.com/watch?v=xxx

AI ：✓ 下载视频
    ✓ faster-whisper 转录为文字
    ✓ 提取关键帧
    ✓ 生成结构化笔记 → 思维导图 + 章节摘要 + 核心观点表
    → 笔记写入你的 Obsidian vault，自动融入知识体系
```

**核心能力**：yt-dlp 下载 → ffmpeg 处理 → faster-whisper 转录 → LLM 生成笔记。全程本地运行，不依赖云端 API。

---

## ⚡ 快速开始

### 使用前需要

1. Python >= 3.8（含 pip）
2. ffmpeg / ffprobe
3. faster-whisper（`pip install faster-whisper`）
4. yt-dlp（`pip install yt-dlp`）

### 安装

```bash
git clone https://github.com/chow651/Note4Media ~/.claude/skills/notes-for-media
```

安装后无需额外配置。**首次运行时自动进入交互式配置向导**（约 1 分钟），后续直接使用。

### 第一次用

在 Claude Code 中说：

```
帮我生成这个视频的笔记：https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

首次运行会自动检测环境、引导配置。技能会下载视频、转录文字、生成结构化笔记。

---

## 🎯 支持的内容类型

| 类型 | 识别方式 | 处理方式 |
|------|----------|----------|
| 🎥 视频讲座 | 单人讲解 | 转录 + 关键帧 + 章节笔记 |
| 🎤 播客/访谈 | 纯音频、两人对话、播客平台域名 | 转录 + 对话笔记 |
| 👥 多人讨论 | 三个及以上说话人 | 转录 + 关键帧 + 章节笔记 |
| 📁 本地文件 | m4a/mp3/mp4/mkv 等 | 根据内容自动判断 |

---

## 🌐 支持的平台

URL 输入基于 yt-dlp（1000+ 平台）。常用平台：

| 视频 | 播客 | 其他 |
|------|------|------|
| YouTube、Bilibili、Vimeo | 小宇宙 FM、Apple Podcasts | Archive.org |
| TikTok、Twitter/X、Twitch | Spotify、SoundCloud | Reddit、Facebook |
| 抖音、西瓜视频、爱奇艺/优酷/腾讯 | | Instagram |

完整列表见 [yt-dlp 支持站点](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)。

> 部分平台（如抖音）需要额外工具，详见 `docs/platforms/`。核心不捆绑这些依赖。

---

## 💡 使用示例

### 场景 1：YouTube 讲座 → 笔记

```
你：帮我把这个视频生成笔记 https://www.youtube.com/watch?v=xxx

AI 自动执行：
  ✓ 下载视频 + 提取元数据
  ✓ faster-whisper 转录为 SRT
  ✓ 提取 12 帧关键帧
  ✓ 按章节结构化 → 思维导图 → 核心观点表

✅ 产出：notes/output/视频标题.md + assets/（关键帧图片）
```

### 场景 2：播客 → 对话笔记

```
你：帮我转录这期播客 https://xiaoyuzhoufm.com/episode/xxx

AI 自动执行：
  ✓ 下载音频
  ✓ 转录 + 专有名词校验（自动搜索验证人名、公司名）
  ✓ 以提问者问题为骨架，回答者叙述为主体生成笔记

✅ 产出：notes/output/播客标题.md
```

### 场景 3：本地录音 → 笔记

```
你：帮我转录这个音频 ./meeting.m4a 用 large-v3 模型

AI 自动执行：
  ✓ 检测为纯音频 → podcast 类型
  ✓ ffmpeg 转码 → faster-whisper large-v3 转录
  ✓ 生成结构化笔记

✅ 产出：notes/output/meeting.md
```

---

## 🏗️ 处理流水线

```
输入 URL / 本地文件
     │
     ▼
  setup（首次配置，持久化到 ~/.notes-for-media/config.json）
     │
     ▼
  preflight（检测 ffmpeg / faster-whisper / yt-dlp，缺则自动安装）
     │
     ▼
  download / local-input（下载视频 / 读取本地文件 + 提取元数据）
     │
     ▼
  transcribe（ffmpeg 提取音频 → faster-whisper 转录 SRT → 专有名词校验）
     │
     ▼
  keyframes（讲座/视频类提取关键帧，播客/访谈类跳过）
     │
     ▼
  note（LLM 生成结构化笔记：思维导图 + 章节 + 核心观点表）
     │
     ▼
  cleanup（清理临时文件）
     │
     ▼
  ✅ notes/output/<标题>.md
```

---

## 📂 项目结构

```
Note4Media/
├── SKILL.md
├── README.md
├── scripts/
│   └── transcribe.py       # faster-whisper 转录脚本
├── steps/
│   ├── setup.md            # 首次配置向导
│   ├── preflight.md        # 依赖检测与自动安装
│   ├── download.md         # URL 下载（含 cookies 自动重试）
│   ├── local-input.md      # 本地文件处理
│   ├── transcribe.md       # 音频转录 + 专有名词校验
│   ├── keyframes.md        # 关键帧提取
│   ├── note-podcast.md     # 播客/访谈笔记模板
│   ├── note-lecture.md     # 讲座/视频笔记模板
│   └── cleanup.md          # 临时文件清理
└── docs/
    └── platforms/          # 平台适配文档（按需加载）
        └── douyin.md       # 抖音反爬适配方案
```

---

## ❓ 常见问题

<details>
<summary><b>Q: 转录一个视频要多久？</b></summary>

约为视频时长的 0.3-0.5 倍（有 GPU 时）。一个 15 分钟视频约 5-8 分钟完成转录和笔记生成。CPU 环境下会慢一些。
</details>

<details>
<summary><b>Q: 支持什么语言？</b></summary>

faster-whisper 支持多语言，中文（zh）和英文（en）效果最好。首次配置时可选择。对中文内容会自动校验专有名词（人名、公司名、书名）。
</details>

<details>
<summary><b>Q: localhost 没有 GPU 能跑吗？</b></summary>

能。faster-whisper 支持 CPU 推理，选择 tiny 或 small 模型即可，转录速度约为视频时长的 1-2 倍。
</details>

<details>
<summary><b>Q: 能和 Obsidian 配合吗？</b></summary>

可以。首次配置时将输出目录设为你 Obsidian vault 内的路径，笔记会直接生成在 vault 里，Obsidian 的 wikilink 和 backlinks 正常可用。
</details>

<details>
<summary><b>Q: 安装 ffmpeg 失败怎么办？</b></summary>

skill 会自动尝试多种安装方式（winget → scoop → choco）。如果全部失败，手动从 https://www.gyan.dev/ffmpeg/builds/ 下载解压后加入 PATH 即可。
</details>

---

## 平台兼容性

Windows（PowerShell / Git Bash）· macOS · Linux

Windows 上 `pip install faster-whisper` 可能需要 Visual C++ Build Tools。安装工具后建议新开终端刷新 PATH。

---

## License

MIT

---

<div align="center">

**如果觉得有用，请给个 ⭐ Star！**

</div>
