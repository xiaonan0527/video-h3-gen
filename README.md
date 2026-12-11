# MiniMax H3 视频生成 Skill

面向 AI 编码助手（Claude Code、Codex 等）的一键电影级视频生成与运镜优化技能，通过 Nange AI 平台提供 MiniMax H3 官方全系列模型支持。

---

## 特性亮点

- **全系列五套模型支持**：
  - `MiniMax-H3`：旗舰高清。分辨率 2K（默认）或 768P，时长 4–15 秒，默认 5 秒。支持首尾帧、参考图、参考视频和参考音频。
  - `MiniMax-H3-Lite`：草稿试拍。分辨率 768P（默认）或 480P，时长 4–15 秒。尾帧必须搭配首帧。没有首帧时不能传 `adaptive` 或 `auto`。
  - `MiniMax-H3-Max`：480P、768P（默认）、1080P，时长 5–15 秒。1080P 不能传 watermark。
  - `MiniMax-H3-Regeneration`：把本账号 MiniMax-H3 的 768P 成功任务升到 2K。只传 `source_task_id`。
  - `MiniMax-H3-Context-IR`：只优化分镜和运镜提示词，不生成视频。纯文本画幅默认 16:9，不能传 `adaptive`。
- **独家智能运镜联动 (`--enhance-prompt`)**：一键先调用 Context-IR 扩写镜头语言，再提交生成视频。
- **零依赖单脚本**：纯原生 Node.js 实现，无外部 npm 依赖，开箱即用。
- **断点与重试支持**：支持 `--task-id` 查询并补下已有视频，无需重复扣费生成。

---

## 一键安装

将以下内容发送给你的 AI 编码助手：

```
帮我安装 https://github.com/xiaonan0527/video-h3-gen/blob/main/README.md 这个 skill，并生成一个测试视频
```

或者手动克隆到技能目录：

```bash
git clone https://github.com/xiaonan0527/video-h3-gen.git video-h3
```

---

## 配置说明

使用前需配置 API Key。配置完全独立隔离，不会影响已有的 GPT-Image 或 Suno 密钥。

**方式 A：环境变量（推荐）**
```bash
export NANGE_VIDEO_API_KEY="your-api-key-here"
```

**方式 B：专属配置文件**
```bash
# macOS / Linux:
mkdir -p ~/.nange-ai && echo '{"api_key":"your-api-key-here"}' > ~/.nange-ai/video-config.json

# Windows PowerShell:
mkdir -Force "$env:USERPROFILE\.nange-ai" | Out-Null; '{"api_key":"your-api-key-here"}' | Set-Content "$env:USERPROFILE\.nange-ai\video-config.json"
```

> 前往 [API Keys 管理页面](https://api.nange-ai.com/keys) 创建专属密钥（**分组请选择 Video 分组**）。

---

## 快速使用

### 1. 经典文生视频（默认 MiniMax-H3 旗舰 2K）

```bash
node scripts/generate.js \
  --prompt "An astronaut walking in a neon cyberpunk city at night, cinematic 8k, rainy street reflections" \
  --resolution 2k \
  --duration 5 \
  --aspect-ratio 16:9 \
  --out ./cyberpunk.mp4
```

### 2. 首尾帧插值生视频

```bash
# 支持直接传入本地文件路径（自动上传并在 24 小时后自动删除）：
node scripts/generate.js \
  --prompt "A warrior drawing a sword smoothly, cinematic movement" \
  --first-frame "./start.jpg" \
  --last-frame "./end.jpg" \
  --duration 5 \
  --out ./warrior.mp4
```

### 3. 智能分镜扩写 + 视频生成联动

```bash
node scripts/generate.js \
  --prompt "雨夜古镇石桥上的独行剑客" \
  --enhance-prompt \
  --duration 10 \
  --out ./swordsman.mp4
```

### 4. 升级 768P 视频为 2K 超清

```bash
node scripts/generate.js \
  --model MiniMax-H3-Regeneration \
  --source-task-id "vid_task_1727142000_abc123" \
  --out ./swordsman_2k.mp4
```

### 5. 纯运镜分镜优化（仅优化文本提示词）

```bash
node scripts/generate.js \
  --model MiniMax-H3-Context-IR \
  --prompt "赛车穿过山谷隧道" \
  --out ./enhanced_prompt.txt
```

### 6. 任务断点重新下载

```bash
node scripts/generate.js \
  --task-id "vid_task_1727142000_abc123" \
  --out ./downloaded.mp4
```

---

## CLI 参数一览

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `--prompt` | 除 Regeneration 外必填 | 视频场景描述，或 Context-IR 待优化文本。最长 7000 字符 |
| `--model` | `MiniMax-H3` | `MiniMax-H3`、`MiniMax-H3-Lite`、`MiniMax-H3-Max`、`MiniMax-H3-Regeneration`、`MiniMax-H3-Context-IR`。1080P 自动选 Max，480P 自动选 Lite |
| `--resolution`| H3 为 `2k`，Lite / Max 为 `768p` | H3：`2k`、`768p`。Lite：`768p`、`480p`。Max：`768p`、`480p`、`1080p` |
| `--duration` | `5` | H3 / Lite 为 4–15 秒，Max 为 5–15 秒 |
| `--aspect-ratio`| 不传 | `16:9`、`9:16`、`1:1`、`4:3`、`3:4`、`21:9`。不传则不写入请求 |
| `--first-frame`| - | 首帧图。本地图片会上传为 24 小时临时链接 |
| `--last-frame` | - | 尾帧图。Lite 使用尾帧时必须同时提供首帧 |
| `--image` | - | 参考图，可多次传递，提交为 `image_urls` |
| `--ref-video` | - | 参考视频，可多次传递，提交为 `video_urls`。H3、Lite、Max 都支持 |
| `--ref-audio` | - | 参考音频，可多次传递，提交为 `audio_urls`。不要只传音频 |
| `--source-task-id`| - | Regeneration 必传。来源必须是本账号 MiniMax-H3 的 768P 成功任务 |
| `--watermark` | 不传（关闭） | 只有显式传入才提交。Max 的 1080P 不能传这个字段 |
| `--enhance-prompt`| `false`| 开启后先调用 Context-IR 扩写分镜与运镜，再生成视频 |
| `--task-id` | - | 已有任务 ID，跳过生成直接查询并下载 |
| `--out` | `./output.mp4` | 输出文件路径 |
| `--poll-interval`| `5` | 轮询状态间隔秒数 |

### 素材格式与规范说明

- **提交方式**：图片、视频、音频使用 `http://`、`https://` 或 `asset://` 链接。本工具不发送 Base64；本地图片会先上传成 24 小时临时链接。
- **本地图片**：支持 JPG、PNG、WebP、GIF、BMP，单张不超过 20MB。临时链接到期后自动删除。
- **配置方式**：
  - 在 `~/.nange-ai/video-config.json` 中配置您的 API Key 即可使用：
    ```json
    {
      "api_key": "YOUR_API_KEY"
    }
    ```

---

## 计费与规则说明

- 提交任务时**不扣费**；
- 只有任务生成成功并返回后才扣费，失败或中断**绝不扣费**；
- 任务完成后视频链接具备安全鉴权与断点续传支持。

## 开源协议

MIT
