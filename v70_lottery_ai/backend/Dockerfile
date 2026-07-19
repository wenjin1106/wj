# ============================================================
# V70 彩票AI工作台 - 后端多阶段 Dockerfile
# ============================================================

# ---- 阶段 1: 构建阶段 ----
FROM python:3.11-slim AS builder

WORKDIR /app

# 安装构建所需的系统依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    gcc \
    g++ \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖文件并安装 Python 包
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- 阶段 2: 运行时阶段 ----
FROM python:3.11-slim AS runtime

WORKDIR /app

# 安装运行时系统依赖（curl 用于健康检查）
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 从构建阶段复制已安装的 Python 包
COPY --from=builder /install /usr/local

# 复制应用代码
COPY . .

# 创建运行时目录
RUN mkdir -p data logs model_checkpoints

# 暴露端口
EXPOSE 8000

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --retries=3 --start-period=15s \
    CMD curl -f http://localhost:8000/health || exit 1

# 启动命令
CMD ["python", "run.py"]
