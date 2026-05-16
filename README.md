# notes-for-media

AI agent skill — 从视频/音频 URL 或本地文件自动生成结构化笔记。默认用于 Claude Code，其他 agent 平台可自行适配 steps/ 脚本。

## 使用前需要

1. Python >= 3.8（含 pip）
2. ffmpeg / ffprobe
3. faster-whisper（`pip install faster-whisper`）
4. yt-dlp（`pip install yt-dlp`）

## 快速开始

在 Claude Code 中说：

```
帮我生成这个视频的笔记：https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

首次运行会自动完成配置和环境检测（约 1 分钟）。skill 会下载视频、转录、生成结构化笔记。

## 功能

- 从 URL 或本地文件自动提取音视频
- 语音转录（faster-whisper）+ 专有名词校验
- 关键帧提取（讲座/视频类）
- LLM 生成结构化笔记（思维导图、章节、核心观点表）
- 支持三种输出格式：markdown-embedded、markdown-external、html

## 支持的平台

URL 输入基于 yt-dlp，支持 1000+ 个平台。以下是常用平台分类：

### 视频平台

| 平台 | 示例链接 | 说明 |
|------|----------|------|
| YouTube | `youtube.com/watch?v=xxx` | 支持播放列表、频道 |
| Bilibili | `bilibili.com/video/BVxxx` | 部分内容需登录（自动使用浏览器 cookies） |
| Vimeo | `vimeo.com/xxx` | |
| TikTok | `tiktok.com/@user/video/xxx` | |
| Twitter/X | `x.com/user/status/xxx` | 视频推文 |
| Twitch | `twitch.tv/videos/xxx` | 直播回放 |
| 抖音 | `douyin.com/video/xxx` | |
| 西瓜视频 | `ixigua.com/xxx` | |
| 爱奇艺/优酷/腾讯视频 | 各平台链接 | 公开内容 |

### 播客平台

| 平台 | 示例链接 | 说明 |
|------|----------|------|
| 小宇宙 FM | `xiaoyuzhoufm.com/episode/xxx` | 中文播客首选 |
| Apple Podcasts | `podcasts.apple.com/xxx` | |
| Spotify | `open.spotify.com/episode/xxx` | 音频部分 |
| SoundCloud | `soundcloud.com/xxx` | |

### 其他

| 平台 | 示例链接 | 说明 |
|------|----------|------|
| Archive.org | `archive.org/details/xxx` | 公开音视频 |
| Reddit | `reddit.com/r/xxx/comments/xxx` | 视频帖子 |
| Facebook | `facebook.com/watch/xxx` | 公开视频 |
| Instagram | `instagram.com/reel/xxx` | 公开 Reels |

**实际上，任何 yt-dlp 支持的链接都可以直接使用。** 完整平台列表见 [yt-dlp 支持站点](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)。

### 本地文件

支持所有 ffmpeg 可解码的音视频格式：mp4、mkv、avi、mov、webm、mp3、m4a、wav、flac、ogg 等。

### 需要额外处理的平台

部分平台有反爬机制，yt-dlp 无法直接使用，需要额外工具。这些平台的适配方案在 `docs/platforms/` 目录下：

| 平台 | 问题 | 需要额外安装 | 详见 |
|------|------|-------------|------|
| 抖音 | API 签名 + cookies 加密 | playwright, curl_cffi | `docs/platforms/douyin.md` |

skill 核心不包含这些重量级依赖。遇到对应平台时，agent 会加载对应文档并提示用户自行安装。这是有意为之的设计——保持核心轻量，按需扩展。

## 安装

将 `notes-for-media-skill/` 目录复制到你的 agent skills 目录：

```bash
# Claude Code
cp -r notes-for-media-skill ~/.claude/skills/notes-for-media

# 或通过 skill 管理工具安装
```

安装后无需额外配置，首次使用时会自动引导。

## 首次使用体验

**首次运行 skill 时，会自动进入交互式配置向导**，不会直接报错。整个过程大约 1 分钟。

（以下为 AI agent 与你的对话过程，在聊天中自然回复即可。）

```
━━ notes-for-media 首次配置 ━━

正在检测环境...
✓ ffmpeg 已安装 (v8.1.1)
✓ faster-whisper 已安装
✓ yt-dlp 已安装

━━ 笔记输出目录 ━━
笔记文件（.md / .html）保存到哪里？
  [1] ./notes/output（默认）
  [2] 自定义路径
  请选择 [1/2]: 1

━━ 转录设置 ━━
主要转录语言：
  [1] 中文 (zh)（默认）
  [2] 英文 (en)
  [3] 日文 (ja)
  [4] 其他
  请选择 [1/2/3/4]: 1

转录模型：
  [1] tiny   — 最快速，准确率较低
  [2] small  — 均衡（默认），中文推荐
  [3] medium — 更高准确率，速度较慢
  [4] large-v3 — 最高准确率，需 GPU
  请选择 [1/2/3/4]: 2

━━ 配置确认 ━━
  笔记输出目录：./notes/output
  转录语言：中文 (zh)
  转录模型：small
  输出格式：markdown-external

  配置将保存到：~/.notes-for-media/config.json
  确认？[Y/n]: Y

✓ 配置完成！
```

**后续运行直接读取配置文件，不再询问。** 如果需要修改，可以说"重新配置 notes-for-media"或手动编辑配置文件。

## 缺失依赖处理

如果检测到必需工具未安装，**skill 会尝试自动安装**，而不是直接报错：

```
正在检测环境...
✗ ffmpeg 未安装

正在尝试自动安装...
  → 尝试 winget... 失败
  → 尝试 scoop... 失败
  → 尝试 choco... 成功 ✓

✓ ffmpeg 已安装 (v8.1.1)
```

如果自动安装全部失败，会给出清晰的手动安装指引，而不是裸报错：

```
✗ ffmpeg 自动安装失败

请手动安装 ffmpeg：
  Windows: 从 https://www.gyan.dev/ffmpeg/builds/ 下载，
           解压后将 bin/ 目录添加到系统 PATH
  macOS:   brew install ffmpeg
  Linux:   sudo apt install ffmpeg

安装完成后重新运行即可。
```

可选工具（如 websearch）缺失时只提示不影响运行：

```
⚠ websearch 不可用（可选）
  专有名词校验将由 AI 直接判断，准确率略低。
  不影响核心功能。
```

## 配置

### 配置文件

```
~/.notes-for-media/config.json
```

Windows 路径：`%USERPROFILE%\.notes-for-media\config.json`

### 配置项

| 配置项 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `output_dir` | 是 | `./notes/output` | 笔记输出目录 |
| `assets_dir` | 否 | `{output_dir}/assets` | 关键帧图片目录 |
| `temp_dir` | 否 | 系统临时目录 | 临时工作目录 |
| `whisper_model` | 否 | `small` | Whisper 模型（tiny/small/medium/large-v3） |
| `whisper_language` | 否 | `zh` | 转录语言代码 |
| `default_format` | 否 | `markdown-external` | 默认输出格式 |

### 配置优先级

从高到低：

1. **对话中临时指定**（如"用 large-v3 模型转录"、"输出到 ./test/"）
2. **环境变量**（`NOTES_OUTPUT_DIR`、`NOTES_WHISPER_MODEL`、`NOTES_WHISPER_LANGUAGE`）
3. **配置文件**（`~/.notes-for-media/config.json`）
4. **内置默认值**

### 配置文件示例

```json
{
  "version": 1,
  "output_dir": "D:/MyNotes/clips",
  "assets_dir": "D:/MyNotes/clips/assets",
  "temp_dir": "/tmp/video_notes",
  "whisper_model": "small",
  "whisper_language": "zh",
  "default_format": "markdown-external",
  "created_at": "2026-05-13T12:00:00Z",
  "updated_at": "2026-05-13T12:00:00Z"
}
```

## 使用

```
# URL 输入
请帮我把这个视频生成笔记：https://www.youtube.com/watch?v=xxx

# 本地文件
帮我转录这个音频：./meeting.m4a

# 指定参数（临时覆盖配置）
用 large-v3 模型转录这个视频：./lecture.mp4
把笔记输出到 ./test/ 目录：https://www.bilibili.com/video/BVxxx
```

## 流水线

```
输入 → setup（首次配置）→ preflight（依赖检测）→ download/local-input → transcribe → keyframes → note → cleanup
```

按内容类型自动选择路径：

| 类型 | 来源特征 | 流水线 |
|------|----------|--------|
| podcast | 纯音频、播客平台 | 转录 → 笔记 |
| interview | 两人对话 | 转录 → 笔记 |
| solo-lecture | 单人讲解 | 转录 → 关键帧 → 笔记 |
| roundtable | 多人讨论 | 转录 → 关键帧 → 笔记 |

## 依赖

### 必需

| 工具 | 用途 | 安装 |
|------|------|------|
| Python >= 3.8（含 pip） | 运行环境 | |
| ffmpeg / ffprobe | 音视频处理 | `winget install FFmpeg.FFmpeg` / `brew install ffmpeg` / `apt install ffmpeg` |
| faster-whisper | 语音转文字 | `pip install faster-whisper` |
| yt-dlp | URL 下载 | `pip install yt-dlp` |

### 可选

| 工具 | 用途 | 说明 |
|------|------|------|
| agent websearch | 专有名词校验 | agent 平台内置能力，缺失时降级为 LLM 判断 |

skill 内置 preflight 步骤，执行时自动检测依赖并尝试安装缺失项。

## 输出示例

```markdown
---
title: "视频标题"
source: https://...
author: 频道名
duration: 15:30
created: 2026-05-13
tags: [视频笔记, AI]
type: clip
format: external
---

## 思维导图
...

## 正文
### 第一章
> **⏱ 00:00 - 03:20**
内容...

## 核心观点一览
| # | 观点 | 论据 |
|---|------|------|
| 1 | ... | ... |
```

## 目录结构

```
notes-for-media-skill/
├── SKILL.md              # 主路由文件
├── README.md             # 本文件
├── LICENSE               # MIT License
├── scripts/
│   └── transcribe.py     # faster-whisper 转录脚本
├── steps/
│   ├── setup.md          # 首次配置向导
│   ├── preflight.md      # 依赖检测与自动安装
│   ├── download.md       # URL 下载与元数据提取
│   ├── local-input.md    # 本地文件处理
│   ├── transcribe.md     # 音频转录 + 专有名词校验
│   ├── keyframes.md      # 关键帧提取
│   ├── note-podcast.md   # 播客/访谈笔记模板
│   ├── note-lecture.md   # 讲座/视频笔记模板
│   └── cleanup.md        # 临时文件清理
└── docs/
    └── platforms/        # 平台适配文档（按需加载，不捆绑依赖）
        └── douyin.md     # 抖音反爬适配方案
```

## 平台兼容性

- Windows（PowerShell / Git Bash）
- macOS
- Linux

Windows 上 `pip install faster-whisper` 可能需要 Visual C++ Build Tools。安装工具后建议新开终端刷新 PATH。

## License

MIT
