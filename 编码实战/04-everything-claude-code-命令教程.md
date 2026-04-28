# 📘 第四阶段：everything-claude-code 命令教程

> **培训阶段**：第四阶段 - 插件开发与扩展
> **目标**：掌握 140K+ stars 的 Claude Code 终极配置集合
> **预计用时**：2-3 小时

---

## 📋 学习目标清单

完成本教程后，你将能够：

1. **安装 everything-claude-code**：掌握插件市场安装和手动安装两种方式
2. **使用 10 个核心命令**：熟练使用 plan、code-review、verify、tdd 等核心命令
3. **构建标准工作流**：掌握日常开发、Bug 修复的完整工作流
4. **使用高级功能**：掌握 checkpoint、e2e、quality-gate 等高级功能
5. **配置自定义规则**：根据项目需求自定义规则和命令
6. **排查插件问题**：诊断和解决命令找不到、执行失败等问题
7. **集成到 CI/CD**：将技能包集成到持续集成和部署流程中

---

## 一、安装

### 1.1 方式 1：插件市场安装（推荐）

```
/plugin marketplace add https://github.com/affaan-m/everything-claude-code
/plugin install everything-claude-code@everything-claude-code
```

### 1.2 方式 2：手动安装

```bash
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code
mkdir -p ~/.claude/rules
cp -R rules/common ~/.claude/rules/
cp -R rules/typescript ~/.claude/rules/
```

---

## 二、最常用的 10 个命令

| 序号 | 命令 | 用途 | 阶段 |
|------|------|------|------|
| 1 | `/everything-claude-code:plan` | 需求规划 | 开始前 |
| 2 | `/everything-claude-code:code-review` | 安全 + 质量审查 | 提交前 |
| 3 | `/everything-claude-code:verify` | 运行测试验证 | 修改后 |
| 4 | `/everything-claude-code:build-fix` | 修复构建错误 | 构建失败时 |
| 5 | `/everything-claude-code:checkpoint` | 保存检查点 | 分步开发时 |
| 6 | `/everything-claude-code:tdd` | 测试驱动开发 | 开发中 |
| 7 | `/everything-claude-code:e2e` | 端到端测试 | 完成后 |
| 8 | `/everything-claude-code:quality-gate` | 完整质量检查 | 合并前 |
| 9 | `/everything-claude-code:refactor-clean` | 清理技术债 | 迭代后 |
| 10 | `/everything-claude-code:learn` | 提取可复用模式 | 经验沉淀 |

---

## 三、标准工作流

### 3.1 日常开发

```
1. /everything-claude-code:plan "新功能描述"        ← 先规划
2. /everything-claude-code:tdd "具体实现"            ← 测试驱动开发
3. /everything-claude-code:verify                    ← 验证通过
4. /everything-claude-code:code-review               ← 代码审查
5. /everything-claude-code:quality-gate              ← 质量门检查
6. /everything-claude-code:checkpoint create "完成"  ← 保存检查点
```

### 3.2 Bug 修复

```
1. /everything-claude-code:build-fix                 ← 自动修复
2. /everything-claude-code:verify                    ← 验证修复
3. /everything-claude-code:checkpoint create "bugfix"← 保存
```

---

## 四、命令详解

### 4.1 /plan - 需求规划
- **作用**：分析需求，拆解实现步骤，评估技术风险
- **使用场景**：开始任何新功能前
- **输出**：详细的实现计划和技术方案

### 4.2 /code-review - 代码审查
- **作用**：扫描代码变更，检查安全漏洞和质量问题
- **使用场景**：提交代码前、发起 PR 前
- **输出**：分类的审查报告（严重、警告、建议）

### 4.3 /verify - 验证
- **作用**：运行项目测试，确保无破坏
- **使用场景**：每次修改后、创建 checkpoint 前
- **输出**：测试通过/失败报告

### 4.4 /tdd - 测试驱动开发
- **作用**：先写测试，再写实现，确保测试通过
- **使用场景**：开发核心逻辑、API 接口
- **输出**：测试用例和实现代码

### 4.5 /checkpoint - 检查点
- **作用**：保存当前进度，方便回退
- **使用场景**：功能分步开发、可能需要回退时
- **输出**：git stash 或 commit，记录到 .claude/checkpoints.log

---

## 五、高级功能

### 5.1 /e2e - 端到端测试
- 使用 Playwright 生成用户流程测试
- 执行跨浏览器测试
- 失败时自动截图、录像、保存 trace

### 5.2 /quality-gate - 质量门
- 运行完整质量检查链
- lint + 测试 + 安全扫描 + 代码复杂度
- 生成通过/失败报告

### 5.3 /learn - 经验沉淀
- 从当前会话中提取可复用模式
- 自动生成新的 SKILL.md 文件
- 保存到 skills 目录，下次自动使用

---

## 🎯 实操练习

### 练习 1：安装插件（30 分钟）
**目标**：安装 everything-claude-code 插件。
**步骤**：
1. 使用插件市场或手动安装
2. 验证安装成功
3. 尝试使用 /plan 命令
**验收标准**：能使用 /everything-claude-code:plan 命令。

### 练习 2：使用核心命令（45 分钟）
**目标**：尝试 plan、code-review、verify 命令。
**步骤**：
1. 创建一个新功能
2. 使用 /plan 规划
3. 使用 /tdd 实现
4. 使用 /verify 验证
**验收标准**：能正确使用并理解输出。

### 练习 3：完整工作流（45 分钟）
**目标**：使用标准工作流完成一个功能开发。
**步骤**：
1. 按照标准工作流执行
2. 使用 /checkpoint 保存进度
3. 使用 /quality-gate 检查质量
**验收标准**：能按流程执行并通过质量检查。

### 练习 4：经验沉淀（30 分钟）
**目标**：使用 /learn 提取可复用模式。
**步骤**：
1. 完成一个复杂任务
2. 使用 /learn 提取模式
3. 验证新技能生成
**验收标准**：能生成新技能并自动使用。

---

## ✅ 考核验证清单

| 序号 | 考核点 | 验证方法 | 合格标准 |
|------|--------|---------|---------|
| 1 | 插件安装 | 安装并验证 | 能正常使用 |
| 2 | 核心命令 | 使用 5 个以上命令 | 能正确使用 |
| 3 | 工作流 | 按标准流程开发 | 流程完整 |
| 4 | 质量检查 | 通过 quality-gate | 检查通过 |
| 5 | 经验沉淀 | 使用 learn 提取模式 | 能生成技能 |
| 6 | 高级功能 | 使用 e2e、checkpoint | 功能正常 |
| 7 | 问题排查 | 模拟命令找不到 | 能修复 |

---

## 🔍 常见问题排查

### Q1: 命令找不到？
**A:** 确认插件已正确安装，或使用短形式 `/plan`（手动安装后）。

### Q2: verify 失败怎么办？
**A:** 检查项目测试配置，确保测试能正常运行。

### Q3: 如何使用 checkpoint？
**A:** `/everything-claude-code:checkpoint create "描述"` 保存当前进度。

### Q4: 质量检查不通过怎么办？
**A:** 查看质量报告，修复问题后重新运行 /quality-gate。

### Q5: 如何自定义规则？
**A:** 编辑 ~/.claude/rules/ 目录下的规则文件。

### Q6: 插件更新后不生效？
**A:** 重启 Claude Code，或重新安装插件。

### Q7: 如何查看命令帮助？
**A:** 使用 `/help` 或直接输入命令不带参数查看帮助。

---

## 📝 培训记录表

| 项目 | 内容 |
|------|------|
| **培训阶段** | 第四阶段：插件开发与扩展 |
| **培训模块** | everything-claude-code 命令教程 |
| **培训时长** | 2-3 小时 |
| **培训日期** | ____年____月____日 |
| **培训讲师** | ____________________ |
| **学员姓名** | ____________________ |

### 学习进度记录

| 时间 | 学习内容 | 完成状态 | 讲师签字 |
|------|---------|---------|---------|
| 第 1 小时 | 安装 + 核心命令 | ☐ 未完成 ☐ 已完成 | ________ |
| 第 2 小时 | 标准工作流 + 高级功能 | ☐ 未完成 ☐ 已完成 | ________ |
| 第 3 小时 | 实操练习 + 经验沉淀 | ☐ 未完成 ☐ 已完成 | ________ |

### 考核结果

| 考核项 | 得分 | 备注 |
|--------|------|------|
| 实操练习 1 | ____/25 | |
| 实操练习 2 | ____/25 | |
| 实操练习 3 | ____/25 | |
| 实操练习 4 | ____/25 | |
| **总分** | **____/100** | |

### 签字确认

| 角色 | 签字 | 日期 |
|------|------|------|
| 学员 | ____________________ | ____年____月____日 |
| 讲师 | ____________________ | ____年____月____日 |
| 主管 | ____________________ | ____年____月____日 |
