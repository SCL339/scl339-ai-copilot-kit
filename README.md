# SCL339 AI Copilot Kit 🚀

> **中文开发者专属的 AI 编程助手技能包** — 灵感来自 [affaan-m/ECC](https://github.com/affaan-m/ECC)（197k⭐）

## 📖 项目介绍

SCL339 AI Copilot Kit 是一套**专为中文开发者设计**的 AI 编程技能集合。每个技能文件（SKILL.md）包含了明确的规则、代码示例和检查清单，可以直接用于：

- **Claude Code** — 加载技能文件，让 AI 遵循你的编码规范
- **Codex CLI** — 作为 system prompt 注入，约束 AI 输出质量
- **Cursor / Windsurf** — 放入项目 `.cursorrules` 或 rules 目录
- **GitHub Copilot** — 作为项目级别的编码指南
- **任何 AI 编程工具** — 凡是支持自定义指令的 LLM 编码助手均适用

> 每个技能对标一个真实开发场景，从代码审查到监控告警，覆盖全栈开发全流程。

## 🚀 快速开始

### 方式一：直接克隆

```bash
git clone https://github.com/SCL339/scl339-ai-copilot-kit.git
cd scl339-ai-copilot-kit
```

### 方式二：复制到你的项目

```bash
# 复制全部技能到你的项目
cp -r scl339-ai-copilot-kit/skills /path/to/your/project/

# 或只复制需要的技能
cp scl339-ai-copilot-kit/skills/01-代码审查.md /path/to/your/project/
```

### 在 AI 工具中使用

#### Claude Code
```bash
# 将技能文件作为对话指令
claude -p "$(cat skills/01-代码审查.md)" "请审查以下代码..."

# 或声明技能上下文
claude -p "请按照 skills/03-测试驱动开发.md 的规则进行 TDD 开发"
```

#### Cursor / Windsurf
将技能文件放入 `.cursor/rules/` 或 `.windsurfrules` 目录，AI 将自动遵循其中的规则。

#### Copilot
将技能内容添加到项目 `.github/copilot-instructions.md` 中。

## 📚 技能列表

| 编号 | 技能名称 | 描述 | 适用场景 |
|------|---------|------|---------|
| 01 | [代码审查](./skills/01-代码审查.md) | 中文代码审查规则 | Code Review |
| 02 | [安全审计](./skills/02-安全审计.md) | JavaScript/Python 安全审计 | 安全扫描 |
| 03 | [测试驱动开发](./skills/03-测试驱动开发.md) | 中文TDD工作流 | 测试开发 |
| 04 | [性能优化](./skills/04-性能优化.md) | 前端性能优化指南 | 性能调优 |
| 05 | [API设计](./skills/05-API设计.md) | RESTful API 设计规范 | API开发 |
| 06 | [数据库优化](./skills/06-数据库优化.md) | SQL/NoSQL 查询优化 | 数据库调优 |
| 07 | [重构指南](./skills/07-重构指南.md) | 代码重构策略 | 代码重构 |
| 08 | [Docker化](./skills/08-Docker化.md) | Docker 最佳实践 | 容器化 |
| 09 | [CI/CD配置](./skills/09-CI-CD配置.md) | GitHub Actions 流水线 | 持续集成 |
| 10 | [错误处理](./skills/10-错误处理.md) | 优雅错误处理 | 异常处理 |
| 11 | [日志规范](./skills/11-日志规范.md) | 结构化日志 | 日志系统 |
| 12 | [代码文档](./skills/12-代码文档.md) | JSDoc/Python Docstring | 文档规范 |
| 13 | [类型检查](./skills/13-类型检查.md) | TypeScript/Python 类型 | 类型安全 |
| 14 | [依赖管理](./skills/14-依赖管理.md) | npm/pip 依赖安全 | 依赖管控 |
| 15 | [环境配置](./skills/15-环境配置.md) | 多环境配置 | 环境管理 |
| 16 | [调试技巧](./skills/16-调试技巧.md) | 前端/后端调试 | 问题排查 |
| 17 | [国际化](./skills/17-国际化.md) | i18n 最佳实践 | 多语言支持 |
| 18 | [状态管理](./skills/18-状态管理.md) | React/Vue 状态管理 | 前端架构 |
| 19 | [缓存策略](./skills/19-缓存策略.md) | 多级缓存方案 | 缓存设计 |
| 20 | [监控告警](./skills/20-监控告警.md) | 应用监控体系 | 运维监控 |

## 🤝 贡献指南

欢迎提交 PR 贡献新的技能或改进现有技能！请参考 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。

## ☕ 支持

如果这个项目对你有帮助，欢迎扫码支持：

- **支付宝收款:** `18559219554`
- **邮箱:** `530765059@qq.com`

## 🙏 致谢

- 灵感源自 [affaan-m/ECC](https://github.com/affaan-m/ECC)（197k⭐）— 全球最受欢迎的 AI 编码技能集合
- 感谢所有为中文 AI 编程生态做出贡献的开发者
