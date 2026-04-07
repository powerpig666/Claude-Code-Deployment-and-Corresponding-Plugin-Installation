# Superpowers 安装与使用指南

## 目录
- [一、背景知识](#一背景知识)
- [二、安装准备](#二安装准备)
- [三、安装步骤](#三安装步骤)
- [四、Skills 介绍](#四skills-介绍)
- [五、使用指南](#五使用指南)
- [六、常见问题](#六常见问题)
- [七、参考资源](#七参考资源)

---

## 一、背景知识

### 1.1 什么是 Superpowers？

Superpowers 是 Trae IDE 的增强技能包，为开发者提供一系列强大的 AI 辅助开发功能，大幅提升开发效率。

### 1.2 为什么使用 Superpowers？

- **专业技能**：提供多种专业技能代理
- **自动化工作流**：自动化完成复杂开发任务
- **无缝集成**：与 Trae IDE 深度集成
- **持续更新**：技能库持续扩展和优化

### 1.3 核心功能

- **代码检测工程师**：代码质量检查和优化建议
- **代码优化工程师**：性能分析和代码优化
- **UI/UX 设计**：专业的界面设计支持
- **搜索代理**：智能代码库搜索和文档查找
- **文案分析优化**：文案分析和改进

### 1.4 系统要求

| 项目 | 要求 |
|-----|------|
| IDE | Trae IDE 最新版本 |
| 操作系统 | Windows 10+/macOS 11+/Linux |
| 内存 | 8GB+ RAM |
| 网络 | 稳定的互联网连接 |

---

## 二、安装准备

### 2.1 前置条件

1. **Trae IDE**
   - 确保已安装最新版本的 Trae IDE
   - 如未安装，请先下载安装

2. **网络环境**
   - 确保能够访问 GitHub 和相关资源
   - 国内用户可能需要配置网络

3. **Git（可选）**
   - 如需从 GitHub 克隆配置，需要安装 Git

### 2.2 配置文件准备

Superpowers 配置主要包括：
- Skills 配置文件
- 代理设置
- 模型配置

---

## 三、安装步骤

### 3.1 Trae IDE 环境下安装

#### 步骤 1：获取配置文件

访问 GitHub 仓库：
https://github.com/powerpig666/trae-superpowers-config

#### 步骤 2：下载或克隆配置

**方式一：直接下载**
1. 访问 GitHub 仓库
2. 点击 "Code" → "Download ZIP"
3. 解压到本地目录

**方式二：Git 克隆**
```bash
git clone https://github.com/powerpig666/trae-superpowers-config.git
```

#### 步骤 3：配置 Trae IDE

1. 打开 Trae IDE
2. 进入设置或配置页面
3. 导入 Superpowers 配置
4. 重启 Trae IDE 使配置生效

#### 步骤 4：验证安装

1. 在 Trae IDE 中查看 Skills 面板
2. 确认 Superpowers Skills 已加载
3. 尝试调用一个 Skill 测试功能

### 3.2 Linux 环境部署

#### 步骤 1：准备环境

确保系统已安装：
- Node.js (推荐 v18+)
- npm 或 pnpm
- Git

#### 步骤 2：克隆仓库

```bash
git clone https://github.com/powerpig666/trae-superpowers-config.git
cd trae-superpowers-config
```

#### 步骤 3：安装依赖

```bash
pnpm install
```

#### 步骤 4：配置环境变量

创建 `.env` 文件：
```
API_KEY=your-api-key
MODEL_CONFIG=your-model-config
```

#### 步骤 5：启动服务

```bash
pnpm dev
```

---

## 四、Skills 介绍

### 4.1 内置 Skills 列表

#### search（搜索代理）

**功能**：智能搜索代码库、文档和相关资源

**适用场景**：
- 查找特定代码片段
- 搜索文档和注释
- 理解代码库结构
- 定位相关文件

**使用示例**：
```
使用 search skill 查找项目中的用户认证相关代码
```

#### code-detection-engineer（代码检测工程师）

**功能**：检查代码质量、发现潜在 bug、提供优化建议

**检测内容**：
- 语法错误和潜在 bug
- 代码风格问题
- 性能问题
- 安全漏洞
- 最佳实践遵循情况

**使用示例**：
```
使用 code-detection-engineer skill 检查我刚写的排序算法
```

#### code-optimization-engineer（代码优化工程师）

**功能**：分析并优化代码性能、可读性和可维护性

**优化方向**：
- 算法效率优化
- 代码结构优化
- 内存使用优化
- 代码复用提升

**使用示例**：
```
使用 code-optimization-engineer skill 优化这个循环，让它运行更快
```

#### ui-ux-pro-max（UI/UX 设计）

**功能**：专业的用户界面和用户体验设计支持

**能力范围**：
- 界面设计建议
- 组件选择和布局
- 响应式设计方案
- 暗色/亮色主题适配
- 交互体验优化

**使用示例**：
```
使用 ui-ux-pro-max skill 帮我设计一个现代化的登录页面
```

#### copy-analyzer-optimizer（文案分析优化）

**功能**：分析文案内容，识别问题并优化表达

**适用场景**：
- 文档编写优化
- 提示词改进
- 用户提示语优化
- 技术文档润色

**使用示例**：
```
使用 copy-analyzer-optimizer skill 帮我优化这段产品说明文案
```

### 4.2 Skill 调用方式

#### 方式一：直接调用

在对话中直接说明要使用的 Skill：

```
使用 search skill 帮我查找数据库连接相关的代码
```

#### 方式二：系统自动选择

描述任务，系统会自动选择合适的 Skill：

```
帮我检查这段代码有没有问题
```

#### 方式三：多 Skill 协作

复杂任务可以调用多个 Skill 协作完成：

```
先使用 search skill 查找相关代码，然后用 code-detection-engineer 检查问题
```

---

## 五、使用指南

### 5.1 基础使用流程

#### 步骤 1：识别任务类型

确定你需要完成的任务类型：
- 代码搜索 → search
- 代码检查 → code-detection-engineer
- 代码优化 → code-optimization-engineer
- UI 设计 → ui-ux-pro-max
- 文案优化 → copy-analyzer-optimizer

#### 步骤 2：描述任务

清晰、具体地描述你的需求：
- 提供必要的上下文
- 说明期望的结果
- 给出相关约束条件

**不好的示例**：
```
帮我写点代码
```

**好的示例**：
```
使用 search skill 查找项目中所有处理用户登录的代码文件，包括：
1. 前端登录组件
2. 后端 API 接口
3. 认证中间件
```

#### 步骤 3：执行任务

Skill 会自动执行任务并返回结果。

#### 步骤 4：迭代优化

根据结果持续优化需求：
- 提出修改意见
- 补充更多信息
- 调整任务方向

### 5.2 最佳实践

#### 1. 提供充分上下文

在请求中包含：
- 相关代码片段
- 项目结构信息
- 技术栈说明
- 已有尝试和结果

#### 2. 分解复杂任务

大任务拆分为小步骤：
```
第一步：使用 search skill 查找相关代码
第二步：使用 code-detection-engineer 检查问题
第三步：使用 code-optimization-engineer 优化代码
```

#### 3. 使用明确的指令

避免模糊的描述：

**模糊**：
```
帮我看看这个文件
```

**明确**：
```
请使用 code-detection-engineer skill 检查 src/utils/helpers.ts 文件，特别关注：
1. 错误处理是否完善
2. 类型定义是否正确
3. 有没有性能问题
```

#### 4. 善用示例

提供输入输出示例：
```
我需要一个函数，输入是 [1, 2, 3, 4, 5]，输出是 [2, 4, 6, 8, 10]
```

### 5.3 实用场景示例

#### 场景 1：新项目开发

```
使用 ui-ux-pro-max skill 设计一个任务管理应用的主界面，要求：
1. 现代化设计风格
2. 支持暗色模式
3. 响应式布局
4. 使用 Tailwind CSS + shadcn/ui
```

#### 场景 2：代码审查

```
我刚完成了一个新功能的开发，请使用 code-detection-engineer skill 全面检查：
[粘贴代码]

请检查：
1. 语法和逻辑错误
2. 代码风格问题
3. 潜在的性能问题
4. 安全隐患
```

#### 场景 3：文档编写

```
使用 copy-analyzer-optimizer skill 帮我优化这段 API 文档：

[原始文档内容]

要求：
1. 结构更清晰
2. 表达更准确
3. 易于理解
4. 符合技术文档规范
```

---

## 六、常见问题

### 6.1 安装问题

**Q: Superpowers 安装后无法使用？**

A: 排查步骤：
1. 确认 Trae IDE 版本是否兼容
2. 检查配置文件是否正确导入
3. 重启 Trae IDE
4. 查看日志中的错误信息

**Q: 如何更新 Superpowers？**

A: 更新步骤：
1. 从 GitHub 拉取最新配置
2. 在 Trae IDE 中重新导入配置
3. 重启 IDE 生效

### 6.2 使用问题

**Q: 如何选择合适的 Skill？**

A: 选择指南：
- 需要搜索代码或文档 → search
- 需要检查代码质量 → code-detection-engineer
- 需要优化代码性能 → code-optimization-engineer
- 需要 UI/UX 设计 → ui-ux-pro-max
- 需要文案优化 → copy-analyzer-optimizer

**Q: Skill 执行时间很长怎么办？**

A: 优化建议：
1. 缩小任务范围
2. 提供更精确的指令
3. 减少需要处理的代码量
4. 检查网络连接

### 6.3 技术问题

**Q: 可以自定义 Skill 吗？**

A: 取决于具体配置，参考：
- GitHub 仓库文档
- Trae IDE Skill 开发指南

**Q: 支持哪些编程语言？**

A: Superpowers Skills 支持主流编程语言：
- Python
- JavaScript / TypeScript
- Java
- Go
- Rust
- 等等

---

## 七、参考资源

### 7.1 视频教程

- **Superpowers 流程及在 Claude Code 安装使用**: https://www.bilibili.com/video/BV11urFBrEc4/

### 7.2 GitHub 资源

- **trae-superpowers-config**: https://github.com/powerpig666/trae-superpowers-config

### 7.3 中文教程

- **CSDN Skills 使用指南**: https://blog.csdn.net/qmdxjack/article/details/157282067
- **CSDN OpenCode 和 TRAE 使用 Superpowers**: https://blog.csdn.net/qq_38006148/article/details/157799200

---

## 附录

### Skill 速查表

| Skill 名称 | 功能 | 适用场景 |
|-----------|------|---------|
| search | 智能搜索 | 查找代码、文档、理解项目结构 |
| code-detection-engineer | 代码检测 | 代码审查、Bug 发现、质量检查 |
| code-optimization-engineer | 代码优化 | 性能优化、代码重构、可维护性提升 |
| ui-ux-pro-max | UI/UX 设计 | 界面设计、主题适配、交互优化 |
| copy-analyzer-optimizer | 文案优化 | 文档润色、提示词优化、文案改进 |

### 提示词模板

#### Search Skill
```
使用 search skill 查找 [描述要查找的内容]，包括：
1. [相关文件1]
2. [相关文件2]
3. [相关内容]
```

#### Code Detection Skill
```
使用 code-detection-engineer skill 检查以下代码：
[代码]

请重点关注：
1. [关注点1]
2. [关注点2]
```

#### UI/UX Skill
```
使用 ui-ux-pro-max skill 设计 [描述需求]，要求：
1. [要求1]
2. [要求2]
3. [技术栈]
```

### 更新日志

- **v1.0** - 初始版本，完整的 Superpowers 安装和使用指南
