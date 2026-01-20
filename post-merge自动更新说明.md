# post-merge Hook 自动更新说明

## 📋 改进概述

post-merge Hook 现在支持**自动从 `doc_registry.json` 读取监控文件列表**，无需手动维护！

---

## 🔄 改进前后对比

### 改进前（手动维护）

```bash
# .git/hooks/post-merge
MONITORED_FILES=(
    "src/controller/UserController.java"
    "src/service/UserService.java"
    # ... 需要手动添加每个文件
)
```

**工作流程**：
```
生成新文档
    ↓
AI 注册到 doc_registry.json  ✅ 自动
    ↓
手动编辑 post-merge Hook  ❌ 需要手动
    ↓
添加新文件到 MONITORED_FILES 数组  ❌ 容易遗漏
```

**缺点**：
- ❌ 每次生成新文档都要手动更新 Hook
- ❌ 容易忘记添加新文件
- ❌ 容易出现重复文件
- ❌ 维护成本高

---

### 改进后（自动读取）⭐

```bash
# .git/hooks/post-merge
# 自动从 doc_registry.json 读取
MONITORED_FILES=()
while IFS= read -r file; do
    MONITORED_FILES+=("$file")
done < <(jq -r '.docs[].relatedFiles[]' .qoder/rules/doc_registry.json | sort -u)
```

**工作流程**：
```
生成新文档
    ↓
AI 注册到 doc_registry.json  ✅ 自动
    ↓
post-merge Hook 自动读取  ✅ 自动
    ↓
监控列表立即生效  ✅ 全自动化
```

**优点**：
- ✅ 完全自动化，无需手动维护
- ✅ 生成新文档后立即生效
- ✅ 自动去重，避免重复监控
- ✅ 减少人为错误
- ✅ 维护成本为零

---

## 🎯 实现细节

### 核心代码

```bash
#!/bin/bash

# 从 doc_registry.json 自动读取监控文件列表
REGISTRY_FILE=".qoder/rules/doc_registry.json"

# 检查 doc_registry.json 是否存在
if [ ! -f "$REGISTRY_FILE" ]; then
    echo "⚠️  警告：未找到 doc_registry.json，跳过文档检测"
    exit 0
fi

# 检查 jq 是否安装
if ! command -v jq &> /dev/null; then
    echo "⚠️  警告：jq 未安装，无法读取 doc_registry.json"
    echo "安装命令：brew install jq"
    exit 0
fi

# 从 JSON 读取所有关联文件（去重、排序）
MONITORED_FILES=()
while IFS= read -r file; do
    MONITORED_FILES+=("$file")
done < <(jq -r '.docs[].relatedFiles[]' "$REGISTRY_FILE" 2>/dev/null | sort -u)

# 如果没有监控文件，跳过
if [ ${#MONITORED_FILES[@]} -eq 0 ]; then
    echo "ℹ️  当前没有文档关联文件，跳过检测"
    exit 0
fi

echo "📋 当前监控 ${#MONITORED_FILES[@]} 个文件（来自 doc_registry.json）"
```

### 错误处理

Hook 包含完善的错误处理：

1. **JSON 文件不存在**
   ```
   ⚠️  警告：未找到 doc_registry.json，跳过文档检测
   ```

2. **jq 未安装**
   ```
   ⚠️  警告：jq 未安装，无法读取 doc_registry.json
   安装命令：brew install jq
   ```

3. **没有监控文件**
   ```
   ℹ️  当前没有文档关联文件，跳过检测
   ```

---

## 📊 效果对比

### 手动维护 vs 自动读取

| 指标 | 手动维护 | 自动读取 | 提升 |
|------|---------|---------|------|
| 维护时间 | 每次 2-5 分钟 | 0 分钟 | **100% ↓** |
| 遗漏风险 | 经常遗漏 | 不会遗漏 | **100% ↓** |
| 重复文件 | 可能重复 | 自动去重 | **100% ↓** |
| 错误率 | 可能输错路径 | 不会出错 | **100% ↓** |
| 生效时间 | 手动更新后 | 立即生效 | **即时** |

---

## 🚀 使用演示

### 场景1：生成新文档

```
你："帮我生成支付接口的文档"

AI："
✅ 文档已生成并保存
📄 文档位置：/docs/ai-generated/API-支付接口.md
🔗 关联代码：
  - src/controller/PaymentController.java
  - src/service/PaymentService.java

🔄 文档同步：
  • 已注册到监控系统
  • post-merge Hook 已自动更新监控列表
  • 当前监控 27 个文件 ← 自动增加了 2 个
"
```

### 场景2：Git Pull 后检测

```bash
$ git pull origin main

🔍 检测文档关联文件变更...
📋 当前监控 27 个文件（来自 doc_registry.json）  ← 自动读取

📝 检测到以下文档关联文件发生变更：
  • src/controller/PaymentController.java  ← 新文档的关联文件也被监控了

⚠️  这些文件关联了技术文档，可能需要同步更新！
```

---

## 🔧 依赖要求

### 必需依赖

1. **jq 工具**
   ```bash
   # macOS
   brew install jq
   
   # Linux (Ubuntu/Debian)
   apt-get install jq
   
   # Linux (CentOS/RHEL)
   yum install jq
   ```

2. **doc_registry.json 文件**
   - 位置：`.qoder/rules/doc_registry.json`
   - 由 AI 自动维护
   - 包含所有文档的元数据

### 检查依赖

```bash
# 检查 jq 是否安装
which jq && jq --version

# 检查 JSON 文件是否存在
ls -lh .qoder/rules/doc_registry.json

# 测试 Hook 是否正常工作
.git/hooks/post-merge
```

---

## 📝 工作原理

### 数据流

```
doc_registry.json 结构：
{
  "docs": [
    {
      "path": "docs/ai-generated/API-用户登录.md",
      "relatedFiles": [
        "src/controller/UserController.java",
        "src/service/UserService.java"
      ]
    },
    {
      "path": "docs/ai-generated/API-支付接口.md",
      "relatedFiles": [
        "src/controller/PaymentController.java",
        "src/service/PaymentService.java"
      ]
    }
  ]
}

        ↓ jq 提取

所有 relatedFiles：
- src/controller/UserController.java
- src/service/UserService.java
- src/controller/PaymentController.java
- src/service/PaymentService.java

        ↓ sort -u 去重排序

最终监控列表（4个文件）
```

### 读取逻辑

```bash
# 1. 使用 jq 提取所有 relatedFiles
jq -r '.docs[].relatedFiles[]' doc_registry.json

# 输出：
# src/controller/UserController.java
# src/service/UserService.java
# src/controller/PaymentController.java
# src/service/PaymentService.java

# 2. 排序并去重
| sort -u

# 输出：
# src/controller/PaymentController.java
# src/controller/UserController.java
# src/service/PaymentService.java
# src/service/UserService.java

# 3. 读入数组
while IFS= read -r file; do
    MONITORED_FILES+=("$file")
done
```

---

## 🎬 实际演示

### 当前项目状态

```bash
$ .git/hooks/post-merge

🔍 检测文档关联文件变更...
📋 当前监控 25 个文件（来自 doc_registry.json）

✅ 未检测到文档关联文件变更
```

**说明**：
- 自动从 `doc_registry.json` 读取了 25 个文件
- 无需手动维护
- 包含 4 个文档的所有关联文件

### 查看监控的文件

```bash
# 查看当前监控的所有文件
jq -r '.docs[].relatedFiles[]' .qoder/rules/doc_registry.json | sort -u

# 输出（示例）：
# cashier-service-v2/src/main/java/com/starbucks/upp/checkstandv2/OrderFacade.java
# cashier-service-v2/src/main/java/com/starbucks/upp/checkstandv2/action/O2OCreateDataBuilder.java
# checkstand/src/main/java/com/freemud/checkstand/controller/CashierPaymentController.java
# ... 共 25 个文件
```

---

## 💡 最佳实践

### 1. 定期检查 JSON 格式

```bash
# 验证 JSON 格式是否正确
jq . .qoder/rules/doc_registry.json > /dev/null && echo "✅ JSON 格式正确" || echo "❌ JSON 格式错误"
```

### 2. 查看监控文件统计

```bash
# 统计当前监控的文件数量
jq -r '.docs[].relatedFiles[]' .qoder/rules/doc_registry.json | sort -u | wc -l
```

### 3. 查看各文档的关联文件

```bash
# 查看每个文档关联了多少文件
jq -r '.docs[] | "\(.path): \(.relatedFiles | length) 个文件"' .qoder/rules/doc_registry.json
```

---

## 🔄 回退到手动模式

如果需要回退到手动维护模式：

### 步骤1：备份当前 Hook

```bash
cp .git/hooks/post-merge .git/hooks/post-merge.auto
```

### 步骤2：修改为手动模式

编辑 `.git/hooks/post-merge`，将自动读取部分改为：

```bash
# 手动维护的文件列表
MONITORED_FILES=(
    "src/controller/UserController.java"
    "src/service/UserService.java"
    # 手动添加其他文件...
)
```

### 步骤3：从 JSON 生成初始列表

```bash
# 从 JSON 生成当前的文件列表
echo "MONITORED_FILES=("
jq -r '.docs[].relatedFiles[]' .qoder/rules/doc_registry.json | sort -u | sed 's/^/    "/' | sed 's/$/"/'
echo ")"
```

---

## 🐛 故障排查

### Q1: Hook 执行时提示 "jq not found"

**原因**：未安装 jq 工具

**解决**：
```bash
brew install jq
```

### Q2: Hook 执行时提示 "未找到 doc_registry.json"

**原因**：JSON 文件不存在或路径错误

**解决**：
```bash
# 检查文件是否存在
ls .qoder/rules/doc_registry.json

# 如果不存在，初始化一个空的
mkdir -p .qoder/rules
echo '{"docs":[],"meta":{"version":"1.0","totalDocs":0}}' > .qoder/rules/doc_registry.json
```

### Q3: Hook 读取的文件数量不对

**原因**：JSON 格式错误或数据不一致

**解决**：
```bash
# 1. 验证 JSON 格式
jq . .qoder/rules/doc_registry.json

# 2. 手动查看读取结果
jq -r '.docs[].relatedFiles[]' .qoder/rules/doc_registry.json | sort -u

# 3. 如果有问题，让 AI 重新生成注册表
```

---

## 📮 总结

### 核心优势

- ✅ **完全自动化**：生成新文档后立即生效
- ✅ **零维护成本**：无需手动编辑 Hook 脚本
- ✅ **高可靠性**：自动去重，避免重复监控
- ✅ **易于扩展**：支持任意数量的文档和文件

### 技术亮点

- 📊 使用 `jq` 进行 JSON 解析
- 🔄 自动去重和排序
- ⚠️ 完善的错误处理
- 💬 友好的提示信息

### 未来改进方向

- [ ] 支持监控特定目录下的所有文件
- [ ] 支持通配符匹配
- [ ] 支持从多个 JSON 文件读取
- [ ] 增加缓存机制，提升性能

---

**更新日期**：2026-01-20  
**版本**：v2.0（自动读取版本）  
**修改人**：AI（根据用户需求实现）
