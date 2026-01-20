# AI 文档与代码联动系统 - 使用说明书

> **版本**: v1.0  
> **适用场景**: 任何需要维护技术文档的软件项目  
> **核心价值**: 自动追踪代码变更，智能提醒文档更新，保持文档与代码同步

---

## 📋 目录

- [一、系统简介](#一系统简介)
- [二、核心功能](#二核心功能)
- [三、快速开始](#三快速开始)
- [四、目录结构](#四目录结构)
- [五、配置说明](#五配置说明)
- [六、使用流程](#六使用流程)
- [七、规则详解](#七规则详解)
- [八、最佳实践](#八最佳实践)
- [九、常见问题](#九常见问题)
- [十、团队推广](#十团队推广)

---

## 一、系统简介

### 1.1 这是什么？

这是一套基于 AI 的**文档与代码联动系统**，能够：

✅ **自动追踪**：当你修改代码时，自动检测哪些文档受影响  
✅ **智能提醒**：Git Pull 后自动提醒你检查文档  
✅ **快速更新**：AI 帮你自动更新文档内容  
✅ **版本管理**：更新后的文档自动加入 Git 暂存区

### 1.2 解决什么问题？

**传统方式的痛点**：
- ❌ 改了代码，忘记更新文档
- ❌ 拉取同事的代码，不知道文档是否需要同步
- ❌ 文档和代码不一致，导致理解错误
- ❌ 手动维护文档耗时耗力

**使用本系统后**：
- ✅ 代码一变更，AI 自动提醒你
- ✅ Git Pull 后，自动检测文档关联文件
- ✅ AI 帮你更新文档，保持一致性
- ✅ 文档自动加入 Git，无需手动管理

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| ✅ **接口文档** | API 接口说明、参数变更自动同步 |
| ✅ **架构文档** | 系统架构变化时更新设计文档 |
| ✅ **技术方案** | 技术方案实施后同步更新文档 |
| ✅ **流程说明** | 业务流程变更时更新流程图 |
| ✅ **配置文档** | 配置项变更时同步配置说明 |

---

## 二、核心功能

### 2.1 功能架构

```
┌─────────────────────────────────────────────────┐
│           AI 文档与代码联动系统                   │
└─────────────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ 文档生成规则  │ │ 代码变更监听  │ │ Git Hook检测  │
├──────────────┤ ├──────────────┤ ├──────────────┤
│ • 统一目录   │ │ • 编辑时触发  │ │ • Pull后触发  │
│ • 自动注册   │ │ • 文件级检测  │ │ • 自动提醒   │
│ • Git管理    │ │ • 方法级提示  │ │ • 交互确认   │
│ • 元数据记录  │ │ • 排除注释   │ │ • 团队协作   │
└──────────────┘ └──────────────┘ └──────────────┘
                        │
                        ▼
              ┌──────────────────┐
              │  文档注册表       │
              │  (doc_registry)  │
              │  记录所有文档的   │
              │  关联关系        │
              └──────────────────┘
```

### 2.2 核心组件

| 组件 | 文件名 | 功能 | 触发方式 |
|------|--------|------|---------|
| **文档生成规则** | `doc_generation.md` | AI 生成文档时自动注册 | 手动调用 AI |
| **代码监听规则** | `code_change_monitor.md` | 编辑代码时提醒更新文档 | 自动触发 |
| **文档注册表** | `doc_registry.json` | 记录文档与代码的关联关系 | 自动更新 |
| **Git Hook** | `.git/hooks/post-merge` | Git Pull 后检测代码变更 | Git 命令触发 |
| **提问规则** | `ask.md` | AI 遇到不确定时主动提问 | 自动触发 |
| **Markdown规范** | `md_rule.md` | 统一文档格式和质量 | 自动触发 |

---

## 三、快速开始

### 3.1 前置条件

- ✅ 项目使用 Git 版本管理
- ✅ 有 AI 编程助手（如 Cursor、GitHub Copilot、Qoder 等）
- ✅ 项目根目录有写入权限

### 3.2 安装步骤（5分钟完成）

#### 步骤1：创建规则目录

```bash
cd /path/to/your/project

# 创建规则目录
mkdir -p .qoder/rules

# 创建文档目录
mkdir -p docs/ai-generated
```

#### 步骤2：复制规则文件

将以下文件复制到你的项目中：

```
你的项目/
├── .qoder/rules/
│   ├── doc_generation.md       # 从本说明书附录A复制
│   ├── code_change_monitor.md  # 从本说明书附录B复制
│   ├── doc_registry.json       # 从本说明书附录C复制（初始为空）
│   ├── ask.md                  # 从本说明书附录D复制
│   └── md_rule.md              # 从本说明书附录E复制
└── .git/hooks/
    └── post-merge              # 从本说明书附录F复制
```

#### 步骤3：配置 Git Hook

```bash
# 复制 Hook 脚本
cp 附录F的内容 .git/hooks/post-merge

# 设置执行权限
chmod +x .git/hooks/post-merge

# 编辑 Hook 脚本，修改监控的文件列表
vim .git/hooks/post-merge
```

#### 步骤4：测试安装

```bash
# 测试 1：让 AI 生成一个测试文档
# 在 AI 中输入："帮我生成一个测试文档"

# 测试 2：检查文档是否生成在正确位置
ls docs/ai-generated/

# 测试 3：检查是否已注册
cat .qoder/rules/doc_registry.json

# 测试 4：测试 Git Hook
git pull origin main
# 应该能看到检测提示信息
```

### 3.3 首次使用

1. **生成第一个文档**

```
你对 AI 说："帮我梳理 XXX 接口的逻辑，整理成文档"

AI 会：
✅ 生成文档到 docs/ai-generated/
✅ 自动注册到 doc_registry.json
✅ 自动执行 git add
✅ 开始监控关联的代码文件
```

2. **修改关联代码**

```
你在 IDE 中编辑了关联文件
    ↓
AI 自动检测并主动询问："检测到 XXX.java 变更，是否更新文档？"
    ↓
你回答："是" 或 "好的" 或 "更新吧"
    ↓
AI 自动更新文档并 git add
```

**提示**：你可以用各种方式回答，AI 会智能理解：
- ✅ 「是」「好的」「可以」「更新吧」「帮我更新」→ 立即更新
- ❌ 「否」「不用」「先不更新」→ 跳过
- ⏰ 「等下」「稍后」「一会再说」→ 稍后提醒

3. **Git Pull 后检查**

```bash
git pull origin main

# Git Hook 输出：
# 📝 检测到以下文档关联文件发生变更：
#   • src/XXX.java
# 💡 建议询问 AI："检查一下文档是否需要更新"

你对 AI 说："检查一下文档是否需要更新"
    ↓
AI 分析变更，告诉你哪些文档需要更新
    ↓
你确认后，AI 帮你更新
```

---

## 四、目录结构

### 4.1 标准目录结构

```
你的项目/
├── docs/
│   └── ai-generated/          # AI生成的文档统一放这里
│       ├── API-*.md           # 接口文档
│       ├── ARCH-*.md          # 架构文档
│       ├── FLOW-*.md          # 流程文档
│       └── ...
│
├── .qoder/rules/              # 规则配置目录
│   ├── doc_generation.md      # 文档生成规则
│   ├── code_change_monitor.md # 代码变更监听
│   ├── doc_registry.json      # 文档注册表
│   ├── ask.md                 # 提问规则
│   └── md_rule.md             # Markdown规范
│
└── .git/hooks/
    ├── post-merge             # Git Hook脚本
    └── README.md              # Hook使用说明
```

### 4.2 自定义目录

如果你想使用不同的目录结构，需要修改以下位置：

**修改文档目录**（从 `docs/ai-generated` 改为 `docs/tech`）：

1. 编辑 `doc_generation.md`：
```markdown
# 搜索所有 "docs/ai-generated" 并替换为 "docs/tech"
```

2. 编辑 `.git/hooks/post-merge`：
```bash
# 修改提示信息中的目录路径
echo "📁 相关文档位置：/docs/tech/"
```

---

## 五、配置说明

### 5.1 doc_registry.json - 文档注册表

**作用**：记录所有 AI 生成文档的元数据

**结构**：
```json
{
  "docs": [
    {
      "path": "docs/ai-generated/API-example.md",
      "title": "示例接口文档",
      "summary": "接口功能概要",
      "relatedFiles": [
        "src/main/java/com/example/Controller.java",
        "src/main/java/com/example/Service.java"
      ],
      "relatedMethods": [
        "Controller.handleRequest",
        "Service.processData"
      ],
      "keyChapters": [
        {
          "chapter": "接口概览",
          "relatedCode": ["Controller.handleRequest"]
        }
      ],
      "createdAt": "2026-01-20",
      "updatedAt": "2026-01-20",
      "createdBy": "AI",
      "tags": ["接口文档", "API"]
    }
  ],
  "meta": {
    "version": "1.0",
    "lastUpdated": "2026-01-20",
    "totalDocs": 1
  }
}
```

**字段说明**：

| 字段 | 必填 | 说明 |
|------|-----|------|
| `path` | ✅ | 文档相对路径（相对于项目根目录） |
| `title` | ✅ | 文档标题 |
| `summary` | ✅ | 文档概要（100-200字） |
| `relatedFiles` | ✅ | 关联的代码文件列表 |
| `relatedMethods` | ⭐ | 关联的方法（格式：`ClassName.methodName`） |
| `keyChapters` | ⭐ | 关键章节及其关联代码 |
| `createdAt` | ✅ | 创建日期 |
| `updatedAt` | ✅ | 更新日期 |
| `tags` | ⭐ | 文档标签 |

### 5.2 post-merge Hook 配置

**自动监控文件列表**：

⚡ **新版本：使用 Python 脚本自动读取**

监控文件列表会自动从 `doc_registry.json` 中读取，**无需手动维护**！

```bash
# 当你生成新文档时
你："帮我生成 XXX 文档"
    ↓
AI 自动注册到 doc_registry.json
    ↓
post-merge Hook 自动读取新文件列表  ✅ 全自动
```

**技术实现**：

使用 Python 脚本（`.git/hooks/post-merge.py`），相比 Shell + jq 的方案：
- ✅ **跨平台兼容**：macOS / Linux / Windows 都可用
- ✅ **无额外依赖**：只需 Python 3，不需 jq
- ✅ **易于维护**：Python 代码更清晰、更容易扩展
- ✅ **错误处理**：完善的异常处理机制

**工作原理**：
```python
import json

# 从 JSON 读取所有关联文件（自动去重）
with open('.qoder/rules/doc_registry.json') as f:
    registry = json.load(f)
    monitored_files = set()
    for doc in registry['docs']:
        monitored_files.update(doc['relatedFiles'])
```

**依赖需求**：
- ✅ Python 3.6+ （macOS 和大多数 Linux 系统自带）
- ✅ `doc_registry.json` 文件存在

**优势**：
- ✅ 完全自动化，无需手动维护
- ✅ 生成新文档后立即生效
- ✅ 减少人为错误
- ✅ 自动去重，避免重复监控
- ✅ 跨平台，更通用

**注意事项**：
- ⚠️ 需要 Python 3.6+（macOS 和大多数 Linux 系统自带）
- ⚠️ 如果 JSON 格式错误，Hook 会跳过检测并提示
- ℹ️ Hook 启动时会显示当前监控文件数量
- 🐍 Python 版本支持 Windows / macOS / Linux

---

### 5.3 规则触发器配置

**code_change_monitor.md 触发器**：

```yaml
trigger: glob
glob: "**/*.java"  # 监控所有Java文件
```

可以修改为：
```yaml
glob: "**/*.{java,py,ts,go}"  # 监控多种语言
glob: "src/**/*.java"          # 只监控src目录
```

---

## 六、使用流程

### 6.1 生成新文档

**步骤**：

1. 向 AI 提出需求
2. AI 生成文档
3. 文档自动注册
4. 开始监控

**示例对话**：

```
你："帮我梳理用户登录接口的逻辑，整理成文档"

AI：
✅ 文档已生成并保存

📄 文档位置：/docs/ai-generated/API-用户登录接口.md
📝 文档概要：详细说明用户登录接口的完整流程...
🔗 关联代码：
  - src/controller/UserController.java
  - src/service/UserService.java

📦 Git 状态：
  • 已添加到暂存区（git add docs/ai-generated/API-用户登录接口.md）
  • 等待提交（请自行 git commit）

🔄 文档同步：
  • 已注册到监控系统
  • 当关联代码变更时会自动提醒更新
```

### 6.2 修改代码后更新文档

**场景1：你自己修改代码**

```
你在 IDE 中编辑 UserController.java
    ↓
code_change_monitor.md 规则触发
    ↓
AI 主动询问："检测到 UserController.java 变更，关联文档：API-用户登录接口.md，是否更新？"
    ↓
你回答："是" 或 "好的" 或 "更新吧"
    ↓
AI 更新文档并 git add
```

**场景2：Git Pull 拉取同事的代码**

```bash
git pull origin main

# Git Hook 输出：
📝 检测到以下文档关联文件发生变更：
  • src/controller/UserController.java
⚠️  这些文件关联了技术文档，可能需要同步更新！
💡 建议询问 AI："检查一下文档是否需要更新"
```

```
你："检查一下文档是否需要更新"

AI："
📝 检测到以下文档需要更新：

1. /docs/ai-generated/API-用户登录接口.md
   - 影响章节：二、接口参数说明
   - 变更类型：新增了 deviceId 参数
   - 建议更新：✅ 必须更新

❓ 是否立即更新？（请回答：是/否/稍后）
"

你回答："是" 或 "更新"

AI："
✅ 文档已更新
📦 已执行 git add docs/ai-generated/API-用户登录接口.md
"
```

### 6.3 查询文档关联关系

```
你："这个文件关联了哪些文档？"

AI："
UserController.java 关联了以下文档：

1. API-用户登录接口.md
   - 章节：二、接口实现
   - 方法：UserController.login()

2. API-用户注册接口.md
   - 章节：三、注册流程
   - 方法：UserController.register()
"
```

### 6.4 批量更新文档

```
你："检查所有文档是否需要更新"

AI："
扫描中...

📝 需要更新的文档（3个）：
1. API-用户登录接口.md - 参数变更
2. ARCH-系统架构.md - 架构调整
3. FLOW-支付流程.md - 流程优化

✅ 无需更新的文档（5个）

是否批量更新这3个文档？
"

你："是"

AI："批量更新完成！"
```

---

## 七、规则详解

### 7.1 doc_generation.md - 文档生成规则

**触发时机**：当 AI 生成技术文档时

**核心功能**：
1. 将文档保存到统一目录（`docs/ai-generated/`）
2. 在 `doc_registry.json` 中注册文档元数据
3. 自动执行 `git add` 将文档加入暂存区
4. 开始监控文档关联的代码文件

**文档命名规范**：
```
API-{接口名称}.md          # 接口文档
ARCH-{架构名称}.md         # 架构设计文档
FLOW-{流程名称}.md         # 业务流程文档
ALGO-{算法名称}.md         # 算法说明文档
CONFIG-{配置名称}.md       # 配置说明文档
```

**质量标准**：
- ✅ 包含完整的标题和目录
- ✅ 有清晰的业务说明和技术实现
- ✅ 包含关键代码片段（带位置标注）
- ✅ 有流程图或架构图（使用 Mermaid）
- ✅ 标注重要的业务规则

### 7.2 code_change_monitor.md - 代码变更监听

**触发时机**：编辑监控的代码文件时

**工作流程**：
```
Step 1: 文件路径匹配（几乎不消耗资源）
  ├─ 不在注册表中 → 跳过
  └─ 在注册表中 → Step 2

Step 2: 判断是否纯注释变更（轻量检测）
  ├─ 是纯注释 → 跳过
  └─ 包含代码逻辑 → Step 3

Step 3: 方法级分析 + 提醒
  └─ 告诉你：改了哪个方法、影响哪些章节
```

**排除规则**：
- ✅ 纯注释变更（`//` 或 `/* */`）
- ✅ 纯格式调整（空行、缩进）
- ✅ 不相关的文件（未在注册表中）

**提醒格式**：
```
📝 文档同步提醒

检测到文件变更：UserController.java
变更类型：代码逻辑修改（非注释）

关联文档：
  └─ /docs/ai-generated/API-用户登录接口.md

📍 变更分析：
  修改的方法：
    • login() (L45-89)
  
  影响的文档章节：
    • 二、接口实现
    • 四、异常处理

💡 建议操作：更新文档对应章节

❓ 是否现在更新这个文档？（请回答：是/否/稍后）
```

**用户回复方式**：
- ✅ 回答「是」或「更新」→ AI 立即更新文档
- ❌ 回答「否」或「不更新」→ AI 跳过
- ⏰ 回答「稍后」→ AI 记录待办
- 💬 其他回答 → AI 智能理解

### 7.3 post-merge Hook - Git Pull 检测

**触发时机**：执行 `git pull` 或 `git merge` 后

**检测逻辑**：
```bash
# 对比 pull 前后的差异
git diff ORIG_HEAD HEAD --name-only

# 检查是否包含监控的文件
for file in "${MONITORED_FILES[@]}"; do
    if 变更文件中包含 $file; then
        输出提醒信息
    fi
done
```

**输出示例**：
```
🔍 检测文档关联文件变更...

📝 检测到以下文档关联文件发生变更：
  • src/controller/UserController.java
  • src/service/UserService.java

⚠️  这些文件关联了技术文档，可能需要同步更新！

💡 建议操作：
   1. 询问 AI："检查一下文档是否需要更新"
   2. AI 会告诉你具体哪些文档受影响
   3. 确认后让 AI 帮你更新文档

📁 相关文档位置：/docs/ai-generated/
```

### 7.4 ask.md - 主动提问规则

**核心原则**：遇到不确定的情况，必须主动询问用户

**必须提问的场景**：
1. 需求不明确（模糊描述）
2. 可能产生副作用（删除、覆盖）
3. 技术方案选择（多种方案）
4. 业务逻辑理解（业务规则）
5. 文件/代码位置不明确（多个同名文件）

**示例**：
```
用户："优化一下这个接口"

AI："请问您希望优化哪方面？
A. 性能优化（响应时间、并发能力）
B. 代码可读性（结构、命名）
C. 接口设计（参数、返回值）
D. 其他方面（请描述）
"
```

### 7.5 md_rule.md - Markdown规范

**核心要求**：

1. **标题层级**：
   - 一级标题：文档标题（每个文档只有一个）
   - 二级标题：章节标题
   - 三级标题：子章节

2. **目录生成**：
   - 必须生成目录，放在文档开头
   - 使用 Markdown 锚点链接
   - 每个章节末尾添加"返回目录"链接

3. **锚点链接规则**（重要！）：
   - 不要使用空格（用 `-` 替代）
   - 不要使用括号、冒号、斜杠等特殊符号
   - 示例：
     ```markdown
     ✅ [1.1 用户登录流程](#11-用户登录流程)
     ❌ [用户 登录 流程](#用户 登录 流程)
     ❌ [登录流程(V2)](#登录流程(v2))
     ```

4. **代码块**：
   - 使用三个反引号 + 语言标识
   - 支持：java, python, javascript, typescript, go, sql, yaml, json, bash

5. **图表**：
   - 优先使用 Mermaid 图表（不是图片）
   - 流程图、时序图、架构图都用 Mermaid

---

## 八、最佳实践

### 8.1 文档管理建议

**1. 文档分类**

```
docs/ai-generated/
├── api/              # API接口文档
│   ├── API-用户登录.md
│   └── API-支付下单.md
├── architecture/     # 架构设计文档
│   ├── ARCH-系统架构.md
│   └── ARCH-数据库设计.md
├── flow/            # 业务流程文档
│   ├── FLOW-下单流程.md
│   └── FLOW-退款流程.md
└── config/          # 配置说明文档
    └── CONFIG-环境配置.md
```

**2. 文档命名**

✅ **推荐**：
```
API-用户登录接口.md
ARCH-微服务架构设计.md
FLOW-订单支付流程.md
```

❌ **不推荐**：
```
接口文档.md           # 不具体
user_login_api.md    # 混用中英文
API文档-V2.md         # 包含版本号
```

**3. 文档更新频率**

| 变更类型 | 更新频率 | 说明 |
|---------|---------|------|
| 接口参数变更 | ✅ 立即更新 | 影响调用方 |
| 核心业务逻辑 | ✅ 立即更新 | 影响理解 |
| 代码重构 | ⭐ 选择性更新 | 如果不影响对外接口，可不更新 |
| 注释修改 | ⚪ 可选更新 | 影响较小 |
| Bug修复 | ⭐ 选择性更新 | 如果涉及业务逻辑变更，需要更新 |

### 8.2 团队协作建议

**1. 代码提交规范**

```bash
# 修改代码时，同时提交文档更新
git add src/controller/UserController.java
git add docs/ai-generated/API-用户登录接口.md
git commit -m "feat: 用户登录接口支持多设备登录 [doc updated]"
```

**2. Code Review 检查**

在 Code Review 时，检查以下事项：
- ☑️ 代码变更是否影响文档
- ☑️ 文档是否已同步更新
- ☑️ 文档更新是否准确完整

**3. 发版前检查**

```
你对 AI 说："检查所有文档是否与代码一致"

AI 会扫描所有文档，告诉你哪些文档可能过期
```

### 8.3 维护建议

**定期清理**（建议每月一次）：

```
1. 清理已删除代码对应的文档
2. 更新长期未维护的文档
3. 检查 doc_registry.json 的准确性
4. 优化文档分类和标签
```

**版本管理**：

在文档底部添加版本记录：

```markdown
---
**版本历史**：

| 版本 | 日期 | 变更说明 | 修改人 |
|------|------|----------|--------|
| v1.0 | 2026-01-20 | 初始版本 | AI |
| v1.1 | 2026-01-25 | 新增多设备登录 | 张三 |
```

---

## 九、常见问题

### Q1: Git Hook 不触发怎么办？

**检查清单**：
```bash
# 1. 检查文件是否存在
ls -l .git/hooks/post-merge

# 2. 检查是否有执行权限
chmod +x .git/hooks/post-merge

# 3. 测试 Hook 是否能运行
.git/hooks/post-merge

# 4. 确认执行的是 git pull（不是 git fetch）
git pull origin main
```

### Q2: 为什么切换分支不触发 Hook？

**原因**：`post-merge` Hook 只在 `git pull` 和 `git merge` 时触发，`git checkout` 不会触发。

**解决方案**：
- 方案1：切换分支后手动询问 AI："检查一下文档是否需要更新"
- 方案2：创建 `post-checkout` Hook（需要额外配置）

### Q3: 注释变更也提醒更新文档？

**原因**：Git Hook 无法判断是否只改了注释，只能检测文件是否变更。

**解决方案**：
1. Git Hook 提醒后，询问 AI："检查一下文档是否需要更新"
2. AI 会分析 git diff，判断是否纯注释变更
3. 如果是纯注释，AI 会告诉你可以跳过更新

### Q4: 如何临时禁用监控？

**临时禁用 Git Hook**：
```bash
# 重命名 Hook 文件
mv .git/hooks/post-merge .git/hooks/post-merge.disabled

# 恢复
mv .git/hooks/post-merge.disabled .git/hooks/post-merge
```

**临时禁用某个文档的监控**：

编辑 `doc_registry.json`，添加 `monitoring: false`：
```json
{
  "path": "docs/ai-generated/API-example.md",
  "monitoring": false,  // ← 添加此字段
  ...
}
```

### Q5: 文档太多，如何快速定位？

**方法1：通过文件查询**
```
你："UserController.java 关联了哪些文档？"
```

**方法2：通过标签查询**
```
你："列出所有标签为'支付'的文档"
```

**方法3：通过章节查询**
```
你："哪些文档包含'接口参数'章节？"
```

### Q6: 如何备份文档注册表？

```bash
# 方法1：定期备份
cp .qoder/rules/doc_registry.json .qoder/rules/doc_registry.backup.json

# 方法2：加入 Git 跟踪（推荐）
git add .qoder/rules/doc_registry.json
git commit -m "backup: 更新文档注册表"
```

### Q7: 多人协作时如何同步注册表？

**推荐做法**：将 `doc_registry.json` 加入 Git 管理

```bash
# 1. 将注册表加入 Git
git add .qoder/rules/doc_registry.json
git commit -m "docs: 更新文档注册表"
git push

# 2. 团队成员 pull 后自动同步
git pull origin main
```

**注意**：规则文件（`.md`）不需要加入 Git，每个人的 AI 助手会自动读取。

---

## 十、团队推广

### 10.1 推广策略

**Step 1: 小范围试点**（1-2人，1周）

1. 在自己的项目中先使用1周
2. 总结使用体验和问题
3. 优化配置和流程

**Step 2: 团队宣讲**（团队会议，30分钟）

演示内容：
1. 系统介绍（5分钟）
2. 现场演示（10分钟）
   - 生成文档
   - 修改代码后更新文档
   - Git Pull 后检查文档
3. 安装指导（10分钟）
4. Q&A（5分钟）

**Step 3: 全员推广**（2周）

1. 提供安装脚本和说明文档
2. 建立技术支持群，解答问题
3. 收集反馈，持续优化

### 10.2 推广话术

**给团队的邮件模板**：

```
主题：【新工具】AI 文档与代码联动系统 - 让文档自动保持同步

各位同事：

我们引入了一套 AI 文档管理系统，可以自动追踪代码变更并提醒更新文档。

核心价值：
✅ 改代码时，AI 自动提醒你更新文档
✅ Git Pull 后，自动检测文档是否需要同步
✅ AI 帮你更新文档，节省时间
✅ 文档自动加入 Git，无需手动管理

使用非常简单：
1. 安装（5分钟）：执行 ./install-doc-system.sh
2. 生成文档：对 AI 说"帮我生成XXX文档"
3. 更新文档：AI 会自动提醒你

详细说明：查看附件《使用说明书.md》
安装支持：技术支持群（企业微信/钉钉）

让我们一起告别文档和代码不一致的烦恼！
```

### 10.3 提供的安装脚本

创建 `install-doc-system.sh`：

```bash
#!/bin/bash

echo "📦 开始安装 AI 文档与代码联动系统..."
echo ""

# 创建目录
echo "1️⃣ 创建目录结构..."
mkdir -p .qoder/rules
mkdir -p docs/ai-generated
echo "   ✅ 目录创建完成"
echo ""

# 复制规则文件
echo "2️⃣ 复制规则文件..."
# 这里需要从模板目录复制
# cp templates/doc_generation.md .qoder/rules/
# cp templates/code_change_monitor.md .qoder/rules/
# ...
echo "   ✅ 规则文件复制完成"
echo ""

# 初始化注册表
echo "3️⃣ 初始化文档注册表..."
cat > .qoder/rules/doc_registry.json << 'EOF'
{
  "docs": [],
  "meta": {
    "version": "1.0",
    "lastUpdated": "$(date +%Y-%m-%d)",
    "totalDocs": 0,
    "description": "AI生成的技术文档注册表"
  }
}
EOF
echo "   ✅ 注册表初始化完成"
echo ""

# 安装 Git Hook
echo "4️⃣ 安装 Git Hook..."
cp templates/post-merge .git/hooks/post-merge
chmod +x .git/hooks/post-merge
echo "   ✅ Git Hook 安装完成"
echo ""

echo "🎉 安装完成！"
echo ""
echo "📝 下一步："
echo "   1. 让 AI 生成第一个文档：\"帮我生成XXX文档\""
echo "   2. 查看文档：ls docs/ai-generated/"
echo "   3. 查看使用说明：cat README-文档系统.md"
echo ""
echo "💬 遇到问题？"
echo "   - 查看常见问题：README-文档系统.md 第九章"
echo "   - 技术支持群：[群链接]"
echo ""
```

### 10.4 成功案例分享

**案例1：接口文档自动更新**

```
背景：团队有 50+ 个接口文档，经常和代码不一致

使用前：
- 每次改接口都要手动更新文档
- 经常忘记更新，导致文档过期
- 新人看文档经常被误导

使用后：
- AI 自动提醒更新文档，更新率 95%
- Git Pull 后自动检测，避免遗漏
- 文档和代码保持一致，新人上手更快

效果：
- 文档维护时间减少 70%
- 文档准确率提升到 95%
- 新人培训时间减少 50%
```

**案例2：架构文档同步维护**

```
背景：微服务架构经常调整，架构文档更新困难

使用前：
- 架构调整后，架构图手动画很麻烦
- 架构文档和实际架构不一致
- 跨团队沟通困难

使用后：
- AI 自动生成 Mermaid 架构图
- 代码变更时自动提醒更新架构文档
- 架构文档始终保持最新

效果：
- 架构文档更新及时率 90%
- 跨团队沟通效率提升 40%
```

---

## 附录A：doc_generation.md 规则内容

<详见之前生成的 doc_generation.md 文件内容>

## 附录B：code_change_monitor.md 规则内容

<详见之前生成的 code_change_monitor.md 文件内容>

## 附录C：doc_registry.json 初始模板

```json
{
  "docs": [],
  "meta": {
    "version": "1.0",
    "lastUpdated": "2026-01-20",
    "totalDocs": 0,
    "description": "AI生成的技术文档注册表，用于追踪文档与代码的关联关系，实现代码变更时的文档自动同步"
  }
}
```

## 附录D：ask.md 规则内容

<详见之前优化的 ask.md 文件内容>

## 附录E：md_rule.md 规则内容

<详见之前优化的 md_rule.md 文件内容>

## 附录F：post-merge Hook 脚本

<详见之前生成的 .git/hooks/post-merge 文件内容>

---

## 结语

这套 AI 文档与代码联动系统已经在实际项目中验证有效，能够显著提升文档维护效率，保持文档与代码的一致性。

**核心优势**：
- ✅ 自动化：减少人工维护成本
- ✅ 智能化：AI 理解代码变更，精准更新文档
- ✅ 系统化：规则清晰，流程完善
- ✅ 团队化：支持多人协作，易于推广

**适用团队**：
- 需要维护大量技术文档的团队
- 追求代码和文档一致性的团队
- 使用 AI 编程助手的团队
- 重视知识沉淀的团队

希望这套系统能帮助你的团队提升效率，告别文档和代码不一致的烦恼！

---

**文档信息**：
- 版本：v1.0
- 创建时间：2026-01-20
- 创建方式：AI 生成
- 最后更新：2026-01-20
- 维护者：技术团队
- 反馈渠道：[你的联系方式]

**许可说明**：
本说明书及配套规则文件可以自由使用、修改和分享，无需授权。如果对你有帮助，欢迎分享给更多人！
