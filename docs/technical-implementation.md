# MoneyPrinterTurbo 技术实现文档

## 1. 视频文案生成规则

### 1.1 生成流程

文案生成入口：`app/services/llm.py` → `generate_script()`

流程：
1. 如果用户传入了 `video_script`，直接跳过 LLM，使用用户提供的文案
2. 否则调用 LLM 生成，最多重试 5 次

### 1.2 Prompt 规则（8条约束）

```
Role: Video Script Generator

1. 按指定段落数返回纯字符串
2. 不得引用 prompt 本身
3. 开门见山，不要"欢迎来到本视频"之类的废话
4. 不能有任何 markdown 或标题格式
5. 只返回原始内容
6. 不加"旁白"、"解说"等角色标注
7. 不提及 prompt 或脚本本身，也不说段落数量
8. 用视频主题相同的语言回复（可通过 language 参数强制指定）
```

### 1.3 输入参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `video_subject` | 视频主题 | 必填 |
| `paragraph_number` | 段落数 | 1 |
| `language` | 强制指定语言 | 自动检测 |

### 1.4 后处理

生成后对文案做清理：
- 去掉 `*`、`#` 等 markdown 符号
- 去掉 `[...]`、`(...)` 格式
- 按 `\n\n` 分段

### 1.5 文案长度控制

- 没有硬性字数限制
- 通过 `paragraph_number` 控制段落数（每段约 30~60 秒）
- LLM 的 `max_output_tokens` 是软上限（Gemini 为 2048，其他 provider 默认值不同）
- 手动传入 `video_script` 则完全无限制

### 1.6 搜索关键词生成

文案生成后，调用 `generate_terms()` 生成 5 个英文搜索词，用于后续素材搜索：
- 每个词 1~3 个单词
- 必须包含视频主题
- 强制英文输出（不接受中文）
- 返回 JSON 数组格式

---

## 2. 视频素材搜索与选取规则

### 2.1 搜索规则

入口：`app/services/material.py` → `download_videos()`

支持两个素材源（`video_source` 参数）：

| 素材源 | 每词返回数量 | 分辨率匹配规则 |
|--------|------------|--------------|
| `pexels`（默认） | 最多 20 条 | 宽高精确匹配目标分辨率 |
| `pixabay` | 最多 50 条 | 宽度 >= 目标宽度即可 |

过滤条件：视频时长必须 >= `video_clip_duration`（默认 5 秒），否则丢弃。

跨关键词去重：同一 URL 只保留一次。

### 2.2 选取规则（按需下载）

搜到的视频不全部下载，按以下策略停止：

1. 若 `video_concat_mode = random`，先随机打乱候选列表
2. 逐个下载，每下载一个累加 `min(max_clip_duration, 视频时长)` 到 `total_duration`
3. 一旦 `total_duration > audio_duration`，立即停止

**下载数量由音频时长决定，够用就停。**

### 2.3 缓存机制

- 下载的视频以 URL 的 MD5 哈希命名，存于 `storage/cache_videos/`
- 同一视频下次直接复用，不重复下载
- 存储位置可通过 `material_directory` 配置：设为 `"task"` 则存到当前任务目录

---

## 3. 视频拼接合成逻辑

整个合成分两步：`combine_videos` → `generate_video`，入口在 `app/services/video.py`。

### 3.1 第一步：combine_videos（素材拼接）

1. 将所有素材按 `max_clip_duration`（默认 5 秒）切片
2. 根据 `video_concat_mode` 决定顺序：
   - `sequential`：按原顺序，每个视频只取第一段
   - `random`：打乱所有切片顺序
3. 逐片处理，直到总时长 >= 音频时长
4. 分辨率不匹配时：等比缩放 + 黑边填充（letterbox）
5. 素材不足时：循环复用已有片段补足
6. 最终用 ffmpeg concat demuxer 拼接所有临时片段，清理临时文件

**支持的转场效果**（`video_transition_mode`）：

| 值 | 效果 |
|----|------|
| `none` | 无转场 |
| `FadeIn` | 淡入 |
| `FadeOut` | 淡出 |
| `SlideIn` | 滑入（随机方向） |
| `SlideOut` | 滑出（随机方向） |
| `Shuffle` | 随机混合以上效果 |

### 3.2 第二步：generate_video（最终合成）

1. 加载拼接好的视频（去掉原音轨）
2. 加载 TTS 音频，应用 `voice_volume` 音量参数
3. 若开启字幕：读取 `.srt` 文件，用 MoviePy TextClip 渲染（支持字体、颜色、描边、背景色、位置）
4. 若配置了 BGM：混入背景音乐（支持音量、淡出、循环）
5. 合并视频 + 音频 + 字幕，输出最终 mp4

### 3.3 视频总时长控制

没有直接的"总时长"参数，时长由音频决定，间接控制方式：

| 方式 | 说明 |
|------|------|
| `video_script` 字数 | 文案越长，TTS 音频越长 |
| `voice_rate` | 语速，默认 1.0，调大则音频变短 |
| `paragraph_number` | 段落数，每段约 30~60 秒 |
| `custom_audio_file` | 直接指定音频，视频时长 = 音频时长 |

---

## 4. 完整任务流程

入口：`app/services/task.py` → `start()`

```
1. 生成文案 (generate_script)         进度 5% → 10%
2. 生成搜索关键词 (generate_terms)     进度 10% → 20%
3. TTS 生成音频 (generate_audio)       进度 20% → 30%
4. 生成字幕 (generate_subtitle)        进度 30% → 40%
5. 下载视频素材 (get_video_materials)  进度 40% → 50%
6. 拼接合成视频 (generate_final_videos) 进度 50% → 100%
7. 可选：自动发布到 TikTok/Instagram
```

每个步骤都支持通过 `stop_at` 参数提前终止，返回中间结果：
`script` → `terms` → `audio` → `subtitle` → `materials` → `video`

---

## 5. 支持的 LLM Provider

| Provider | 配置键 |
|----------|--------|
| openai | `openai_api_key` |
| azure | `azure_api_key` |
| moonshot | `moonshot_api_key` |
| gemini | `gemini_api_key` |
| deepseek | `deepseek_api_key` |
| ollama | 本地，无需 key |
| qwen | `qwen_api_key` |
| minimax | `minimax_api_key` |
| ernie | `ernie_api_key` |
| cloudflare | `cloudflare_api_key` |
| oneapi | `oneapi_api_key` |
| modelscope | `modelscope_api_key` |
| pollinations | 无需 key |
| g4f | 无需 key |

支持多 API Key 轮转（配置为数组时自动轮询）。


---

## 6. 架构设计

### 6.1 FastAPI 后端 + Streamlit 前端

项目采用双入口架构，两者共用同一套 `app/services/` 业务逻辑：

| 入口 | 端口 | 说明 |
|------|------|------|
| `main.py` → FastAPI | 8080 | REST API，供开发者集成和自动化调用 |
| `webui/Main.py` → Streamlit | 8501 | 可视化界面，供普通用户操作 |

好处：
- 解耦：API 和 UI 完全独立，互不影响
- Streamlit 纯 Python 写 UI，零前端成本，适合 AI 工具快速出界面
- FastAPI 访问 `/docs` 自动生成 Swagger 交互文档
- docker-compose 中 `webui` 和 `api` 是两个独立 service，可按需单独启动

### 6.2 引入 Docker 的好处

项目依赖较重（ffmpeg、imagemagick、多个 Python 包），Docker 解决了：

- 环境一致性：固定 Python 3.11、ffmpeg、imagemagick 版本，跨平台结果一致
- 依赖隔离：不污染宿主机，卸载直接删容器
- 一键启动：`docker-compose up` 同时拉起 webui + api
- Volume 挂载：`config.toml` 和 `storage/` 挂载到宿主机，重建容器不丢数据
- GPU 支持：独立的 `Dockerfile.gpu` 和 `docker-compose.gpu.yml`，支持显卡加速 Whisper
- 国内镜像加速：Dockerfile 内置阿里云/清华镜像源重试逻辑

---

## 7. 技术栈总览

| 技术 | 用途 |
|------|------|
| FastAPI | 后端 REST API 框架 |
| Streamlit | 前端可视化界面 |
| Uvicorn | FastAPI 的 ASGI 服务器 |
| MoviePy | 视频剪辑、字幕渲染、音频合成 |
| ffmpeg | 底层视频拼接（concat demuxer），比 MoviePy 更快更省内存 |
| ImageMagick | MoviePy 渲染字幕时的底层依赖 |
| Edge TTS | 微软免费 TTS，生成语音音频 |
| Azure TTS v1/v2 | 更高质量的语音合成 |
| SiliconFlow / Gemini TTS | 可选第三方 TTS 服务 |
| faster-whisper | 本地语音转字幕（Whisper 高性能版） |
| Pexels / Pixabay API | 在线素材库搜索和下载 |
| Redis | 可选任务状态存储（默认内存，生产可切 Redis） |
| Pydantic | 请求参数校验和数据模型 |
| TOML | 配置文件格式（config.toml） |
| Loguru | 结构化日志 |
| uv / pyproject.toml | 现代 Python 包管理 |
| Docker / docker-compose | 容器化部署，含 GPU 版本支持 |
