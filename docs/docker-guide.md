# Docker 部署指南

## 基本概念

### Dockerfile、镜像、容器的关系

- **Dockerfile**（几KB）：构建镜像的"菜谱"，纯文本指令文件
- **Docker 镜像**（几GB）：执行 Dockerfile 后生成的产物，包含完整运行环境
- **容器**：镜像运行起来的实例

类比：Dockerfile 是建筑图纸，镜像是按图纸盖好的房子，容器是住进去的人。

### Dockerfile vs docker-compose.yml

- **Dockerfile**：负责"造"，定义单个镜像怎么构建
- **docker-compose.yml**：负责"跑"，定义多个容器怎么组合运行

本项目用同一个 Dockerfile 构建镜像，但通过 docker-compose 启动两个服务：

| 服务 | 端口 | 启动命令 |
|------|------|----------|
| webui | 8501 | `streamlit run webui/Main.py` |
| api | 8080 | `python3 main.py` |

### Docker 收费吗？

- **Docker Engine**（Linux 服务器）：完全免费开源
- **Docker Desktop**（Mac/Windows 桌面）：个人免费，大型企业收费

服务器部署使用 Docker Engine，不涉及收费。

---

## 镜像体积说明

本项目镜像较大，原因是依赖较重：

| 层 | 大小 |
|---|---|
| python:3.11-slim-bullseye 基础镜像 | ~150MB |
| ffmpeg + imagemagick | ~200MB |
| Python 依赖（moviepy、faster-whisper 等） | ~1.5~2GB |
| 项目代码 + 字体 | ~50MB |
| 合计 | ~2~2.5GB |

GPU 版本基于 `nvidia/cuda`，总计可达 6~7GB。

> Whisper 模型文件（large-v3 约 3GB）是运行时下载的，不在镜像里，存在 volume 挂载目录中。

服务器至少预留 **10GB** 磁盘空间（镜像 + 模型 + 生成的视频文件）。

---

## CPU 部署（默认）

```bash
# 1. 克隆项目
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo

# 2. 复制并编辑配置
cp config.example.toml config.toml
vim config.toml

# 3. 启动
docker compose up -d
```

访问地址：
- WebUI：`http://服务器IP:8501`
- API：`http://服务器IP:8080`
- API 文档：`http://服务器IP:8080/docs`

---

## GPU 部署

Whisper 字幕生成速度提升 5~10 倍，需要 NVIDIA 显卡。

**前提验证：**
```bash
nvidia-smi                  # 确认驱动正常
docker info | grep nvidia   # 确认 Docker 支持 GPU
```

如无 `nvidia` runtime，先安装 [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)。

**config.toml 配置：**
```toml
subtitle_provider = "whisper"

[whisper]
model_size = "large-v3"
device = "cuda"
compute_type = "float16"
```

**启动：**
```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

**验证 GPU 是否生效：**
```bash
docker exec -it moneyprinterturbo-api nvidia-smi
```

显存与并发建议：

| GPU 显存 | 建议最大并发任务数 |
|---|---|
| 4GB | 1~2 |
| 6GB | 2~3 |
| 8GB | 3~4 |
| 12GB+ | 5 |

---

## 代码更新重新部署

```bash
git pull
docker compose up -d --build
```

`--build` 强制重新构建镜像，`-d` 后台运行。

---

## 数据持久化

docker-compose.yml 将整个项目目录挂载到宿主机：

```yaml
volumes:
  - ./:/MoneyPrinterTurbo
```

重新构建镜像不会丢失以下数据：

| 目录 | 内容 |
|------|------|
| `storage/cache_videos/` | 已下载的视频素材缓存 |
| `storage/tasks/` | 已生成的任务文件和视频 |
| `config.toml` | 配置文件 |

---

## 常用命令

```bash
# 启动
docker compose up -d

# 停止
docker compose down

# 重启
docker compose restart

# 查看日志
docker compose logs -f

# 重新构建并启动
docker compose up -d --build
```
