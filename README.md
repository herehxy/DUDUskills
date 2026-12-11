# DUDUskills

个人与团队沉淀的 AI Agent 可复用 **Skills（技能库）**，按领域分类组织，兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的智能体工具。

---

## 目录分类

| 分类目录 | 说明 | 适用场景 |
|---|---|---|
| `skills/frontend-ui/` | **前端与 UI/UX 设计** | 页面布局、配色体系、组件规范、交互与动效避坑 |
| `skills/backend-arch/` | **后端架构与安全** | API 设计、数据库建模、权限隔离、安全审查清单 |
| `skills/ai-agent/` | **智能体与工作流** | Agent 编排、Prompt 工程、RAG/BM25 检索、MCP 扩展 |
| `skills/research-docs/` | **科研与办公文档** | 文献检索综述、PDF/OCR 解析、Word/Excel/PPT 生成 |
| `skills/devops-deploy/` | **部署与工程运维** | 内网离线部署、Docker/Nginx、打包发布与故障排查 |
| `skills/workflow-meta/` | **研发协作与效率** | Code Review、测试回归、Git 规范、需求拆解模板 |

---

## 已收录技能一览

### `frontend-ui`（前端与 UI/UX）

| Skill 名称 | 路径 | 简介 |
|---|---|---|
| `agent-platform-ui` | [skills/frontend-ui/agent-platform-ui/SKILL.md](skills/frontend-ui/agent-platform-ui/SKILL.md) | AI 智能体平台（门户、对话工作台、课题空间、文献/OCR 等垂直智能体）的前端设计语言、跨页零跳动侧栏规范与交互避坑清单 |

---

## 使用方式

### 方式一：单技能按需安装（推荐）
将对应技能文件夹复制到项目的 `.agents/skills/`（团队共享）或全局目录（个人通用）：

```bash
# 1. 克隆本仓库
git clone https://github.com/herehxy/DUDUskills.git

# 2. 复制单个技能到目标项目
mkdir -p /path/to/your-project/.agents/skills
cp -r DUDUskills/skills/frontend-ui/agent-platform-ui /path/to/your-project/.agents/skills/
```

### 方式二：安装到本机全局（所有项目生效）

```bash
mkdir -p ~/.agents/skills
cp -r DUDUskills/skills/frontend-ui/agent-platform-ui ~/.agents/skills/
```

---

## 新增 Skill 规范

1. 在对应分类下创建目录：`skills/<分类>/<skill-name>/SKILL.md`（使用小写短横线命名，如 `api-security-audit`）。
2. 参考 [templates/SKILL-TEMPLATE.md](templates/SKILL-TEMPLATE.md) 编写 YAML Frontmatter（`name`、`description`）与正文；如需脚本或参考资料，可放在同级 `scripts/`、`references/` 目录内。
3. 在本 `README.md` 的「已收录技能一览」表格中登记一行即可。
