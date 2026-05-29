---
name: CI/CD配置
description: GitHub Actions 流水线配置指南
metadata:
  trigger: 配置项目的持续集成和持续部署时
  author: SCL339
---

# CI/CD 配置指南

## 规则

1. **每次提交触发** — 每次 push 到主分支和 PR 都触发 CI 流水线
2. **快速反馈** — CI 流水线应在 10 分钟内完成，让开发者快速得到反馈
3. **并行执行** — 独立的任务（lint、test、build）在并行 job 中执行
4. **测试矩阵** — 针对多版本 Node.js/Python 运行测试矩阵，确保兼容性
5. **缓存依赖** — 缓存 node_modules/pip 依赖，加速后续构建
6. **安全扫描** — 每次构建都进行依赖漏洞扫描
7. **制品上传** — 构建产物（Docker 镜像、打包文件）上传到 artifact
8. **环境变量安全** — 敏感信息使用 GitHub Secrets 存储，不写在配置文件中
9. **条件执行** — 不同分支执行不同逻辑：main 部署生产，develop 部署测试
10. **失败通知** — 流水线失败时通过 Slack/邮件/飞书通知团队
11. **部署门控** — 生产部署前需要手动审批或自动条件检查
12. **版本号自动管理** — 根据 commit 类型自动生成语义版本号
13. **回滚能力** — 每次部署保存 artifact 版本，支持快速回滚
14. **幂等部署** — 部署脚本可以重复执行，结果一致
15. **零停机部署** — 生产环境使用滚动更新或蓝绿部署

## 示例

### 完整的 Node.js CI/CD 流水线

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  workflow_dispatch:
    inputs:
      deploy_env:
        description: '部署环境'
        type: choice
        options:
          - staging
          - production

env:
  NODE_VERSION: '20'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ===== 验证阶段 =====
  lint:
    name: 代码规范检查
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run prettier:check

  type-check:
    name: 类型检查
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run type-check

  security-scan:
    name: 安全扫描
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - name: npm 依赖审计
        run: npm audit --audit-level=high
        continue-on-error: true  # 允许发现漏洞但继续构建
      - name: 代码安全扫描
        uses: github/codeql-action/analyze@v3

  test:
    name: 单元测试
    needs: [lint, type-check]
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
      fail-fast: false  # 一个版本失败不影响其他版本
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
      - run: npm ci
      - name: 运行测试
        run: npm run test:ci
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379
      - name: 上传覆盖率报告
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report-${{ matrix.node-version }}
          path: coverage/

  build:
    name: 构建
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - name: 上传构建产物
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
          retention-days: 7

  # ===== Docker 构建与推送 =====
  docker-build:
    name: Docker 构建与推送
    needs: [build]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: 下载构建产物
        uses: actions/download-artifact@v4
        with:
          name: build-output
          path: dist/

      - name: 提取元数据
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=semver,pattern={{version}}
            type=sha,prefix=,format=short
            type=raw,value=latest,enable={{is_default_branch}}

      - name: 登录容器仓库
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: 构建并推送
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ===== 部署阶段 =====
  deploy-staging:
    name: 部署测试环境
    needs: [docker-build]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - name: SSH 部署到测试服务器
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.STAGING_SSH_KEY }}
          script: |
            cd /app
            docker compose pull app
            docker compose up -d app
            docker system prune -f

  deploy-production:
    name: 部署生产环境
    needs: [deploy-staging]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://example.com

    # 需要手动审批
    environment: production
    steps:
      - name: 滚动更新部署
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            cd /app
            docker compose pull app
            docker compose up -d --no-deps --scale app=4 app
            sleep 10
            # 健康检查
            if curl -f http://localhost:3000/health; then
              echo "部署成功"
              docker system prune -f
            else
              echo "健康检查失败，触发回滚"
              docker compose up -d --no-deps --scale app=3 app
              exit 1
            fi
```

### Python 项目的 CI 配置

```yaml
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']

    steps:
      - uses: actions/checkout@v4

      - name: 设置 Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: 'pip'

      - name: 安装依赖
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements-dev.txt

      - name: 代码格式化检查
        run: ruff check .

      - name: 类型检查
        run: mypy src/

      - name: 运行测试
        run: pytest --cov=src --cov-report=xml -v

      - name: 上传覆盖率
        uses: codecov/codecov-action@v4
        with:
          file: ./coverage.xml
```

## 检查清单

- [ ] 是否配置了 lint/type-check/test/build 等并行 job？
- [ ] 敏感信息是否通过 GitHub Secrets 配置？
- [ ] 依赖是否配置了缓存？
- [ ] 是否配置了多版本测试矩阵？
- [ ] Docker 镜像是否自动构建并推送到仓库？
- [ ] 是否配置了安全扫描步骤？
- [ ] 生产部署是否需要手动审批？
- [ ] 是否支持快速回滚？
- [ ] 流水线失败是否有通知机制？
- [ ] CI 运行时间是否在 10 分钟以内？
