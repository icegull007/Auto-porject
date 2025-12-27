# 详细使用指南

## 🎯 完整工作流程

### 第一步：准备需求输入

创建 `docs/requirements-input.txt` 文件，描述你的业务需求：

```
项目：在线待办事项管理系统

功能需求：
1. 用户注册和登录
2. 创建、编辑、删除待办事项
3. 标记待办事项为完成
4. 按日期和状态筛选待办事项

技术要求：
- 前端使用 React + TypeScript
- 后端使用 Node.js + Express
- 数据库使用 PostgreSQL
```

### 第二步：生成需求文档

```powershell
npm run generate-requirements
```

这会创建 `docs/requirements.md`，你需要：
1. 打开文件
2. 根据模板填写详细信息
3. 在 Cursor 中使用 Claude 帮助完善：
   ```
   请帮我完善这个需求文档，添加更详细的用户故事和验收标准
   ```

### 第三步：生成技术方案

```powershell
npm run generate-tech-plan
```

这会创建 `docs/tech-plan.md`，你需要：
1. 选择具体的技术栈
2. 设计系统架构
3. 在 Cursor 中使用 Claude 帮助设计：
   ```
   根据需求文档，帮我设计一个可扩展的系统架构，
   包括前端、后端、数据库和API设计
   ```

### 第四步：生成任务清单

```powershell
npm run generate-tasks
```

这会创建 `docs/tasks.md`，你需要：
1. 将技术方案分解为具体任务
2. 设置任务优先级和依赖关系
3. 在 Cursor 中使用 Claude 帮助分解：
   ```
   请将技术方案中的用户认证模块分解为具体的开发任务，
   包括子任务、预估工时和验收标准
   ```

### 第五步：使用 Claude 生成代码

#### 5.1 初始化项目

在 Cursor 中打开项目，使用 Claude 初始化项目结构：

```
请帮我初始化一个 Node.js + Express + TypeScript 项目，
包括：
1. 项目配置文件（tsconfig.json, package.json）
2. 基础目录结构
3. ESLint 和 Prettier 配置
4. 基础的 Express 服务器代码
```

#### 5.2 逐个任务实现

对于 `docs/tasks.md` 中的每个任务：

1. **阅读任务描述**
   - 打开 `docs/tasks.md`
   - 找到要实现的任务（例如：任务 2.1 用户认证模块）

2. **使用 Claude 生成代码**
   - 选中任务描述
   - 按 `Ctrl + L` 打开聊天面板
   - 输入：
     ```
     请根据 docs/tech-plan.md 中的技术方案，实现这个任务。
     要求：
     - 使用 TypeScript
     - 遵循 .cursorrules 中的代码规范
     - 添加类型定义
     - 包含单元测试
     ```

3. **审查和优化代码**
   - 检查生成的代码
   - 使用 `Ctrl + K` 进行内联编辑优化
   - 运行测试确保功能正常

4. **提交代码**
   ```powershell
   git add .
   git commit -m "feat: 实现用户认证模块"
   ```

## 💡 Claude 提示词示例

### 生成 API 路由

```
根据 tech-plan.md 中的 API 设计，创建用户相关的 RESTful API 路由：
- POST /api/users/register - 用户注册
- POST /api/users/login - 用户登录
- GET /api/users/:id - 获取用户信息

使用 Express + TypeScript，包含：
- 请求验证
- 错误处理
- 类型定义
```

### 生成数据库模型

```
根据 tech-plan.md 中的数据库设计，使用 Prisma 创建用户表模型。
包括字段：
- id (UUID, 主键)
- email (String, 唯一)
- password_hash (String)
- created_at (DateTime)
- updated_at (DateTime)
```

### 生成前端组件

```
根据 tech-plan.md 中的前端设计，创建用户登录页面组件。
使用 React + TypeScript + Tailwind CSS，包括：
- 表单验证
- 错误提示
- 加载状态
- 响应式设计
```

### 优化代码

```
请优化这段代码：
1. 提高性能
2. 改善可读性
3. 添加错误处理
4. 遵循最佳实践
```

## 🔍 调试技巧

### 1. 使用 Claude 解释错误

当遇到错误时，选中错误信息，使用 Claude：
```
这个错误是什么意思？如何修复？
```

### 2. 使用 Claude 审查代码

选中代码，使用 Claude：
```
请审查这段代码，找出潜在的问题和改进点
```

### 3. 使用 Claude 编写测试

```
为这个函数编写单元测试，覆盖所有分支
```

## 📊 进度跟踪

在 `docs/tasks.md` 中：
1. 完成任务后，勾选对应的复选框 `[x]`
2. 更新进度跟踪部分
3. 记录遇到的问题和解决方案

## 🚀 最佳实践

1. **分步骤实现**
   - 不要一次性生成整个模块
   - 先实现核心功能，再添加次要功能

2. **及时测试**
   - 每完成一个功能就进行测试
   - 使用 Claude 帮助编写测试用例

3. **持续优化**
   - 定期使用 Claude 审查代码
   - 重构重复代码
   - 优化性能瓶颈

4. **文档同步**
   - 代码变更后及时更新文档
   - 使用 Claude 帮助生成 API 文档

5. **版本控制**
   - 每个功能完成后立即提交
   - 使用语义化提交信息
   - 定期创建标签

## 🎓 学习资源

- [Cursor 官方文档](https://docs.cursor.com/)
- [Claude API 文档](https://docs.anthropic.com/)
- [TypeScript 文档](https://www.typescriptlang.org/docs/)
- [Express 文档](https://expressjs.com/)

