---
name: Docker化
description: Docker 最佳实践，构建安全高效的容器镜像
metadata:
  trigger: 项目需要容器化部署时
  author: SCL339
---

# Docker 最佳实践

## 规则

1. **多阶段构建** — 使用多阶段构建减小最终镜像体积，构建环境和运行环境分离
2. **最小基础镜像** — 使用 alpine/slim 版本基础镜像，避免不必要的系统工具
3. **层缓存优化** — 将变化频率低的指令放在 Dockerfile 前面，利用构建缓存
4. **单一进程原则** — 每个容器只运行一个进程，使用 supervisord 只在必要时
5. **非 root 用户** — 容器内使用非 root 用户运行应用，降低安全风险
6. **健康检查** — 配置 HEALTHCHECK 指令，让编排工具可以检测容器状态
7. **资源限制** — 设置 CPU 和内存限制，防止容器耗尽宿主机资源
8. **日志到 stdout** — 应用日志写入 stdout/stderr，让 Docker 日志驱动处理
9. **安全扫描** — 构建完成后对镜像进行漏洞扫描（docker scan / trivy）
10. **忽略文件** — 使用 .dockerignore 排除 node_modules、.git 等不必要的文件
11. **环境变量** — 配置通过环境变量注入，不要在镜像中硬编码
12. **标签语义** — 镜像标签使用语义化版本号，避免使用 latest 标签
13. **持久化分离** — 有状态数据使用 volume 挂载，不存储在容器层
14. **构建上下文优化** — 保持构建上下文干净，只包含 Dockerfile 需要的文件
15. **镜像签名** — 生产环境使用 Docker Content Trust 进行镜像签名验证

## 示例

### Node.js 多阶段构建

```dockerfile
# ===== 构建阶段 =====
FROM node:20-alpine AS builder

WORKDIR /app

# 先复制依赖配置（利用缓存）
COPY package.json package-lock.json ./
RUN npm ci --only=production

# 复制源码并构建
COPY . .
RUN npm run build

# ===== 生产阶段 =====
FROM node:20-alpine

# 创建非 root 用户
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

WORKDIR /app

# 只从构建阶段复制产物
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./

# 设置非 root 用户
USER appuser

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

### Python 多阶段构建

```dockerfile
# ===== 构建阶段 =====
FROM python:3.12-alpine AS builder

WORKDIR /app

# 安装编译依赖
RUN apk add --no-cache gcc musl-dev libffi-dev

# 复制依赖配置
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# ===== 生产阶段 =====
FROM python:3.12-alpine

# 创建非 root 用户
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# 从构建阶段复制已安装的包
COPY --from=builder /root/.local /root/.local

# 复制应用代码
COPY . .

# 设置环境变量
ENV PATH=/root/.local/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

USER appuser

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### .dockerignore

```dockerignore
# 版本控制
.git
.gitignore

# 依赖（在容器内重新安装）
node_modules
.pnpm-store
__pycache__
*.pyc
.venv

# 环境文件
.env
.env.local
.env.production

# IDE
.idea
.vscode
*.swp

# 构建产物（在容器内构建）
dist
build
.next
.cache

# 测试
coverage
.nyc_output
*.test.js
__tests__

# 文档
*.md
docs

# Docker 文件
Dockerfile
docker-compose*.yml
.dockerignore

# 本地文件
.DS_Store
Thumbs.db
```

### docker-compose 示例

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: myapp:${APP_VERSION:-latest}
    container_name: myapp
    restart: unless-stopped
    ports:
      - "${PORT:-3000}:3000"
    environment:
      - NODE_ENV=${NODE_ENV:-production}
      - DB_HOST=postgres
      - REDIS_HOST=redis
    env_file:
      - .env.production
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 30s
      timeout: 3s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  postgres:
    image: postgres:16-alpine
    container_name: myapp-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: myapp
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myapp"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          memory: 512M

  redis:
    image: redis:7-alpine
    container_name: myapp-redis
    restart: unless-stopped
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    deploy:
      resources:
        limits:
          memory: 256M

  nginx:
    image: nginx:alpine
    container_name: myapp-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - app

volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local
```

### 镜像瘦身检查

```bash
# 检查镜像大小
docker images myapp

# 查看镜像分层
docker history myapp:latest

# 扫描漏洞
docker scout quickview myapp:latest

# 或使用 trivy
trivy image myapp:latest
```

## 常见问题与解决

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| 镜像过大(>1GB) | 使用了完整基础镜像 | 改用 alpine/slim |
| 构建缓慢 | 缓存未被利用 | 调整 Dockerfile 指令顺序 |
| 权限错误(EACCES) | 使用 root 运行 | 创建非 root 用户 |
| 容器 OOM Kill | 未设置内存限制 | 添加 --memory 限制 |
| 启动后立即退出 | 主进程未前台运行 | 确保 CMD 是前台进程 |

## 检查清单

- [ ] 是否使用了多阶段构建？
- [ ] 基础镜像是否为 alpine/slim 版本？
- [ ] Dockerfile 指令顺序是否优化了缓存利用？
- [ ] 是否使用了非 root 用户运行应用？
- [ ] 是否配置了 HEALTHCHECK？
- [ ] 是否设置了资源限制（CPU/内存）？
- [ ] 是否有 .dockerignore 文件？
- [ ] 敏感信息是否通过环境变量注入？
- [ ] 镜像标签是否使用语义化版本？
- [ ] 是否对镜像进行了安全扫描？
