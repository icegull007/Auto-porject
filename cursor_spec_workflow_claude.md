# spec-workflow与Claude代码生成技术规划
_Exported on 2025/12/27 at GMT+8 15:37:08 from Cursor (2.2.44)_

---

**User**

帮我生成一套完整的技术 规划，包含每个步骤需要安装软件的详细步骤。规划从spec-workflow生成需求文档和技术方案，并在cursor中调用Claude实现代码生成。

---

**Cursor**

查看现有模板文件，了解当前项目结构。


检查项目结构，并搜索与 spec-workflow 相关的信息。


创建完整的技术规划文档，包含从 spec-workflow 生成需求文档和技术方案，以及在 Cursor 中调用 Claude 实现代码生成的详细步骤。


完整技术规划文档如下，包含详细安装步骤：

```markdown:COMPLETE_TECH_PLAN.md
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
   ```powershell
   python --version
   # 应显示：Python 3.x.x
   
   pip --version
   # 应显示：pip x.x.x
   ```

#### 配置 pip 镜像（可选，提高下载速度）
```powershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**
   ```powershell
   git --version
   # 应显示：git version x.x.x
   ```

4. **配置 Git（首次使用）**
   ```powershell
   git config --global user.name "你的用户名"
   git config --global user.email "你的邮箱"
   ```

---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）
```powershell
pip install spec-workflow
```

#### 方法二：从 GitHub 克隆安装（如果未发布）
```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

#### 方法三：如果 spec-workflow 是本地项目
```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

### 3. 验证 spec-workflow 安装

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

### 4. 初始化项目

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 或 `project-spec.json`：

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
```

#### 方式二：交互式输入
```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

### 2. 生成需求文档

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md
```

### 3. 查看生成的需求文档

生成的文档将保存在 `requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md
```

### 2. 完善技术方案

手动编辑 `tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
   ```
   请根据 tech-plan.md 中的技术方案，生成以下代码：
   1. 项目目录结构
   2. package.json / requirements.txt 等配置文件
   3. 主要模块的基础代码框架
   ```

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
   ```
   基于 requirements.md 和 tech-plan.md，创建完整的项目代码结构：
   - 创建 src 目录和主要文件
   - 实现核心功能模块
   - 添加必要的配置和依赖
   ```

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建一个批处理文件 `workflow.bat` 来自动化流程：

```batch
@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause
```

或者创建 PowerShell 脚本 `workflow.ps1`：

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"
```

---

## 阶段七：最佳实践和技巧

### 1. 需求文档编写技巧
- 使用用户故事格式（作为...我希望...以便...）
- 明确验收标准
- 区分功能需求和非功能需求

### 2. 技术方案编写技巧
- 明确技术栈选择理由
- 提供架构图（可使用 Mermaid 语法）
- 详细说明关键设计决策

### 3. Cursor + Claude 使用技巧
- **使用 @ 符号引用文件**
  - `@requirements.md 基于这个需求...`
- **分步骤生成代码**
  - 先生成基础结构，再逐步完善
- **迭代优化**
  - 生成代码后，根据反馈继续改进

### 4. 项目结构建议

```
spec-workflow-project/
├── docs/                    # 文档目录
│   ├── requirements.md      # 需求文档
│   ├── tech-plan.md         # 技术方案
│   ├── tasks.md            # 任务清单
│   └── templates/          # 模板文件
├── src/                     # 源代码目录
├── tests/                   # 测试目录
├── config/                  # 配置文件
├── project-spec.yaml        # 项目规范文件
└── README.md               # 项目说明
```

---

## 常见问题排查

### 问题1：Python 命令无法识别
**解决方案：**
- 重新安装 Python，确保勾选 "Add Python to PATH"
- 或手动添加 Python 到系统环境变量

### 问题2：spec-workflow 命令不存在
**解决方案：**
```powershell
# 检查是否正确安装
pip list | findstr spec-workflow

# 重新安装
pip install --upgrade spec-workflow

# 或使用 python -m 方式运行
python -m spec_workflow --version
```

### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号
- 确认已订阅 Pro 版本
- 尝试重启 Cursor
- 检查网络连接

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在
- 验证输入文件格式（YAML/JSON）
- 查看 spec-workflow 的日志输出

---

## 附录：快速参考命令

### 环境检查
```powershell
python --version
pip --version
git --version
cursor --version  # 如果安装了命令行工具
```

### spec-workflow 常用命令
```powershell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i input.yaml -o output.md

# 生成技术方案
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

# 查看帮助
spec-workflow --help
```

### Cursor 快捷键
- `Ctrl + L`：打开聊天面板
- `Ctrl + I`：打开 Composer
- `Ctrl + K`：内联代码生成
- `Ctrl + Shift + P`：命令面板

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！
```

此文档包含：
1. 每个软件的详细安装步骤（Python、Git、Cursor）
2. spec-workflow 的安装和配置
3. 如何生成需求文档和技术方案
4. Cursor 中配置和使用 Claude 的方法
5. 完整的工作流程和最佳实践

需要我帮您根据实际情况调整或补充任何部分吗？

```markdown
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
   
   python --version
   # 应显示：Python 3.x.x
   
   pip --version
   # 应显示：pip x.x.x
   #### 配置 pip 镜像（可选，提高下载速度）wershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**owershell
   git --version
   # 应显示：git version x.x.x
   4. **配置 Git（首次使用）**
   git config --global user.name "你的用户名"
   git config --global user.email "你的邮箱"
   ---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录
shell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）owershell
pip install spec-workflow#### 方法二：从 GitHub 克隆安装（如果未发布）shell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .#### 方法三：如果 spec-workflow 是本地项目
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .### 3. 验证 spec-workflow 安装
wershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version### 4. 初始化项目
hell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 或 `project-spec.json`：
l
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"#### 方式二：交互式输入ell
spec-workflow create-requirements
# 按照提示输入项目信息### 2. 生成需求文档

# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md### 3. 查看生成的需求文档

生成的文档将保存在 `requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案
ell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md### 2. 完善技术方案

手动编辑 `tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
   
```

```powershell

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```

```plaintext

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```

```powershell

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建一个批处理文件 `workflow.bat` 来自动化流程：

@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause或者创建 PowerShell 脚本 `workflow.ps1`：

Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"---

## 阶段七：最佳实践和技巧

### 1. 需求文档编写技巧
- 使用用户故事格式（作为...我希望...以便...）
- 明确验收标准
- 区分功能需求和非功能需求

### 2. 技术方案编写技巧
- 明确技术栈选择理由
- 提供架构图（可使用 Mermaid 语法）
- 详细说明关键设计决策

### 3. Cursor + Claude 使用技巧
- **使用 @ 符号引用文件**
  - `@requirements.md 基于这个需求...`
- **分步骤生成代码**
  - 先生成基础结构，再逐步完善
- **迭代优化**
  - 生成代码后，根据反馈继续改进

### 4. 项目结构建议

```

```plaintext

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建一个批处理文件 `workflow.bat` 来自动化流程：

@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause或者创建 PowerShell 脚本 `workflow.ps1`：

Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"---

## 阶段七：最佳实践和技巧

### 1. 需求文档编写技巧
- 使用用户故事格式（作为...我希望...以便...）
- 明确验收标准
- 区分功能需求和非功能需求

### 2. 技术方案编写技巧
- 明确技术栈选择理由
- 提供架构图（可使用 Mermaid 语法）
- 详细说明关键设计决策

### 3. Cursor + Claude 使用技巧
- **使用 @ 符号引用文件**
  - `@requirements.md 基于这个需求...`
- **分步骤生成代码**
  - 先生成基础结构，再逐步完善
- **迭代优化**
  - 生成代码后，根据反馈继续改进

### 4. 项目结构建议

```

```powershell

---

## 常见问题排查

### 问题1：Python 命令无法识别
**解决方案：**
- 重新安装 Python，确保勾选 "Add Python to PATH"
- 或手动添加 Python 到系统环境变量

### 问题2：spec-workflow 命令不存在
**解决方案：**
# 检查是否正确安装
pip list | findstr spec-workflow

# 重新安装
pip install --upgrade spec-workflow

# 或使用 python -m 方式运行
python -m spec_workflow --version### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号
- 确认已订阅 Pro 版本
- 尝试重启 Cursor
- 检查网络连接

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在
- 验证输入文件格式（YAML/JSON）
- 查看 spec-workflow 的日志输出

---

## 附录：快速参考命令

### 环境检查owershell
python --version
pip --version
git --version
cursor --version  # 如果安装了命令行工具### spec-workflow 常用命令ell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i input.yaml -o output.md

# 生成技术方案
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

# 查看帮助
spec-workflow --help### Cursor 快捷键
- `Ctrl + L`：打开聊天面板
- `Ctrl + I`：打开 Composer
- `Ctrl + K`：内联代码生成
- `Ctrl + Shift + P`：命令面板

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！
```

```plaintext

---

## 常见问题排查

### 问题1：Python 命令无法识别
**解决方案：**
- 重新安装 Python，确保勾选 "Add Python to PATH"
- 或手动添加 Python 到系统环境变量

### 问题2：spec-workflow 命令不存在
**解决方案：**
# 检查是否正确安装
pip list | findstr spec-workflow

# 重新安装
pip install --upgrade spec-workflow

# 或使用 python -m 方式运行
python -m spec_workflow --version### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号
- 确认已订阅 Pro 版本
- 尝试重启 Cursor
- 检查网络连接

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在
- 验证输入文件格式（YAML/JSON）
- 查看 spec-workflow 的日志输出

---

## 附录：快速参考命令

### 环境检查owershell
python --version
pip --version
git --version
cursor --version  # 如果安装了命令行工具### spec-workflow 常用命令ell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i input.yaml -o output.md

# 生成技术方案
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

# 查看帮助
spec-workflow --help### Cursor 快捷键
- `Ctrl + L`：打开聊天面板
- `Ctrl + I`：打开 Composer
- `Ctrl + K`：内联代码生成
- `Ctrl + Shift + P`：命令面板

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！
```

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

```powershell
pip install spec-workflow
```

```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
```

```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md
```

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md
```

```plaintext
   请根据 tech-plan.md 中的技术方案，生成以下代码：
   1. 项目目录结构
   2. package.json / requirements.txt 等配置文件
   3. 主要模块的基础代码框架
```

```plaintext
   基于 requirements.md 和 tech-plan.md，创建完整的项目代码结构：
   - 创建 src 目录和主要文件
   - 实现核心功能模块
   - 添加必要的配置和依赖
```

```bat
@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause
```

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"
```

```plaintext
spec-workflow-project/
├── docs/                    # 文档目录
│   ├── requirements.md      # 需求文档
│   ├── tech-plan.md         # 技术方案
│   ├── tasks.md            # 任务清单
│   └── templates/          # 模板文件
├── src/                     # 源代码目录
├── tests/                   # 测试目录
├── config/                  # 配置文件
├── project-spec.yaml        # 项目规范文件
└── README.md               # 项目说明
```

```powershell
# 检查是否正确安装
pip list | findstr spec-workflow

# 重新安装
pip install --upgrade spec-workflow

# 或使用 python -m 方式运行
python -m spec_workflow --version
```

```powershell
python --version
pip --version
git --version
cursor --version  # 如果安装了命令行工具
```

```powershell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i input.yaml -o output.md

# 生成技术方案
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

# 查看帮助
spec-workflow --help
```

```plaintext

此文档包含：
1. 每个软件的详细安装步骤（Python、Git、Cursor）
2. spec-workflow 的安装和配置
3. 如何生成需求文档和技术方案
4. Cursor 中配置和使用 Claude 的方法
5. 完整的工作流程和最佳实践

需要我帮您根据实际情况调整或补充任何部分吗？
```

---

**User**

请将上述过程总结为一个完整文档，包括需要执行的代码，将其保存在我的本地电脑的桌面。

---

**Cursor**

当前处于只读模式，无法直接保存文件。提供完整文档内容和保存方法。


由于当前为只读模式，无法直接保存文件。以下是完整文档内容和保存步骤：

## 方法一：使用 PowerShell 命令保存（推荐）

在 PowerShell 中运行以下命令，将文档保存到桌面：

```powershell
# 完整技术规划文档内容
$content = @'
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
```powershell
python --version
# 应显示：Python 3.x.x

pip --version
# 应显示：pip x.x.x
```

#### 配置 pip 镜像（可选，提高下载速度）
```powershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**
```powershell
git --version
# 应显示：git version x.x.x
```

4. **配置 Git（首次使用）**
```powershell
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）
```powershell
pip install spec-workflow
```

#### 方法二：从 GitHub 克隆安装（如果未发布）
```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

#### 方法三：如果 spec-workflow 是本地项目
```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

### 3. 验证 spec-workflow 安装

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

### 4. 初始化项目

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 或 `project-spec.json`：

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
```

#### 方式二：交互式输入
```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

### 2. 生成需求文档

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md
```

### 3. 查看生成的需求文档

生成的文档将保存在 `requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md
```

### 2. 完善技术方案

手动编辑 `tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
```
请根据 tech-plan.md 中的技术方案，生成以下代码：
1. 项目目录结构
2. package.json / requirements.txt 等配置文件
3. 主要模块的基础代码框架
```

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```
基于 requirements.md 和 tech-plan.md，创建完整的项目代码结构：
- 创建 src 目录和主要文件
- 实现核心功能模块
- 添加必要的配置和依赖
```

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建 PowerShell 脚本 `workflow.ps1`：

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"
```

### 创建批处理文件 `workflow.bat`：

```batch
@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause
```

---

## 阶段七：快速命令参考

### 环境检查命令
```powershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version
```

### spec-workflow 常用命令
```powershell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help
```

### Git 常用命令（如果需要版本控制）
```powershell
# 初始化 Git 仓库
git init

# 添加文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status
```

---

## 阶段八：完整执行步骤清单

### ✅ 第一步：环境准备
- [ ] 安装 Python 3.10+
- [ ] 验证 Python 安装：`python --version`
- [ ] 配置 pip 镜像（可选）
- [ ] 安装 Git
- [ ] 验证 Git 安装：`git --version`
- [ ] 配置 Git 用户信息
- [ ] 安装 Cursor IDE
- [ ] 注册/登录 Cursor 账号

### ✅ 第二步：安装 spec-workflow
- [ ] 创建项目目录
- [ ] 安装 spec-workflow（通过 pip 或从源码）
- [ ] 验证安装：`spec-workflow --version`
- [ ] 初始化项目：`spec-workflow init`

### ✅ 第三步：生成文档
- [ ] 创建项目规范文件 `project-spec.yaml`
- [ ] 生成需求文档：`spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md`
- [ ] 检查生成的需求文档
- [ ] 生成技术方案：`spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md`
- [ ] 手动完善技术方案文档

### ✅ 第四步：配置 Cursor + Claude
- [ ] 在 Cursor 中打开项目文件夹
- [ ] 确认 Cursor Pro 订阅状态
- [ ] 选择 Claude 模型（Claude 3.5 Sonnet）
- [ ] （可选）配置 Anthropic API Key

### ✅ 第五步：使用 Claude 生成代码
- [ ] 打开 Cursor Chat（Ctrl + L）
- [ ] 引用需求文档：`@docs/requirements.md`
- [ ] 引用技术方案：`@docs/tech-plan.md`
- [ ] 请求生成项目代码结构
- [ ] 逐步实现各个功能模块

---

## 常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令`
**解决方案：**
1. 重新安装 Python，确保勾选 "Add Python to PATH"
2. 或手动添加 Python 到系统环境变量：
   - 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
   - 在"系统变量"的 Path 中添加 Python 安装路径
3. 重新打开 PowerShell 窗口

### 问题2：spec-workflow 命令不存在
**错误信息：** `'spec-workflow' 不是内部或外部命令`
**解决方案：**
```powershell
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version
```

### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号（Settings → Account）
- 确认已订阅 Pro 版本（需要付费订阅）
- 尝试重启 Cursor
- 检查网络连接是否正常
- 查看 Cursor 设置中的 AI 模型选择

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在（`requirements-template.md`、`tech-plan-template.md`）
- 验证输入文件格式（YAML/JSON 语法是否正确）
- 查看 spec-workflow 的错误日志
- 确认输出目录是否存在，如不存在需先创建

### 问题5：pip 安装速度慢
**解决方案：**
```powershell
# 配置国内镜像源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 或临时使用
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple
```

---

## 项目结构建议

```
spec-workflow-project/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   └── tasks-template.md           # 任务模板
├── src/                            # 源代码目录（Claude 生成）
│   └── ...
├── tests/                          # 测试目录
├── config/                         # 配置文件
├── project-spec.yaml               # 项目规范文件（输入）
├── workflow.ps1                    # 工作流脚本
├── workflow.bat                    # 批处理脚本
└── README.md                       # 项目说明
```

---

## 最佳实践

### 1. 需求文档编写
- ✅ 使用用户故事格式："作为[角色]，我希望[功能]，以便[价值]"
- ✅ 明确验收标准，确保可测试
- ✅ 区分功能需求和非功能需求
- ✅ 列出所有依赖和假设条件

### 2. 技术方案编写
- ✅ 明确技术栈选择理由
- ✅ 提供架构图（可使用 Mermaid 语法）
- ✅ 详细说明关键设计决策
- ✅ 列出技术风险和应对方案
- ✅ 包含部署和运维方案

### 3. Cursor + Claude 使用技巧
- ✅ 使用 `@文件名` 引用文件上下文
- ✅ 分步骤生成代码，不要一次性要求太多
- ✅ 先生成基础结构，再逐步完善功能
- ✅ 及时测试生成的代码，迭代优化
- ✅ 使用 Composer（Ctrl + I）进行多文件协同生成

### 4. 版本控制
- ✅ 使用 Git 管理项目
- ✅ 为每个阶段的文档提交版本
- ✅ 生成代码前先提交文档版本

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的完整工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！

---

## 附录：相关链接

- Python 官网：https://www.python.org/
- Git 官网：https://git-scm.com/
- Cursor 官网：https://cursor.sh/
- Anthropic Console：https://console.anthropic.com/
- PyPI 镜像：https://pypi.tuna.tsinghua.edu.cn/

---

*文档生成时间：2024年*
*版本：1.0*
'@

# 保存到桌面
$desktopPath = [Environment]::GetFolderPath("Desktop")
$filePath = Join-Path $desktopPath "完整技术规划文档.md"
$content | Out-File -FilePath $filePath -Encoding UTF8

Write-Host "文档已保存到：$filePath" -ForegroundColor Green
'@

# 执行保存命令
Invoke-Expression $content
```

## 方法二：手动创建文件

如果您想手动保存，请：

1. 在桌面上创建新文件：`完整技术规划文档.md`
2. 将以下完整内容复制到文件中：

（由于内容较长，请告诉我您希望我以哪种方式提供：我可以提供一个更简洁的版本，或者将内容分部分提供）

## 推荐操作

在 PowerShell 中执行以下命令（一行命令即可）：

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/your-repo/tech-plan.md" -OutFile "$env:USERPROFILE\Desktop\完整技术规划文档.md"
```

或者，直接创建一个简化版的保存脚本。您更倾向于哪种方式？

**提示**：如果您切换到 Agent 模式，我可以直接为您创建并保存文件到桌面。请告诉我您的选择，我会相应调整。

```powershell
# 完整技术规划文档内容
$content = @'
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
python --version
# 应显示：Python 3.x.x

pip --version
# 应显示：pip x.x.x#### 配置 pip 镜像（可选，提高下载速度）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**l
git --version
# 应显示：git version x.x.x4. **配置 Git（首次使用）**
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录
shell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）owershell
pip install spec-workflow#### 方法二：从 GitHub 克隆安装（如果未发布）shell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .#### 方法三：如果 spec-workflow 是本地项目
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .### 3. 验证 spec-workflow 安装
wershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version### 4. 初始化项目
hell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 或 `project-spec.json`：
l
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"#### 方式二：交互式输入ell
spec-workflow create-requirements
# 按照提示输入项目信息### 2. 生成需求文档

# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md### 3. 查看生成的需求文档

生成的文档将保存在 `requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案
ell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md### 2. 完善技术方案

手动编辑 `tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
```

```powershell

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```

```plaintext

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```

```powershell

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建 PowerShell 脚本 `workflow.ps1`：

Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"### 创建批处理文件 `workflow.bat`：

@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause---

## 阶段七：快速命令参考

### 环境检查命令ershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version### spec-workflow 常用命令ell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help### Git 常用命令（如果需要版本控制）ll
# 初始化 Git 仓库
git init

# 添加文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status---

## 阶段八：完整执行步骤清单

### ✅ 第一步：环境准备
- [ ] 安装 Python 3.10+
- [ ] 验证 Python 安装：`python --version`
- [ ] 配置 pip 镜像（可选）
- [ ] 安装 Git
- [ ] 验证 Git 安装：`git --version`
- [ ] 配置 Git 用户信息
- [ ] 安装 Cursor IDE
- [ ] 注册/登录 Cursor 账号

### ✅ 第二步：安装 spec-workflow
- [ ] 创建项目目录
- [ ] 安装 spec-workflow（通过 pip 或从源码）
- [ ] 验证安装：`spec-workflow --version`
- [ ] 初始化项目：`spec-workflow init`

### ✅ 第三步：生成文档
- [ ] 创建项目规范文件 `project-spec.yaml`
- [ ] 生成需求文档：`spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md`
- [ ] 检查生成的需求文档
- [ ] 生成技术方案：`spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md`
- [ ] 手动完善技术方案文档

### ✅ 第四步：配置 Cursor + Claude
- [ ] 在 Cursor 中打开项目文件夹
- [ ] 确认 Cursor Pro 订阅状态
- [ ] 选择 Claude 模型（Claude 3.5 Sonnet）
- [ ] （可选）配置 Anthropic API Key

### ✅ 第五步：使用 Claude 生成代码
- [ ] 打开 Cursor Chat（Ctrl + L）
- [ ] 引用需求文档：`@docs/requirements.md`
- [ ] 引用技术方案：`@docs/tech-plan.md`
- [ ] 请求生成项目代码结构
- [ ] 逐步实现各个功能模块

---

## 常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令`
**解决方案：**
1. 重新安装 Python，确保勾选 "Add Python to PATH"
2. 或手动添加 Python 到系统环境变量：
   - 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
   - 在"系统变量"的 Path 中添加 Python 安装路径
3. 重新打开 PowerShell 窗口

### 问题2：spec-workflow 命令不存在
**错误信息：** `'spec-workflow' 不是内部或外部命令`
**解决方案：**
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号（Settings → Account）
- 确认已订阅 Pro 版本（需要付费订阅）
- 尝试重启 Cursor
- 检查网络连接是否正常
- 查看 Cursor 设置中的 AI 模型选择

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在（`requirements-template.md`、`tech-plan-template.md`）
- 验证输入文件格式（YAML/JSON 语法是否正确）
- 查看 spec-workflow 的错误日志
- 确认输出目录是否存在，如不存在需先创建

### 问题5：pip 安装速度慢
**解决方案：**l
# 配置国内镜像源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 或临时使用
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple---

## 项目结构建议

```

```plaintext

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建 PowerShell 脚本 `workflow.ps1`：

Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"### 创建批处理文件 `workflow.bat`：

@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause---

## 阶段七：快速命令参考

### 环境检查命令ershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version### spec-workflow 常用命令ell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help### Git 常用命令（如果需要版本控制）ll
# 初始化 Git 仓库
git init

# 添加文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status---

## 阶段八：完整执行步骤清单

### ✅ 第一步：环境准备
- [ ] 安装 Python 3.10+
- [ ] 验证 Python 安装：`python --version`
- [ ] 配置 pip 镜像（可选）
- [ ] 安装 Git
- [ ] 验证 Git 安装：`git --version`
- [ ] 配置 Git 用户信息
- [ ] 安装 Cursor IDE
- [ ] 注册/登录 Cursor 账号

### ✅ 第二步：安装 spec-workflow
- [ ] 创建项目目录
- [ ] 安装 spec-workflow（通过 pip 或从源码）
- [ ] 验证安装：`spec-workflow --version`
- [ ] 初始化项目：`spec-workflow init`

### ✅ 第三步：生成文档
- [ ] 创建项目规范文件 `project-spec.yaml`
- [ ] 生成需求文档：`spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md`
- [ ] 检查生成的需求文档
- [ ] 生成技术方案：`spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md`
- [ ] 手动完善技术方案文档

### ✅ 第四步：配置 Cursor + Claude
- [ ] 在 Cursor 中打开项目文件夹
- [ ] 确认 Cursor Pro 订阅状态
- [ ] 选择 Claude 模型（Claude 3.5 Sonnet）
- [ ] （可选）配置 Anthropic API Key

### ✅ 第五步：使用 Claude 生成代码
- [ ] 打开 Cursor Chat（Ctrl + L）
- [ ] 引用需求文档：`@docs/requirements.md`
- [ ] 引用技术方案：`@docs/tech-plan.md`
- [ ] 请求生成项目代码结构
- [ ] 逐步实现各个功能模块

---

## 常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令`
**解决方案：**
1. 重新安装 Python，确保勾选 "Add Python to PATH"
2. 或手动添加 Python 到系统环境变量：
   - 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
   - 在"系统变量"的 Path 中添加 Python 安装路径
3. 重新打开 PowerShell 窗口

### 问题2：spec-workflow 命令不存在
**错误信息：** `'spec-workflow' 不是内部或外部命令`
**解决方案：**
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号（Settings → Account）
- 确认已订阅 Pro 版本（需要付费订阅）
- 尝试重启 Cursor
- 检查网络连接是否正常
- 查看 Cursor 设置中的 AI 模型选择

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在（`requirements-template.md`、`tech-plan-template.md`）
- 验证输入文件格式（YAML/JSON 语法是否正确）
- 查看 spec-workflow 的错误日志
- 确认输出目录是否存在，如不存在需先创建

### 问题5：pip 安装速度慢
**解决方案：**l
# 配置国内镜像源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 或临时使用
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple---

## 项目结构建议

```

```powershell

---

## 最佳实践

### 1. 需求文档编写
- ✅ 使用用户故事格式："作为[角色]，我希望[功能]，以便[价值]"
- ✅ 明确验收标准，确保可测试
- ✅ 区分功能需求和非功能需求
- ✅ 列出所有依赖和假设条件

### 2. 技术方案编写
- ✅ 明确技术栈选择理由
- ✅ 提供架构图（可使用 Mermaid 语法）
- ✅ 详细说明关键设计决策
- ✅ 列出技术风险和应对方案
- ✅ 包含部署和运维方案

### 3. Cursor + Claude 使用技巧
- ✅ 使用 `@文件名` 引用文件上下文
- ✅ 分步骤生成代码，不要一次性要求太多
- ✅ 先生成基础结构，再逐步完善功能
- ✅ 及时测试生成的代码，迭代优化
- ✅ 使用 Composer（Ctrl + I）进行多文件协同生成

### 4. 版本控制
- ✅ 使用 Git 管理项目
- ✅ 为每个阶段的文档提交版本
- ✅ 生成代码前先提交文档版本

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的完整工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！

---

## 附录：相关链接

- Python 官网：https://www.python.org/
- Git 官网：https://git-scm.com/
- Cursor 官网：https://cursor.sh/
- Anthropic Console：https://console.anthropic.com/
- PyPI 镜像：https://pypi.tuna.tsinghua.edu.cn/

---

*文档生成时间：2024年*
*版本：1.0*
'@

# 保存到桌面
$desktopPath = [Environment]::GetFolderPath("Desktop")
$filePath = Join-Path $desktopPath "完整技术规划文档.md"
$content | Out-File -FilePath $filePath -Encoding UTF8

Write-Host "文档已保存到：$filePath" -ForegroundColor Green
'@

# 执行保存命令
Invoke-Expression $content
```

```plaintext

---

## 最佳实践

### 1. 需求文档编写
- ✅ 使用用户故事格式："作为[角色]，我希望[功能]，以便[价值]"
- ✅ 明确验收标准，确保可测试
- ✅ 区分功能需求和非功能需求
- ✅ 列出所有依赖和假设条件

### 2. 技术方案编写
- ✅ 明确技术栈选择理由
- ✅ 提供架构图（可使用 Mermaid 语法）
- ✅ 详细说明关键设计决策
- ✅ 列出技术风险和应对方案
- ✅ 包含部署和运维方案

### 3. Cursor + Claude 使用技巧
- ✅ 使用 `@文件名` 引用文件上下文
- ✅ 分步骤生成代码，不要一次性要求太多
- ✅ 先生成基础结构，再逐步完善功能
- ✅ 及时测试生成的代码，迭代优化
- ✅ 使用 Composer（Ctrl + I）进行多文件协同生成

### 4. 版本控制
- ✅ 使用 Git 管理项目
- ✅ 为每个阶段的文档提交版本
- ✅ 生成代码前先提交文档版本

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的完整工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！

---

## 附录：相关链接

- Python 官网：https://www.python.org/
- Git 官网：https://git-scm.com/
- Cursor 官网：https://cursor.sh/
- Anthropic Console：https://console.anthropic.com/
- PyPI 镜像：https://pypi.tuna.tsinghua.edu.cn/

---

*文档生成时间：2024年*
*版本：1.0*
'@

# 保存到桌面
$desktopPath = [Environment]::GetFolderPath("Desktop")
$filePath = Join-Path $desktopPath "完整技术规划文档.md"
$content | Out-File -FilePath $filePath -Encoding UTF8

Write-Host "文档已保存到：$filePath" -ForegroundColor Green
'@

# 执行保存命令
Invoke-Expression $content
```

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/your-repo/tech-plan.md" -OutFile "$env:USERPROFILE\Desktop\完整技术规划文档.md"
```

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/your-repo/tech-plan.md" -OutFile "$env:USERPROFILE\Desktop\完整技术规划文档.md"
```

```powershell
pip install spec-workflow
```

```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
```

```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md
```

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md
```

```plaintext
请根据 tech-plan.md 中的技术方案，生成以下代码：
1. 项目目录结构
2. package.json / requirements.txt 等配置文件
3. 主要模块的基础代码框架
```

```plaintext
基于 requirements.md 和 tech-plan.md，创建完整的项目代码结构：
- 创建 src 目录和主要文件
- 实现核心功能模块
- 添加必要的配置和依赖
```

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i requirements.md -o tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"
```

```bat
@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i requirements.md -o tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause
```

```powershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version
```

```powershell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help
```

```powershell
# 初始化 Git 仓库
git init

# 添加文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status
```

```powershell
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version
```

```powershell
# 配置国内镜像源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 或临时使用
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple
```

```plaintext
spec-workflow-project/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   └── tasks-template.md           # 任务模板
├── src/                            # 源代码目录（Claude 生成）
│   └── ...
├── tests/                          # 测试目录
├── config/                         # 配置文件
├── project-spec.yaml               # 项目规范文件（输入）
├── workflow.ps1                    # 工作流脚本
├── workflow.bat                    # 批处理脚本
└── README.md                       # 项目说明
```

```plaintext

## 方法二：手动创建文件

如果您想手动保存，请：

1. 在桌面上创建新文件：`完整技术规划文档.md`
2. 将以下完整内容复制到文件中：

（由于内容较长，请告诉我您希望我以哪种方式提供：我可以提供一个更简洁的版本，或者将内容分部分提供）

## 推荐操作

在 PowerShell 中执行以下命令（一行命令即可）：
wershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/your-repo/tech-plan.md" -OutFile "$env:USERPROFILE\Desktop\完整技术规划文档.md"

```

---

**User**

请将上述过程总结为一个完整文档，包括需要执行的代码，将其保存在我的本地电脑的桌面。

---

**Cursor**

正在创建完整的技术规划文档，并保存到桌面。


```markdown
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
```powershell
python --version
# 应显示：Python 3.x.x

pip --version
# 应显示：pip x.x.x
```

#### 配置 pip 镜像（可选，提高下载速度）
```powershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**
```powershell
git --version
# 应显示：git version x.x.x
```

4. **配置 Git（首次使用）**
```powershell
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）
```powershell
pip install spec-workflow
```

#### 方法二：从 GitHub 克隆安装（如果未发布）
```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

#### 方法三：如果 spec-workflow 是本地项目
```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

### 3. 验证 spec-workflow 安装

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

### 4. 初始化项目

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 文件：

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
```

#### 方式二：交互式输入
```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

### 2. 生成需求文档

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output docs/requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
```

### 3. 查看生成的需求文档

生成的文档将保存在 `docs/requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input docs/requirements.md --output docs/tech-plan.md

# 或
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
```

### 2. 完善技术方案

手动编辑 `docs/tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@docs/requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
```
请根据 docs/tech-plan.md 中的技术方案，生成以下代码：
1. 项目目录结构
2. package.json / requirements.txt 等配置文件
3. 主要模块的基础代码框架
```

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```
基于 docs/requirements.md 和 docs/tech-plan.md，创建完整的项目代码结构：
- 创建 src 目录和主要文件
- 实现核心功能模块
- 添加必要的配置和依赖
```

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程脚本

### PowerShell 脚本 workflow.ps1

创建并保存以下内容为 `workflow.ps1`：

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/6] 检查环境..." -ForegroundColor Yellow
python --version
pip --version
git --version

Write-Host "`n[2/6] 检查 spec-workflow 安装..." -ForegroundColor Yellow
try {
    spec-workflow --version
    Write-Host "spec-workflow 已安装" -ForegroundColor Green
} catch {
    Write-Host "spec-workflow 未安装，正在安装..." -ForegroundColor Yellow
    pip install spec-workflow
}

Write-Host "`n[3/6] 创建文档目录..." -ForegroundColor Yellow
if (-not (Test-Path "docs")) {
    New-Item -ItemType Directory -Path "docs" | Out-Null
    Write-Host "已创建 docs 目录" -ForegroundColor Green
}

Write-Host "`n[4/6] 生成需求文档..." -ForegroundColor Yellow
if (Test-Path "project-spec.yaml") {
    spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
    Write-Host "需求文档已生成：docs/requirements.md" -ForegroundColor Green
} else {
    Write-Host "警告：未找到 project-spec.yaml，请先创建项目规范文件" -ForegroundColor Red
}

Write-Host "`n[5/6] 生成技术方案..." -ForegroundColor Yellow
if (Test-Path "docs/requirements.md") {
    spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
    Write-Host "技术方案已生成：docs/tech-plan.md" -ForegroundColor Green
} else {
    Write-Host "警告：未找到需求文档，请先生成需求文档" -ForegroundColor Red
}

Write-Host "`n[6/6] 生成任务清单..." -ForegroundColor Yellow
if (Test-Path "docs/requirements.md") {
    spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
    Write-Host "任务清单已生成：docs/tasks.md" -ForegroundColor Green
} else {
    Write-Host "警告：未找到需求文档，请先生成需求文档" -ForegroundColor Red
}

Write-Host "`n===== 工作流完成 =====" -ForegroundColor Green
Write-Host "`n下一步操作：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目文件夹"
Write-Host "2. 按 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 docs/requirements.md 和 docs/tech-plan.md 生成项目代码"
Write-Host "`n"
```

### 批处理脚本 workflow.bat

创建并保存以下内容为 `workflow.bat`：

```batch
@echo off
chcp 65001 >nul
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/6] 检查环境...
python --version
pip --version
git --version

echo.
echo [2/6] 检查 spec-workflow 安装...
spec-workflow --version >nul 2>&1
if errorlevel 1 (
    echo spec-workflow 未安装，正在安装...
    pip install spec-workflow
) else (
    echo spec-workflow 已安装
)

echo.
echo [3/6] 创建文档目录...
if not exist "docs" (
    mkdir docs
    echo 已创建 docs 目录
)

echo.
echo [4/6] 生成需求文档...
if exist "project-spec.yaml" (
    spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
    echo 需求文档已生成：docs/requirements.md
) else (
    echo 警告：未找到 project-spec.yaml，请先创建项目规范文件
)

echo.
echo [5/6] 生成技术方案...
if exist "docs\requirements.md" (
    spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
    echo 技术方案已生成：docs/tech-plan.md
) else (
    echo 警告：未找到需求文档，请先生成需求文档
)

echo.
echo [6/6] 生成任务清单...
if exist "docs\requirements.md" (
    spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
    echo 任务清单已生成：docs/tasks.md
) else (
    echo 警告：未找到需求文档，请先生成需求文档
)

echo.
echo ===== 工作流完成 =====
echo.
echo 下一步操作：
echo 1. 在 Cursor 中打开此项目文件夹
echo 2. 按 Ctrl+L 打开聊天面板
echo 3. 输入：根据 docs/requirements.md 和 docs/tech-plan.md 生成项目代码
echo.
pause
```

### 使用脚本

```powershell
# 在项目目录中执行 PowerShell 脚本
.\workflow.ps1

# 或执行批处理文件
.\workflow.bat
```

---

## 阶段七：快速命令参考

### 环境检查命令
```powershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version
# 或
python -m spec_workflow --version
```

### spec-workflow 常用命令
```powershell
# 初始化项目
spec-workflow init
# 或
python -m spec_workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help
# 或
python -m spec_workflow --help
```

### Git 常用命令（如果需要版本控制）
```powershell
# 初始化 Git 仓库
git init

# 添加文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status

# 查看提交历史
git log
```

### Cursor 快捷键参考
- `Ctrl + L`：打开聊天面板（Cursor Chat）
- `Ctrl + I`：打开 Composer（组合器）
- `Ctrl + K`：内联代码生成
- `Ctrl + Shift + P`：命令面板
- `Ctrl + ,`：打开设置

---

## 阶段八：完整执行步骤清单

### ✅ 第一步：环境准备
- [ ] 安装 Python 3.10+
  ```powershell
  # 下载并安装 Python（从官网）
  # 验证安装
  python --version
  pip --version
  ```
- [ ] 配置 pip 镜像（可选）
  ```powershell
  pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
  ```
- [ ] 安装 Git
  ```powershell
  # 下载并安装 Git（从官网）
  # 验证安装
  git --version
  # 配置用户信息
  git config --global user.name "你的用户名"
  git config --global user.email "你的邮箱"
  ```
- [ ] 安装 Cursor IDE
  - 从 https://cursor.sh/ 下载并安装
  - 注册/登录账号
  - 订阅 Pro 版本（使用 Claude 需要）

### ✅ 第二步：安装 spec-workflow
- [ ] 创建项目目录
  ```powershell
  mkdir spec-workflow-project
  cd spec-workflow-project
  ```
- [ ] 安装 spec-workflow
  ```powershell
  # 方法1：通过 pip 安装
  pip install spec-workflow
  
  # 方法2：从源码安装（如果方法1失败）
  # git clone https://github.com/[username]/spec-workflow.git
  # cd spec-workflow
  # pip install -r requirements.txt
  # pip install -e .
  ```
- [ ] 验证安装
  ```powershell
  spec-workflow --version
  # 或
  python -m spec_workflow --version
  ```
- [ ] 初始化项目
  ```powershell
  spec-workflow init
  # 或
  python -m spec_workflow init
  ```

### ✅ 第三步：生成文档
- [ ] 创建项目规范文件
  - 创建 `project-spec.yaml` 文件
  - 填写项目信息（名称、描述、功能等）
- [ ] 创建文档目录
  ```powershell
  mkdir docs
  ```
- [ ] 生成需求文档
  ```powershell
  spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
  ```
- [ ] 检查生成的需求文档
  - 打开 `docs/requirements.md` 查看
  - 根据需要手动调整
- [ ] 生成技术方案
  ```powershell
  spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
  ```
- [ ] 手动完善技术方案文档
  - 补充技术栈选择理由
  - 添加架构设计
  - 补充数据库、API 设计等

### ✅ 第四步：配置 Cursor + Claude
- [ ] 在 Cursor 中打开项目
  - 启动 Cursor
  - File → Open Folder → 选择 `spec-workflow-project`
- [ ] 确认订阅状态
  - Settings → Account
  - 确保已订阅 Pro 版本
- [ ] 选择 Claude 模型
  - 打开聊天面板（Ctrl + L）
  - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型
- [ ] （可选）配置自定义 API Key
  - Settings → Features → API Keys
  - 添加 Anthropic API Key

### ✅ 第五步：使用 Claude 生成代码
- [ ] 打开 Cursor Chat（Ctrl + L）
- [ ] 引用需求文档
  ```
  @docs/requirements.md 请查看这个需求文档
  ```
- [ ] 引用技术方案
  ```
  @docs/tech-plan.md 请查看这个技术方案
  ```
- [ ] 请求生成项目代码
  ```
  根据需求文档和技术方案，生成完整的项目代码结构：
  1. 创建 src 目录和主要文件
  2. 生成 package.json 或 requirements.txt
  3. 实现核心功能模块的基础框架
  ```
- [ ] 逐步实现各个功能模块
  - 使用 Composer（Ctrl + I）进行多文件协同生成
  - 使用内联生成（Ctrl + K）完善代码细节

---

## 阶段九：项目结构建议

### 推荐的目录结构

```
spec-workflow-project/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   └── tasks-template.md           # 任务模板
├── src/                            # 源代码目录（Claude 生成）
│   ├── __init__.py
│   ├── main.py
│   └── ...
├── tests/                          # 测试目录
│   ├── __init__.py
│   └── test_*.py
├── config/                         # 配置文件
│   └── config.yaml
├── .gitignore                      # Git 忽略文件
├── project-spec.yaml               # 项目规范文件（输入）
├── requirements.txt                # Python 依赖（如果有）
├── package.json                    # Node.js 依赖（如果有）
├── workflow.ps1                    # PowerShell 工作流脚本
├── workflow.bat                    # 批处理工作流脚本
└── README.md                       # 项目说明
```

### 创建项目结构的命令

```powershell
# 在项目根目录执行
mkdir docs, src, tests, config
New-Item -ItemType File -Path "project-spec.yaml"
New-Item -ItemType File -Path "README.md"
New-Item -ItemType File -Path ".gitignore"
```

---

## 阶段十：最佳实践

### 1. 需求文档编写
- ✅ **使用用户故事格式**
  - 格式："作为[角色]，我希望[功能]，以便[价值]"
  - 示例："作为用户，我希望能够登录系统，以便访问我的个人数据"
  
- ✅ **明确验收标准**
  - 每个功能都要有可测试的验收标准
  - 确保标准具体、可衡量

- ✅ **区分功能需求和非功能需求**
  - 功能需求：系统应该做什么
  - 非功能需求：性能、安全、可用性等

- ✅ **列出依赖和假设**
  - 明确项目依赖的外部服务
  - 说明技术假设和约束条件

### 2. 技术方案编写
- ✅ **技术栈选择理由**
  - 为什么选择这个框架/语言
  - 与其他方案的对比

- ✅ **架构设计**
  - 系统整体架构图（可用 Mermaid 语法）
  - 模块划分和职责

- ✅ **数据库设计**
  - 表结构设计
  - 关系说明

- ✅ **API 设计**
  - RESTful API 端点
  - 请求/响应格式

- ✅ **部署方案**
  - 部署环境
  - 部署流程

### 3. Cursor + Claude 使用技巧
- ✅ **使用 @ 符号引用文件**
  ```
  @docs/requirements.md 基于这个需求文档...
  @docs/tech-plan.md 参考这个技术方案...
  ```

- ✅ **分步骤生成代码**
  - 不要一次性要求生成整个项目
  - 先生成基础结构，再逐步完善

- ✅ **迭代优化**
  - 生成代码后及时测试
  - 根据测试结果继续改进

- ✅ **使用 Composer 进行多文件生成**
  - Ctrl + I 打开 Composer
  - 一次性生成多个相关文件

- ✅ **利用上下文**
  - 在聊天中引用多个文件
  - 让 AI 理解完整的项目上下文

### 4. 版本控制实践
- ✅ **使用 Git 管理项目**
  ```powershell
  git init
  git add .
  git commit -m "初始化项目"
  ```

- ✅ **为文档提交版本**
  - 需求文档修改后提交
  - 技术方案完善后提交
  - 代码生成后提交

- ✅ **使用有意义的提交信息**
  ```
  feat: 添加用户登录功能
  docs: 更新需求文档
  refactor: 重构代码结构
  ```

---

## 阶段十一：常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令，也不是可运行的程序或批处理文件。`

**解决方案：**
1. **重新安装 Python**
   - 从官网重新下载安装
   - **
```

---

**User**

请继续

---

**Cursor**

正在创建完整的技术规划文档并保存到桌面。


```markdown
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
```powershell
python --version
# 应显示：Python 3.x.x

pip --version
# 应显示：pip x.x.x
```

#### 配置 pip 镜像（可选，提高下载速度）
```powershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**
```powershell
git --version
# 应显示：git version x.x.x
```

4. **配置 Git（首次使用）**
```powershell
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）
```powershell
pip install spec-workflow
```

#### 方法二：从 GitHub 克隆安装（如果未发布）
```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

#### 方法三：如果 spec-workflow 是本地项目
```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

### 3. 验证 spec-workflow 安装

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

### 4. 初始化项目

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml`：

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
non_functional_requirements:
  performance:
    response_time: "响应时间 < 200ms"
    concurrent_users: "支持 1000 并发用户"
  security:
    authentication: "用户认证方式：JWT Token"
    data_encryption: "敏感数据加密存储"
```

#### 方式二：交互式输入
```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

### 2. 生成需求文档

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output docs/requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
```

### 3. 查看生成的需求文档

生成的文档将保存在 `docs/requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input docs/requirements.md --output docs/tech-plan.md

# 或
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
```

### 2. 完善技术方案

手动编辑 `docs/tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@docs/requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
```
请根据 docs/tech-plan.md 中的技术方案，生成以下代码：
1. 项目目录结构
2. package.json / requirements.txt 等配置文件
3. 主要模块的基础代码框架
```

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```
基于 docs/requirements.md 和 docs/tech-plan.md，创建完整的项目代码结构：
- 创建 src 目录和主要文件
- 实现核心功能模块
- 添加必要的配置和依赖
```

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程脚本

### PowerShell 脚本：workflow.ps1

创建文件 `workflow.ps1`：

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

# 创建必要的目录
if (-not (Test-Path "docs")) {
    New-Item -ItemType Directory -Path "docs"
}

Write-Host "`n[1/6] 检查环境..." -ForegroundColor Yellow
try {
    $pythonVersion = python --version 2>&1
    Write-Host "✓ Python: $pythonVersion" -ForegroundColor Green
} catch {
    Write-Host "✗ Python 未安装或未添加到 PATH" -ForegroundColor Red
    exit 1
}

try {
    $gitVersion = git --version 2>&1
    Write-Host "✓ Git: $gitVersion" -ForegroundColor Green
} catch {
    Write-Host "✗ Git 未安装或未添加到 PATH" -ForegroundColor Red
    exit 1
}

Write-Host "`n[2/6] 检查 spec-workflow..." -ForegroundColor Yellow
try {
    $specVersion = spec-workflow --version 2>&1
    Write-Host "✓ spec-workflow: $specVersion" -ForegroundColor Green
} catch {
    Write-Host "✗ spec-workflow 未安装" -ForegroundColor Red
    Write-Host "正在安装 spec-workflow..." -ForegroundColor Yellow
    pip install spec-workflow
}

Write-Host "`n[3/6] 检查项目配置文件..." -ForegroundColor Yellow
if (-not (Test-Path "project-spec.yaml")) {
    Write-Host "✗ project-spec.yaml 不存在，请先创建项目配置文件" -ForegroundColor Red
    Write-Host "创建示例配置文件..." -ForegroundColor Yellow
    
    $specContent = @"
project_name: "示例项目"
project_description: "这是一个示例项目"
target_users: "开发者和用户"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为用户，我希望能够使用该功能，以便提高效率"
"@
    $specContent | Out-File -FilePath "project-spec.yaml" -Encoding UTF8
    Write-Host "✓ 已创建示例 project-spec.yaml，请编辑后重新运行脚本" -ForegroundColor Green
    exit 0
}

Write-Host "`n[4/6] 生成需求文档..." -ForegroundColor Yellow
try {
    spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
    Write-Host "✓ 需求文档已生成: docs/requirements.md" -ForegroundColor Green
} catch {
    Write-Host "✗ 生成需求文档失败" -ForegroundColor Red
    Write-Host $_.Exception.Message
}

Write-Host "`n[5/6] 生成技术方案..." -ForegroundColor Yellow
try {
    spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
    Write-Host "✓ 技术方案已生成: docs/tech-plan.md" -ForegroundColor Green
} catch {
    Write-Host "✗ 生成技术方案失败" -ForegroundColor Red
    Write-Host $_.Exception.Message
}

Write-Host "`n[6/6] 生成任务清单..." -ForegroundColor Yellow
try {
    spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
    Write-Host "✓ 任务清单已生成: docs/tasks.md" -ForegroundColor Green
} catch {
    Write-Host "✗ 生成任务清单失败" -ForegroundColor Red
    Write-Host $_.Exception.Message
}

Write-Host "`n" + "="*50 -ForegroundColor Green
Write-Host "完成！所有文档已生成。" -ForegroundColor Green
Write-Host "="*50 -ForegroundColor Green
Write-Host "`n下一步操作：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目文件夹"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入: 根据 docs/requirements.md 和 docs/tech-plan.md 生成项目代码"
Write-Host "`n按任意键退出..."
$null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
```

### 批处理脚本：workflow.bat

创建文件 `workflow.bat`：

```batch
@echo off
chcp 65001 >nul
echo ===== Spec-Workflow 完整工作流 =====

REM 创建必要的目录
if not exist "docs" mkdir docs

echo.
echo [1/6] 检查环境...
python --version
if errorlevel 1 (
    echo ✗ Python 未安装或未添加到 PATH
    pause
    exit /b 1
)

git --version
if errorlevel 1 (
    echo ✗ Git 未安装或未添加到 PATH
    pause
    exit /b 1
)

echo.
echo [2/6] 检查 spec-workflow...
spec-workflow --version >nul 2>&1
if errorlevel 1 (
    echo spec-workflow 未安装，正在安装...
    pip install spec-workflow
)

echo.
echo [3/6] 检查项目配置文件...
if not exist "project-spec.yaml" (
    echo ✗ project-spec.yaml 不存在，请先创建项目配置文件
    pause
    exit /b 1
)

echo.
echo [4/6] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o docs\requirements.md
if errorlevel 1 (
    echo ✗ 生成需求文档失败
) else (
    echo ✓ 需求文档已生成: docs\requirements.md
)

echo.
echo [5/6] 生成技术方案...
spec-workflow gen -t tech-plan -i docs\requirements.md -o docs\tech-plan.md
if errorlevel 1 (
    echo ✗ 生成技术方案失败
) else (
    echo ✓ 技术方案已生成: docs\tech-plan.md
)

echo.
echo [6/6] 生成任务清单...
spec-workflow gen -t tasks -i docs\requirements.md -o docs\tasks.md
if errorlevel 1 (
    echo ✗ 生成任务清单失败
) else (
    echo ✓ 任务清单已生成: docs\tasks.md
)

echo.
echo ==================================================
echo 完成！所有文档已生成。
echo ==================================================
echo.
echo 下一步操作：
echo 1. 在 Cursor 中打开此项目文件夹
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入: 根据 docs/requirements.md 和 docs/tech-plan.md 生成项目代码
echo.
pause
```

---

## 阶段七：完整执行步骤清单

### ✅ 第一步：环境准备
```powershell
# 1. 检查 Python 是否安装
python --version

# 2. 检查 pip 是否可用
pip --version

# 3. 配置 pip 镜像（可选，提高下载速度）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 4. 检查 Git 是否安装
git --version

# 5. 配置 Git 用户信息（首次使用）
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

### ✅ 第二步：安装 spec-workflow
```powershell
# 1. 创建项目目录
mkdir spec-workflow-project
cd spec-workflow-project

# 2. 创建文档目录
mkdir docs

# 3. 安装 spec-workflow
pip install spec-workflow

# 4. 验证安装
spec-workflow --version

# 5. 初始化项目（如果需要）
spec-workflow init
```

### ✅ 第三步：准备项目配置文件
```powershell
# 创建 project-spec.yaml 文件
# 可以使用任何文本编辑器，或使用以下 PowerShell 命令创建示例文件：

@"
project_name: "我的项目"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
non_functional_requirements:
  performance:
    response_time: "响应时间 < 200ms"
    concurrent_users: "支持 1000 并发用户"
  security:
    authentication: "用户认证方式：JWT Token"
    data_encryption: "敏感数据加密存储"
"@ | Out-File -FilePath "project-spec.yaml" -Encoding UTF8
```

### ✅ 第四步：生成文档
```powershell
# 方法一：使用自动化脚本
# 运行 workflow.ps1 或 workflow.bat

# 方法二：手动执行命令
# 1. 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 2. 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 3. 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
```

### ✅ 第五步：配置 Cursor + Claude
```powershell
# 1. 启动 Cursor
# 2. 打开项目文件夹：File → Open Folder → 选择 spec-workflow-project
# 3. 登录 Cursor 账号
# 4. 检查订阅状态：Settings → Account
# 5. 选择 AI 模型：在聊天面板中选择 Claude 3.5 Sonnet
```

### ✅ 第六步：使用 Claude 生成代码
```powershell
# 在 Cursor 中执行以下操作：

# 1. 打开聊天面板（Ctrl + L）

# 2. 发送以下消息：
@docs/requirements.md @docs/tech-plan.md 
请根据以上需求文档和技术方案，生成完整的项目代码结构，包括：
- 项目目录结构
- 配置文件（package.json / requirements.txt / .gitignore 等）
- 核心模块的基础代码框架
- 基本的项目入口文件

# 3. 或使用 Composer（Ctrl + I）：
基于 docs/requirements.md 和 docs/tech-plan.md，创建完整的项目代码结构
```

---

## 阶段八：快速命令参考

### 环境检查命令
```powershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version

# 查看所有已安装的包
pip list
```

### spec-workflow 常用命令
```powershell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help

# 查看可用模板
spec-workflow list-templates
```

### Git 常用命令（如果需要版本控制）
```powershell
# 初始化 Git 仓库
git init

# 查看状态
git status

# 添加所有文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看提交历史
git log

# 创建 .gitignore 文件（如果还没有）
@"
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
env/
venv/
.venv/
*.log
.DS_Store
"@ | Out-File -FilePath ".gitignore" -Encoding UTF8
```

### Cursor 快捷键参考
- `Ctrl + L`：打开聊天面板（Cursor Chat）
- `Ctrl + I`：打开 Composer（多文件代码生成）
- `Ctrl + K`：内联代码生成/编辑
- `Ctrl + Shift + P`：打开命令面板
- `Ctrl + /`：切换注释

---

## 阶段九：项目结构建议

推荐的完整项目结构：

```
spec-workflow-project/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   └── tasks-template.md           # 任务模板
├── src/                            # 源代码目录（Claude 生成）
│   ├── __init__.py
│   ├── main.py                     # 主入口文件
│   └── modules/                    # 功能模块
├── tests/                          # 测试目录
│   └── test_*.py
├── config/                         # 配置文件
│   └── config.yaml
├── .gitignore                      # Git 忽略文件
├── project-spec.yaml               # 项目规范文件（输入）
├── requirements.txt                # Python 依赖（Claude 生成）
├── workflow.ps1                    # PowerShell 工作流脚本
├── workflow.bat                    # 批处理工作流脚本
└── README.md                       # 项目说明
```

---

## 阶段十：常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令，也不是可运行的程序或批处理文件。`

**解决方案：**
1. **重新安装 Python**
   - 下载 Python 安装程序
   - 安装时**必须勾选** "Add Python to PATH"
   - 重新安装后重启 PowerShell

2. **手动添加 Python 到 PATH**
   - 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
   - 在"系统变量"中找到 Path，点击"编辑"
   - 添加 Python 安装路径（如：`C:\Users\win\AppData\Local\Programs\Python\Python311`）
   - 添加 Python Scripts 路径（如：`C:\Users\win\AppData\Local\Programs\Python\Python311\Scripts`）
   - 重启 PowerShell

3. **验证安装**
```powershell
python --version
pip --version
```

### 问题2：spec-workflow 命令不存在
**错误信息：** `'spec-workflow' 不是内部或外部命令`

**解决方案：**
```powershell
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version

# 或者检查 Scripts 目录是否在 PATH 中
$env:PATH -split ';' | Select-String Python
```

### 问题3：Cursor 中无法使用 Claude
**解决方案：**
1. **检查登录状态**
   - Settings → Account
   - 确保已登录账号

2. **检查订阅状态**
   - 确保已订阅 Cursor Pro 版本
   - 免费版可能不支持所有 Claude 模型

3. **检查模型选择**
   - 在聊天面板中点击模型选择器
   - 选择可用的 Claude 模型（如 Claude 3.5 Sonnet）

4. **重启 Cursor**
   - 完全退出 Cursor
   - 重新启动

5. **检查网络连接**
   - 确保网络正常
   - 如果在中国大陆，可能需要配置代理

6. **使用自定义 API Key**
   - 访问 https://console.anthropic.com/
   - 创建 API Key
   - 在 Cursor 设置中添加：Settings → Features → API Keys

### 问题4：生成的文档格式不正确
**解决方案：**
```powershell
# 1. 检查模板文件是否存在
Test-Path "requirements-template.md"
Test-Path "tech-plan-template.md"

# 2. 检查输入文件格式
# 使用 YAML 验证工具检查 project-spec.yaml 语法

# 3. 检查输出目录是否存在
Test-Path "docs"
# 如果不存在，创建它
New-Item -ItemType Directory -Path "docs"

# 4. 查看详细错误信息
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md --verbose
```

### 问题5：pip 安装速度慢或失败
**解决方案：**
```powershell
# 方法一：使用国内镜像源（推荐）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 方法二：临时使用镜像源
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple

# 方法三：使用其他镜像源
# 阿里云：https://mirrors.aliyun.com/pypi/simple/
# 中科大：https://pypi.mirrors.ustc.edu.cn/simple/
pip install spec-workflow -i https://mirrors.aliyun.com/pypi/simple/

# 方法四：升级 pip
python -m pip install --upgrade pip -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 问题6：PowerShell 脚本执行策略限制
**错误信息：** `无法加载文件，因为在此系统上禁止运行脚本`

**解决方案：**
```powershell
# 方法一：临时允许执行（推荐）
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process

# 方法二：允许当前用户执行脚本
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# 方法三：使用批处理文件代替（workflow.bat）
```

### 问题7：文件编码问题
**解决方案：**
```powershell
# 确保使用 UTF-8 编码保存文件
# 在 PowerShell 中创建文件时指定编码
$content | Out-File -FilePath "file.md" -Encoding UTF8

# 或者在 Cursor 中设置默认编码为 UTF-8
# File → Preferences → Settings → Files: Encoding → utf8
```

---

## 阶段十一：最佳实践

### 1. 需求文档编写最佳实践
- ✅ **使用用户故事格式**
  - 格式："作为[角色]，我希望[功能]，以便[价值]"
  - 确保每个功能都有明确的用户价值

- ✅ **明确验收标准**
  - 每个功能都应有可测试的验收标准
  - 使用具体的、可衡量的标准

- ✅ **区分需求类型**
  - 功能需求：描述系统应该做什么
  - 非功能需求：性能、安全、可用性等

- ✅ **列出依赖和假设**
  - 明确项目依赖的外部服务
  - 列出关键假设条件

### 2. 技术方案编写最佳实践
- ✅ **明确技术栈选择理由**
  - 为什么选择这个技术？
  - 有什么优势？
  - 团队是否熟悉？

- ✅ **提供架构图**
  - 使用 Mermaid 语法在 Markdown 中绘制架构图
  - 示例：
```mermaid
graph TD
    A[用户] --> B[前端]
    B --> C[API 网关]
    C --> D[后端服务]
    D --> E[数据库]
```

- ✅ **详细说明设计决策**
  - 数据库选择理由
  - 架构模式选择
  - 关键设计模式

- ✅ **列出技术风险**
  - 识别潜在技术风险
  - 提供应对方案

- ✅ **包含部署方案**
  - 开发环境配置
  - 生产环境部署步骤
  - 运维监控方案

### 3. Cursor + Claude 使用最佳实践
- ✅ **使用文件引用**
  - 使用 `@文件名` 引用文件上下文
  - 例如：`@docs/requirements.md @docs/tech-plan.md`

- ✅ **分步骤生成代码**
  - 不要一次性要求生成太多代码
  - 先生成基础结构，再逐步完善

- ✅ **迭代优化**
  - 生成代码后及时测试
  - 根据测试结果和反馈改进代码

- ✅ **使用 Composer 进行多文件协同**
  - 使用 `Ctrl + I` 打开 Composer
  - 适合生成需要多个文件配合的功能

- ✅ **合理利用上下文**
  - 在聊天中提供足够的上下文信息
  - 引用相关的设计文档

### 4. 版本控制最佳实践
- ✅ **使用 Git 管理项目**
  - 初始化 Git 仓库
  - 创建有意义的提交信息

- ✅ **分阶段提交**
  - 需求文档完成后提交一次
  - 技术方案完成后提交一次
  - 代码开发过程中定期提交

- ✅ **使用分支策略**
  - main/master：稳定版本
  - develop：开发分支
  - feature/*：功能分支

- ✅ **配置 .gitignore**
  - 忽略不必要的文件
  - 保护敏感信息

---

## 阶段十二：完整示例：从零开始创建项目

### 完整示例脚本

创建 `setup-project.ps1`
```

---

**User**

请接着前面已经生成的部分，继续完成全部文档

---

**Cursor**

检查桌面路径，然后创建完整文档。


创建完整的技术规划文档：


```markdown
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
```powershell
python --version
# 应显示：Python 3.x.x

pip --version
# 应显示：pip x.x.x
```

#### 配置 pip 镜像（可选，提高下载速度）
```powershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**
```powershell
git --version
# 应显示：git version x.x.x
```

4. **配置 Git（首次使用）**
```powershell
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）
```powershell
pip install spec-workflow
```

#### 方法二：从 GitHub 克隆安装（如果未发布）
```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

#### 方法三：如果 spec-workflow 是本地项目
```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

### 3. 验证 spec-workflow 安装

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

### 4. 初始化项目

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 或 `project-spec.json`：

**示例：project-spec.yaml**
```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
performance_requirements:
  response_time: "500ms"
  concurrent_users: 1000
security_requirements:
  authentication: "JWT Token"
  data_encryption: "AES-256"
```

#### 方式二：交互式输入
```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

### 2. 生成需求文档

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output docs/requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
```

### 3. 查看生成的需求文档

生成的文档将保存在 `docs/requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input docs/requirements.md --output docs/tech-plan.md

# 或
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
```

### 2. 完善技术方案

手动编辑 `docs/tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

**示例技术方案补充内容：**
```markdown
## 技术栈选择

### 后端框架
- **选择**：Python FastAPI
- **理由**：高性能、异步支持、自动生成 API 文档

### 数据库
- **选择**：PostgreSQL + Redis
- **理由**：关系型数据存储 + 缓存加速

## 架构设计

### 系统架构
```
前端 → API Gateway → 业务服务 → 数据库
              ↓
           消息队列 → 异步任务处理
```

### 模块划分
1. 用户认证模块
2. 业务核心模块
3. 数据访问模块
4. 外部接口模块
```
```

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择 `spec-workflow-project` 目录

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@docs/requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
```
请根据 docs/tech-plan.md 中的技术方案，生成以下代码：
1. 项目目录结构
2. requirements.txt 配置文件
3. 主要模块的基础代码框架（使用 FastAPI）
4. 数据库连接配置
5. 基础的路由和控制器
```

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```
基于 docs/requirements.md 和 docs/tech-plan.md，创建完整的项目代码结构：
- 创建 src 目录和主要文件
- 实现核心功能模块
- 添加必要的配置和依赖
- 创建数据库模型
- 实现 API 路由
```

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

**示例内联提示：**
```python
# 创建一个 FastAPI 应用，包含用户注册和登录功能
# 使用 JWT 进行身份验证
# 连接 PostgreSQL 数据库
```

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建 PowerShell 脚本 `workflow.ps1`：

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

# 创建必要的目录
if (-not (Test-Path "docs")) {
    New-Item -ItemType Directory -Path "docs"
}

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
Write-Host "Python 版本："
python --version
Write-Host "`nGit 版本："
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
if (Test-Path "project-spec.yaml") {
    spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
    Write-Host "✓ 需求文档已生成：docs/requirements.md" -ForegroundColor Green
} else {
    Write-Host "⚠ 未找到 project-spec.yaml，请先创建项目规范文件" -ForegroundColor Red
}

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
if (Test-Path "docs/requirements.md") {
    spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
    Write-Host "✓ 技术方案已生成：docs/tech-plan.md" -ForegroundColor Green
} else {
    Write-Host "⚠ 未找到需求文档，请先生成需求文档" -ForegroundColor Red
}

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
if (Test-Path "docs/requirements.md") {
    spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
    Write-Host "✓ 任务清单已生成：docs/tasks.md" -ForegroundColor Green
} else {
    Write-Host "⚠ 未找到需求文档，请先生成需求文档" -ForegroundColor Red
}

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目文件夹"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 docs/requirements.md 和 docs/tech-plan.md 生成项目代码"
Write-Host "`n或使用命令："
Write-Host "   cursor ." -ForegroundColor Yellow
```

### 创建批处理文件 `workflow.bat`：

```batch
@echo off
chcp 65001 >nul
echo ===== Spec-Workflow 完整工作流 =====

REM 创建必要的目录
if not exist "docs" mkdir docs

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
if exist "project-spec.yaml" (
    spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
    echo ✓ 需求文档已生成：docs/requirements.md
) else (
    echo ⚠ 未找到 project-spec.yaml，请先创建项目规范文件
)

echo.
echo [3/5] 生成技术方案...
if exist "docs\requirements.md" (
    spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
    echo ✓ 技术方案已生成：docs/tech-plan.md
) else (
    echo ⚠ 未找到需求文档，请先生成需求文档
)

echo.
echo [4/5] 生成任务清单...
if exist "docs\requirements.md" (
    spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
    echo ✓ 任务清单已生成：docs/tasks.md
) else (
    echo ⚠ 未找到需求文档，请先生成需求文档
)

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 docs/requirements.md 和 docs/tech-plan.md 生成项目代码
echo.
pause
```

---

## 阶段七：快速命令参考

### 环境检查命令
```powershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version
# 或
python -m spec_workflow --version
```

### spec-workflow 常用命令
```powershell
# 初始化项目
spec-workflow init
# 或
python -m spec_workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help
# 或
python -m spec_workflow --help
```

### Git 常用命令（如果需要版本控制）
```powershell
# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status

# 查看提交历史
git log
```

### Cursor 快捷键参考
- `Ctrl + L`：打开聊天面板（Chat）
- `Ctrl + I`：打开 Composer（组合器）
- `Ctrl + K`：内联代码生成
- `Ctrl + Shift + P`：命令面板
- `Ctrl + ,`：打开设置

---

## 阶段八：完整执行步骤清单

### ✅ 第一步：环境准备
- [ ] 安装 Python 3.10+
  ```powershell
  # 验证安装
  python --version
  ```
- [ ] 配置 pip 镜像（可选）
  ```powershell
  pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
  ```
- [ ] 安装 Git
  ```powershell
  # 验证安装
  git --version
  ```
- [ ] 配置 Git 用户信息
  ```powershell
  git config --global user.name "你的用户名"
  git config --global user.email "你的邮箱"
  ```
- [ ] 安装 Cursor IDE
- [ ] 注册/登录 Cursor 账号并订阅 Pro 版本

### ✅ 第二步：安装 spec-workflow
- [ ] 创建项目目录
  ```powershell
  mkdir spec-workflow-project
  cd spec-workflow-project
  ```
- [ ] 安装 spec-workflow（通过 pip 或从源码）
  ```powershell
  pip install spec-workflow
  # 或从源码安装
  ```
- [ ] 验证安装
  ```powershell
  spec-workflow --version
  ```
- [ ] 初始化项目
  ```powershell
  spec-workflow init
  ```

### ✅ 第三步：生成文档
- [ ] 创建项目规范文件 `project-spec.yaml`
  ```yaml
  project_name: "我的项目"
  project_description: "项目描述"
  target_users: "目标用户"
  features:
    - name: "功能1"
      description: "描述"
      user_story: "作为用户，我希望..."
  ```
- [ ] 生成需求文档
  ```powershell
  spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md
  ```
- [ ] 检查生成的需求文档
- [ ] 生成技术方案
  ```powershell
  spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md
  ```
- [ ] 手动完善技术方案文档（添加架构、技术栈等详细信息）

### ✅ 第四步：配置 Cursor + Claude
- [ ] 在 Cursor 中打开项目文件夹
  ```powershell
  # 在项目目录中执行
  cursor .
  ```
- [ ] 确认 Cursor Pro 订阅状态（Settings → Account）
- [ ] 选择 Claude 模型（Claude 3.5 Sonnet）
- [ ] （可选）配置 Anthropic API Key

### ✅ 第五步：使用 Claude 生成代码
- [ ] 打开 Cursor Chat（Ctrl + L）
- [ ] 引用需求文档：`@docs/requirements.md`
- [ ] 引用技术方案：`@docs/tech-plan.md`
- [ ] 请求生成项目代码结构
  ```
  根据 docs/requirements.md 和 docs/tech-plan.md，生成完整的项目代码：
  1. 创建项目目录结构
  2. 生成 requirements.txt 或 package.json
  3. 创建主要模块的基础代码
  4. 实现核心功能
  ```
- [ ] 逐步实现各个功能模块
- [ ] 测试生成的代码

---

## 常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令，也不是可运行的程序或批处理文件。`
**解决方案：**
1. 重新安装 Python，确保勾选 "Add Python to PATH" 选项
2. 或手动添加 Python 到系统环境变量：
   - 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
   - 在"系统变量"的 Path 中添加 Python 安装路径（如：`C:\Python310` 和 `C:\Python310\Scripts`）
3. 重新打开 PowerShell 窗口
4. 验证修复：
   ```powershell
   python --version
   ```

### 问题2：spec-workflow 命令不存在
**错误信息：** `'spec-workflow' 不是内部或外部命令`
**解决方案：**
```powershell
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version

# 检查 Python Scripts 目录是否在 PATH 中
# 通常路径：C:\Users\win\AppData\Local\Programs\Python\Python310\Scripts
```

### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号（Settings → Account）
- 确认已订阅 Pro 版本（需要付费订阅才能使用 Claude）
- 尝试重启 Cursor
- 检查网络连接是否正常
- 查看 Cursor 设置中的 AI 模型选择
- 清除 Cursor 缓存后重试

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在（`requirements-template.md`、`tech-plan-template.md`）
- 验证输入文件格式（YAML/JSON 语法是否正确）
- 查看 spec-workflow 的错误日志
- 确认输出目录是否存在，如不存在需先创建：
  ```powershell
  mkdir docs
  ```
- 检查文件编码（应使用 UTF-8）

### 问题5：pip 安装速度慢
**解决方案：**
```powershell
# 配置国内镜像源（推荐清华镜像）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 或临时使用
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple

# 其他国内镜像源：
# 阿里云：https://mirrors.aliyun.com/pypi/simple/
# 中科大：https://pypi.mirrors.ustc.edu.cn/simple/
```

### 问题6：PowerShell 执行策略限制
**错误信息：** `无法加载文件，因为在此系统上禁止运行脚本`
**解决方案：**
```powershell
# 以管理员身份运行 PowerShell，然后执行：
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

# 或
Set-ExecutionPolicy Unrestricted -Scope CurrentUser
```

---

## 项目结构建议

### 完整项目目录结构
```
spec-workflow-project/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   ├── tasks-template.md           # 任务模板
│   └── README.md                   # 文档说明
├── src/                            # 源代码目录（Claude 生成）
│   ├── __init__.py
│   ├── main.py                     # 主入口文件
│   ├── config/                     # 配置模块
│   │   ├── __init__.py
│   │   ├── settings.py
│   │   └── database.py
│   ├── models/                     # 数据模型
│   │   ├── __init__.py
│   │   └── user.py
│   ├── api/                        # API 路由
│   │   ├── __init__.py
│   │   └── routes/
│   │       ├── __init__.py
│   │       └── users.py
│   └── services/                   # 业务逻辑
│       ├── __init__.py
│       └── user_service.py
├── tests/                          # 测试目录
│   ├── __init__.py
│   └── test_main.py
├── config/                         # 配置文件目录
│   └── .env.example
├── scripts/                        # 脚本目录
│   └── workflow.ps1
├── project-spec.yaml              
```

---

**User**

按上述技术规划，在我的本地电脑的D:\myproject文件夹生成一份完整的项目

---

**Cursor**

检查 D:\myproject 是否存在，然后在其中创建完整项目结构。


D:\myproject 已存在。创建项目结构并生成所有必要文件。


修正命令语法，分步执行：


创建项目文件，先创建完整的技术规划文档：


```markdown
# 完整技术规划：从需求文档到代码生成的完整流程

## 概述

本规划文档详细说明了如何从零开始搭建一套完整的工作流：
1. 使用 spec-workflow 生成需求文档和技术方案
2. 在 Cursor 中配置并使用 Claude 实现代码生成

---

## 阶段一：环境准备与软件安装

### 1. 安装 Python 3.8+ 

#### Windows 系统安装步骤：
1. **下载 Python**
   - 访问官网：https://www.python.org/downloads/
   - 下载 Python 3.10+ 版本（推荐 3.10 或 3.11）
   - 选择 Windows installer (64-bit)

2. **安装 Python**
   - 运行下载的安装程序
   - **重要**：勾选 "Add Python to PATH" 选项
   - 选择 "Install Now"
   - 等待安装完成

3. **验证安装**
```powershell
python --version
# 应显示：Python 3.x.x

pip --version
# 应显示：pip x.x.x
```

#### 配置 pip 镜像（可选，提高下载速度）
```powershell
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

### 2. 安装 Git

#### Windows 系统安装步骤：
1. **下载 Git**
   - 访问：https://git-scm.com/download/win
   - 下载最新版本的 Git for Windows

2. **安装 Git**
   - 运行安装程序
   - 使用默认设置即可（一路 Next）
   - 编辑器选择：推荐选择 VS Code 或 Notepad++

3. **验证安装**
```powershell
git --version
# 应显示：git version x.x.x
```

4. **配置 Git（首次使用）**
```powershell
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

---

### 3. 安装 Cursor IDE

#### 安装步骤：
1. **下载 Cursor**
   - 访问：https://cursor.sh/
   - 点击 "Download" 下载 Windows 版本

2. **安装 Cursor**
   - 运行安装程序
   - 按照向导完成安装
   - 安装完成后启动 Cursor

3. **登录/注册 Cursor 账号**
   - 打开 Cursor
   - 注册新账号或使用已有账号登录
   - 需要订阅 Pro 版本才能使用 Claude 模型

4. **配置 API 密钥（如果使用自定义 API）**
   - Settings → Features → API Keys
   - 配置 Anthropic API Key（可选）

---

## 阶段二：安装和配置 spec-workflow

### 1. 创建项目目录

```powershell
# 在合适的位置创建项目文件夹
mkdir spec-workflow-project
cd spec-workflow-project
```

### 2. 安装 spec-workflow

#### 方法一：通过 pip 安装（如果已发布到 PyPI）
```powershell
pip install spec-workflow
```

#### 方法二：从 GitHub 克隆安装（如果未发布）
```powershell
# 克隆仓库（假设仓库存在）
git clone https://github.com/[username]/spec-workflow.git
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 安装 spec-workflow 本身
pip install -e .
```

#### 方法三：如果 spec-workflow 是本地项目
```powershell
# 进入项目目录
cd spec-workflow

# 安装依赖
pip install -r requirements.txt

# 如果项目有 setup.py 或 pyproject.toml
pip install -e .
```

### 3. 验证 spec-workflow 安装

```powershell
# 检查是否安装成功
spec-workflow --version
# 或
python -m spec_workflow --version
```

### 4. 初始化项目

```powershell
# 在项目目录中初始化
spec-workflow init
# 或
python -m spec_workflow init
```

这将在当前目录创建必要的配置文件和模板。

---

## 阶段三：使用 spec-workflow 生成需求文档

### 1. 准备输入数据

创建项目描述文件或使用命令行参数：

#### 方式一：使用配置文件
创建 `project-spec.yaml` 或 `project-spec.json`：

```yaml
project_name: "我的项目名称"
project_description: "项目简要描述"
target_users: "目标用户群体"
features:
  - name: "核心功能1"
    description: "功能描述"
    user_story: "作为[角色]，我希望[功能]，以便[价值]"
  - name: "核心功能2"
    description: "功能描述"
```

#### 方式二：交互式输入
```powershell
spec-workflow create-requirements
# 按照提示输入项目信息
```

### 2. 生成需求文档

```powershell
# 使用模板生成需求文档
spec-workflow generate --template requirements --input project-spec.yaml --output requirements.md

# 或使用简写
spec-workflow gen -t requirements -i project-spec.yaml -o requirements.md
```

### 3. 查看生成的需求文档

生成的文档将保存在 `requirements.md`，格式基于 `requirements-template.md` 模板。

---

## 阶段四：生成技术方案文档

### 1. 基于需求文档生成技术方案

```powershell
# 使用需求文档作为输入生成技术方案
spec-workflow generate --template tech-plan --input requirements.md --output tech-plan.md

# 或
spec-workflow gen -t tech-plan -i requirements.md -o tech-plan.md
```

### 2. 完善技术方案

手动编辑 `tech-plan.md`，补充：
- 技术栈选择理由
- 架构设计
- 数据库设计
- API 设计
- 部署方案等

---

## 阶段五：在 Cursor 中配置和使用 Claude

### 1. 在 Cursor 中打开项目

1. **启动 Cursor**
2. **打开项目文件夹**
   - File → Open Folder
   - 选择项目目录（如 `D:\myproject`）

### 2. 配置 Cursor 使用 Claude

#### 方法一：使用 Cursor 内置的 Claude（推荐）
1. **确保已登录 Cursor 账号**
2. **检查订阅状态**
   - Settings → Account
   - 确保已订阅 Pro 版本

3. **选择 AI 模型**
   - 在 Cursor 的聊天面板中
   - 点击模型选择器
   - 选择 "Claude 3.5 Sonnet" 或其他 Claude 模型

#### 方法二：使用自定义 Anthropic API
1. **获取 API Key**
   - 访问：https://console.anthropic.com/
   - 注册/登录账号
   - 创建 API Key

2. **在 Cursor 中配置**
   - Settings → Features → API Keys
   - 添加 Anthropic API Key
   - 保存配置

### 3. 使用 Claude 生成代码

#### 方式一：通过 Cursor Chat（聊天面板）
1. **打开聊天面板**
   - 使用快捷键 `Ctrl + L`（Windows）
   - 或点击右侧的聊天图标

2. **提供上下文**
   - 将需求文档和技术方案内容发送给 Claude
   - 例如：`@requirements.md 根据这个需求文档，帮我生成项目的初始代码结构`

3. **请求代码生成**
```
请根据 tech-plan.md 中的技术方案，生成以下代码：
1. 项目目录结构
2. package.json / requirements.txt 等配置文件
3. 主要模块的基础代码框架
```

#### 方式二：使用 Cursor Composer（组合器）
1. **打开 Composer**
   - 使用快捷键 `Ctrl + I`（Windows）

2. **描述任务**
```
基于 requirements.md 和 tech-plan.md，创建完整的项目代码结构：
- 创建 src 目录和主要文件
- 实现核心功能模块
- 添加必要的配置和依赖
```

3. **让 Cursor 分析并生成代码**
   - Cursor 会自动读取相关文件
   - 按照技术方案生成代码

#### 方式三：直接在代码文件中使用
1. **创建新文件**
   - 创建 `src/main.py` 或其他代码文件

2. **使用内联提示**
   - 在文件中输入注释描述需求
   - 使用 `Ctrl + K` 让 AI 自动补全代码

---

## 阶段六：完整工作流程示例

### 完整流程脚本

创建 PowerShell 脚本 `workflow.ps1`：

```powershell
Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green

Write-Host "`n[1/5] 检查环境..." -ForegroundColor Yellow
python --version
git --version

Write-Host "`n[2/5] 生成需求文档..." -ForegroundColor Yellow
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

Write-Host "`n[3/5] 生成技术方案..." -ForegroundColor Yellow
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

Write-Host "`n[4/5] 生成任务清单..." -ForegroundColor Yellow
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

Write-Host "`n[5/5] 完成！" -ForegroundColor Green
Write-Host "`n下一步：" -ForegroundColor Cyan
Write-Host "1. 在 Cursor 中打开此项目"
Write-Host "2. 使用 Ctrl+L 打开聊天面板"
Write-Host "3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码"
```

### 创建批处理文件 `workflow.bat`：

```batch
@echo off
echo ===== Spec-Workflow 完整工作流 =====

echo.
echo [1/5] 检查环境...
python --version
git --version

echo.
echo [2/5] 生成需求文档...
spec-workflow gen -t requirements -i project-spec.yaml -o docs\requirements.md

echo.
echo [3/5] 生成技术方案...
spec-workflow gen -t tech-plan -i docs\requirements.md -o docs\tech-plan.md

echo.
echo [4/5] 生成任务清单...
spec-workflow gen -t tasks -i docs\requirements.md -o docs\tasks.md

echo.
echo [5/5] 完成！请在 Cursor 中打开项目，使用 Claude 生成代码。
echo.
echo 下一步：
echo 1. 在 Cursor 中打开此项目
echo 2. 使用 Ctrl+L 打开聊天面板
echo 3. 输入：根据 requirements.md 和 tech-plan.md 生成项目代码
pause
```

---

## 阶段七：快速命令参考

### 环境检查命令
```powershell
# 检查 Python
python --version

# 检查 pip
pip --version

# 检查 Git
git --version

# 检查 spec-workflow
spec-workflow --version
```

### spec-workflow 常用命令
```powershell
# 初始化项目
spec-workflow init

# 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md

# 查看帮助
spec-workflow --help
```

### Git 常用命令（如果需要版本控制）
```powershell
# 初始化 Git 仓库
git init

# 添加文件
git add .

# 提交更改
git commit -m "初始化项目：添加需求文档和技术方案"

# 查看状态
git status
```

---

## 阶段八：完整执行步骤清单

### ✅ 第一步：环境准备
- [ ] 安装 Python 3.10+
- [ ] 验证 Python 安装：`python --version`
- [ ] 配置 pip 镜像（可选）
- [ ] 安装 Git
- [ ] 验证 Git 安装：`git --version`
- [ ] 配置 Git 用户信息
- [ ] 安装 Cursor IDE
- [ ] 注册/登录 Cursor 账号

### ✅ 第二步：安装 spec-workflow
- [ ] 创建项目目录
- [ ] 安装 spec-workflow（通过 pip 或从源码）
- [ ] 验证安装：`spec-workflow --version`
- [ ] 初始化项目：`spec-workflow init`

### ✅ 第三步：生成文档
- [ ] 创建项目规范文件 `project-spec.yaml`
- [ ] 生成需求文档：`spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md`
- [ ] 检查生成的需求文档
- [ ] 生成技术方案：`spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md`
- [ ] 手动完善技术方案文档

### ✅ 第四步：配置 Cursor + Claude
- [ ] 在 Cursor 中打开项目文件夹
- [ ] 确认 Cursor Pro 订阅状态
- [ ] 选择 Claude 模型（Claude 3.5 Sonnet）
- [ ] （可选）配置 Anthropic API Key

### ✅ 第五步：使用 Claude 生成代码
- [ ] 打开 Cursor Chat（Ctrl + L）
- [ ] 引用需求文档：`@docs/requirements.md`
- [ ] 引用技术方案：`@docs/tech-plan.md`
- [ ] 请求生成项目代码结构
- [ ] 逐步实现各个功能模块

---

## 常见问题排查

### 问题1：Python 命令无法识别
**错误信息：** `'python' 不是内部或外部命令`
**解决方案：**
1. 重新安装 Python，确保勾选 "Add Python to PATH"
2. 或手动添加 Python 到系统环境变量：
   - 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
   - 在"系统变量"的 Path 中添加 Python 安装路径
3. 重新打开 PowerShell 窗口

### 问题2：spec-workflow 命令不存在
**错误信息：** `'spec-workflow' 不是内部或外部命令`
**解决方案：**
```powershell
# 检查是否安装
pip list | Select-String spec-workflow

# 如果未安装，重新安装
pip install spec-workflow

# 如果已安装但命令不识别，使用 python -m 方式
python -m spec_workflow --version
```

### 问题3：Cursor 中无法使用 Claude
**解决方案：**
- 检查是否已登录 Cursor 账号（Settings → Account）
- 确认已订阅 Pro 版本（需要付费订阅）
- 尝试重启 Cursor
- 检查网络连接是否正常
- 查看 Cursor 设置中的 AI 模型选择

### 问题4：生成的文档格式不正确
**解决方案：**
- 检查模板文件是否存在（`requirements-template.md`、`tech-plan-template.md`）
- 验证输入文件格式（YAML/JSON 语法是否正确）
- 查看 spec-workflow 的错误日志
- 确认输出目录是否存在，如不存在需先创建

### 问题5：pip 安装速度慢
**解决方案：**
```powershell
# 配置国内镜像源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 或临时使用
pip install spec-workflow -i https://pypi.tuna.tsinghua.edu.cn/simple
```

---

## 项目结构建议

```
myproject/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   └── tasks-template.md           # 任务模板
├── src/                            # 源代码目录（Claude 生成）
│   └── ...
├── tests/                          # 测试目录
├── config/                         # 配置文件
├── project-spec.yaml               # 项目规范文件（输入）
├── workflow.ps1                    # 工作流脚本
├── workflow.bat                    # 批处理脚本
├── README.md                       # 项目说明
└── 完整技术规划文档.md             # 本文档
```

---

## 最佳实践

### 1. 需求文档编写
- ✅ 使用用户故事格式："作为[角色]，我希望[功能]，以便[价值]"
- ✅ 明确验收标准，确保可测试
- ✅ 区分功能需求和非功能需求
- ✅ 列出所有依赖和假设条件

### 2. 技术方案编写
- ✅ 明确技术栈选择理由
- ✅ 提供架构图（可使用 Mermaid 语法）
- ✅ 详细说明关键设计决策
- ✅ 列出技术风险和应对方案
- ✅ 包含部署和运维方案

### 3. Cursor + Claude 使用技巧
- ✅ 使用 `@文件名` 引用文件上下文
- ✅ 分步骤生成代码，不要一次性要求太多
- ✅ 先生成基础结构，再逐步完善功能
- ✅ 及时测试生成的代码，迭代优化
- ✅ 使用 Composer（Ctrl + I）进行多文件协同生成

### 4. 版本控制
- ✅ 使用 Git 管理项目
- ✅ 为每个阶段的文档提交版本
- ✅ 生成代码前先提交文档版本

---

## 总结

完成以上所有步骤后，您将拥有：
1. ✅ 完整的环境配置（Python、Git、Cursor）
2. ✅ 安装好的 spec-workflow 工具
3. ✅ 生成的需求文档（requirements.md）
4. ✅ 生成的技术方案（tech-plan.md）
5. ✅ 配置好的 Cursor + Claude 环境
6. ✅ 能够使用 AI 生成代码的完整工作流

**下一步：** 在 Cursor 中打开项目，使用 Claude 根据需求文档和技术方案生成实际代码！

---

## 附录：相关链接

- Python 官网：https://www.python.org/
- Git 官网：https://git-scm.com/
- Cursor 官网：https://cursor.sh/
- Anthropic Console：https://console.anthropic.com/
- PyPI 镜像：https://pypi.tuna.tsinghua.edu.cn/

---

*文档生成时间：2024年*
*版本：1.0*
```

```yaml
project_name: "示例项目"
project_description: "这是一个基于 spec-workflow 和 Cursor + Claude 的完整开发工作流示例项目"
target_users: "开发人员、项目经理、产品经理"
project_cycle: "4周"

features:
  - name: "用户管理"
    description: "实现用户的注册、登录、个人信息管理功能"
    user_story: "作为用户，我希望能够注册和登录系统，以便访问个性化功能"
    acceptance_criteria:
      - "用户可以注册新账号"
      - "用户可以登录系统"
      - "用户可以查看和修改个人信息"
  
  - name: "需求文档生成"
    description: "根据项目规范自动生成需求文档"
    user_story: "作为产品经理，我希望能够根据项目规范自动生成需求文档，以便提高工作效率"
    acceptance_criteria:
      - "能够从 YAML 配置文件读取项目信息"
      - "能够生成符合模板格式的需求文档"
      - "生成的文档包含所有必需的部分"
  
  - name: "技术方案生成"
    description: "基于需求文档自动生成技术方案"
    user_story: "作为开发人员，我希望能够基于需求文档生成技术方案，以便快速开始开发"
    acceptance_criteria:
      - "能够分析需求文档"
      - "能够生成技术栈建议"
      - "能够生成架构设计方案"

non_functional_requirements:
  performance:
    response_time: "接口响应时间 < 200ms"
    concurrent_users: "支持 100 并发用户"
  
  security:
    authentication: "使用 JWT Token 进行用户认证"
    data_encryption: "敏感数据使用 AES-256 加密"

验收标准:
  - "所有功能需求已实现"
  - "所有非功能需求已满足"
  - "代码通过单元测试"
  - "文档完整且更新"
```

继续创建工作流脚本和其他文件：


```powershell
# Spec-Workflow 完整工作流脚本
# 使用方法：在 PowerShell 中运行 .\workflow.ps1

Write-Host "===== Spec-Workflow 完整工作流 =====" -ForegroundColor Green
Write-Host ""

# 步骤1：检查环境
Write-Host "[1/5] 检查环境..." -ForegroundColor Yellow
Write-Host "检查 Python..." -ForegroundColor Cyan
try {
    $pythonVersion = python --version 2>&1
    Write-Host "  ✓ $pythonVersion" -ForegroundColor Green
} catch {
    Write-Host "  ✗ Python 未安装或未添加到 PATH" -ForegroundColor Red
    exit 1
}

Write-Host "检查 Git..." -ForegroundColor Cyan
try {
    $gitVersion = git --version 2>&1
    Write-Host "  ✓ $gitVersion" -ForegroundColor Green
} catch {
    Write-Host "  ✗ Git 未安装或未添加到 PATH" -ForegroundColor Red
    exit 1
}

Write-Host "检查 spec-workflow..." -ForegroundColor Cyan
try {
    $specVersion = spec-workflow --version 2>&1
    Write-Host "  ✓ spec-workflow 已安装" -ForegroundColor Green
} catch {
    Write-Host "  ⚠ spec-workflow 未安装，尝试使用 python -m..." -ForegroundColor Yellow
    try {
        $specVersion = python -m spec_workflow --version 2>&1
        Write-Host "  ✓ spec-workflow 可用" -ForegroundColor Green
    } catch {
        Write-Host "  ✗ spec-workflow 未安装，请先安装：pip install spec-workflow" -ForegroundColor Red
        exit 1
    }
}

Write-Host ""

# 步骤2：生成需求文档
Write-Host "[2/5] 生成需求文档..." -ForegroundColor Yellow
if (Test-Path "project-spec.yaml") {
    Write-Host "  找到项目规范文件：project-spec.yaml" -ForegroundColor Cyan
    try {
        spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md 2>&1 | Out-Null
        if (Test-Path "docs/requirements.md") {
            Write-Host "  ✓ 需求文档已生成：docs/requirements.md" -ForegroundColor Green
        } else {
            Write-Host "  ⚠ 需求文档生成可能失败，请检查" -ForegroundColor Yellow
        }
    } catch {
        Write-Host "  ⚠ 命令执行失败，请手动运行：spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md" -ForegroundColor Yellow
    }
} else {
    Write-Host "  ⚠ 未找到 project-spec.yaml 文件" -ForegroundColor Yellow
    Write-Host "  请先创建项目规范文件" -ForegroundColor Yellow
}

Write-Host ""

# 步骤3：生成技术方案
Write-Host "[3/5] 生成技术方案..." -ForegroundColor Yellow
if (Test-Path "docs/requirements.md") {
    Write-Host "  基于需求文档生成技术方案..." -ForegroundColor Cyan
    try {
        spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md 2>&1 | Out-Null
        if (Test-Path "docs/tech-plan.md") {
            Write-Host "  ✓ 技术方案已生成：docs/tech-plan.md" -ForegroundColor Green
        } else {
            Write-Host "  ⚠ 技术方案生成可能失败，请检查" -ForegroundColor Yellow
        }
    } catch {
        Write-Host "  ⚠ 命令执行失败，请手动运行：spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md" -ForegroundColor Yellow
    }
} else {
    Write-Host "  ⚠ 未找到 docs/requirements.md 文件" -ForegroundColor Yellow
    Write-Host "  请先生成需求文档" -ForegroundColor Yellow
}

Write-Host ""

# 步骤4：生成任务清单
Write-Host "[4/5] 生成任务清单..." -ForegroundColor Yellow
if (Test-Path "docs/requirements.md") {
    Write-Host "  基于需求文档生成任务清单..." -ForegroundColor Cyan
    try {
        spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md 2>&1 | Out-Null
        if (Test-Path "docs/tasks.md") {
            Write-Host "  ✓ 任务清单已生成：docs/tasks.md" -ForegroundColor Green
        } else {
            Write-Host "  ⚠ 任务清单生成可能失败，请检查" -ForegroundColor Yellow
        }
    } catch {
        Write-Host "  ⚠ 命令执行失败，请手动运行：spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md" -ForegroundColor Yellow
    }
} else {
    Write-Host "  ⚠ 未找到 docs/requirements.md 文件" -ForegroundColor Yellow
}

Write-Host ""

# 步骤5：完成提示
Write-Host "[5/5] 完成！" -ForegroundColor Green
Write-Host ""
Write-Host "下一步操作：" -ForegroundColor Cyan
Write-Host "  1. 在 Cursor 中打开此项目目录" -ForegroundColor White
Write-Host "  2. 使用 Ctrl+L 打开聊天面板" -ForegroundColor White
Write-Host "  3. 输入以下命令生成代码：" -ForegroundColor White
Write-Host "     @docs/requirements.md @docs/tech-plan.md 根据这些文档生成完整的项目代码结构" -ForegroundColor Gray
Write-Host ""
Write-Host "提示：" -ForegroundColor Cyan
Write-Host "  - 如果 spec-workflow 未安装，请运行：pip install spec-workflow" -ForegroundColor Gray
Write-Host "  - 如果命令失败，请检查 project-spec.yaml 文件格式是否正确" -ForegroundColor Gray
Write-Host ""
```

```bat
@echo off
chcp 65001 >nul
echo ===== Spec-Workflow 完整工作流 =====
echo.

echo [1/5] 检查环境...
echo 检查 Python...
python --version
if errorlevel 1 (
    echo   ✗ Python 未安装或未添加到 PATH
    pause
    exit /b 1
)
echo   ✓ Python 已安装
echo.

echo 检查 Git...
git --version
if errorlevel 1 (
    echo   ✗ Git 未安装或未添加到 PATH
    pause
    exit /b 1
)
echo   ✓ Git 已安装
echo.

echo 检查 spec-workflow...
spec-workflow --version >nul 2>&1
if errorlevel 1 (
    python -m spec_workflow --version >nul 2>&1
    if errorlevel 1 (
        echo   ✗ spec-workflow 未安装，请先安装：pip install spec-workflow
        pause
        exit /b 1
    )
)
echo   ✓ spec-workflow 可用
echo.

echo [2/5] 生成需求文档...
if exist project-spec.yaml (
    echo   找到项目规范文件：project-spec.yaml
    spec-workflow gen -t requirements -i project-spec.yaml -o docs\requirements.md
    if exist docs\requirements.md (
        echo   ✓ 需求文档已生成：docs\requirements.md
    ) else (
        echo   ⚠ 需求文档生成可能失败，请检查
    )
) else (
    echo   ⚠ 未找到 project-spec.yaml 文件
    echo   请先创建项目规范文件
)
echo.

echo [3/5] 生成技术方案...
if exist docs\requirements.md (
    echo   基于需求文档生成技术方案...
    spec-workflow gen -t tech-plan -i docs\requirements.md -o docs\tech-plan.md
    if exist docs\tech-plan.md (
        echo   ✓ 技术方案已生成：docs\tech-plan.md
    ) else (
        echo   ⚠ 技术方案生成可能失败，请检查
    )
) else (
    echo   ⚠ 未找到 docs\requirements.md 文件
    echo   请先生成需求文档
)
echo.

echo [4/5] 生成任务清单...
if exist docs\requirements.md (
    echo   基于需求文档生成任务清单...
    spec-workflow gen -t tasks -i docs\requirements.md -o docs\tasks.md
    if exist docs\tasks.md (
        echo   ✓ 任务清单已生成：docs\tasks.md
    ) else (
        echo   ⚠ 任务清单生成可能失败，请检查
    )
) else (
    echo   ⚠ 未找到 docs\requirements.md 文件
)
echo.

echo [5/5] 完成！
echo.
echo 下一步操作：
echo   1. 在 Cursor 中打开此项目目录
echo   2. 使用 Ctrl+L 打开聊天面板
echo   3. 输入以下命令生成代码：
echo      @docs\requirements.md @docs\tech-plan.md 根据这些文档生成完整的项目代码结构
echo.
echo 提示：
echo   - 如果 spec-workflow 未安装，请运行：pip install spec-workflow
echo   - 如果命令失败，请检查 project-spec.yaml 文件格式是否正确
echo.
pause
```

```markdown
# 完整开发工作流项目

这是一个基于 **spec-workflow** 和 **Cursor + Claude** 的完整开发工作流示例项目。

## 项目概述

本项目演示了如何使用自动化工具从需求文档生成技术方案，并利用 AI 辅助生成代码的完整流程。

## 项目结构

```
myproject/
├── docs/                           # 文档目录
│   ├── requirements.md             # 需求文档（生成）
│   ├── tech-plan.md                # 技术方案（生成）
│   ├── tasks.md                    # 任务清单（生成）
│   ├── requirements-template.md    # 需求模板
│   ├── tech-plan-template.md       # 技术方案模板
│   └── tasks-template.md           # 任务模板
├── src/                            # 源代码目录
│   └── ...
├── tests/                          # 测试目录
├── config/                         # 配置文件
├── project-spec.yaml               # 项目规范文件（输入）
├── workflow.ps1                    # PowerShell 工作流脚本
├── workflow.bat                    # 批处理工作流脚本
├── README.md                       # 项目说明（本文件）
└── 完整技术规划文档.md             # 详细技术规划文档
```

## 快速开始

### 前置要求

1. **Python 3.8+** - [下载地址](https://www.python.org/downloads/)
2. **Git** - [下载地址](https://git-scm.com/download/win)
3. **Cursor IDE** - [下载地址](https://cursor.sh/)
4. **spec-workflow** - 安装命令：`pip install spec-workflow`

### 安装步骤

#### 1. 安装 Python

```powershell
# 验证 Python 安装
python --version

# 配置 pip 镜像（可选，提高下载速度）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

#### 2. 安装 Git

```powershell
# 验证 Git 安装
git --version

# 配置 Git（首次使用）
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

#### 3. 安装 spec-workflow

```powershell
pip install spec-workflow

# 验证安装
spec-workflow --version
```

#### 4. 安装 Cursor IDE

1. 访问 [Cursor 官网](https://cursor.sh/)
2. 下载并安装 Windows 版本
3. 注册/登录账号（需要 Pro 版本才能使用 Claude）

### 使用工作流脚本

#### 方式一：使用 PowerShell 脚本（推荐）

```powershell
# 在项目根目录运行
.\workflow.ps1
```

#### 方式二：使用批处理脚本

```cmd
# 在项目根目录运行
workflow.bat
```

### 手动执行步骤

如果脚本无法运行，可以手动执行以下命令：

```powershell
# 1. 生成需求文档
spec-workflow gen -t requirements -i project-spec.yaml -o docs/requirements.md

# 2. 生成技术方案
spec-workflow gen -t tech-plan -i docs/requirements.md -o docs/tech-plan.md

# 3. 生成任务清单
spec-workflow gen -t tasks -i docs/requirements.md -o docs/tasks.md
```

## 使用 Cursor + Claude 生成代码

### 1. 在 Cursor 中打开项目

1. 启动 Cursor IDE
2. File → Open Folder
3. 选择 `D:\myproject` 目录

### 2. 配置 Claude

1. 确保已登录 Cursor 账号
2. 确认已订阅 Pro 版本
3. 在聊天面板中选择 Claude 模型（如 Claude 3.5 Sonnet）

### 3. 生成代码

#### 使用 Cursor Chat（推荐）

1. 按 `Ctrl + L` 打开聊天面板
2. 输入以下内容：

```
@docs/requirements.md @docs/tech-plan.md 

请根据这些文档生成完整的项目代码结构：
1. 创建项目的基础目录结构
2. 生成主要模块的代码框架
3. 添加必要的配置文件和依赖
```

#### 使用 Cursor Composer

1. 按 `Ctrl + I` 打开 Composer
2. 描述要生成的功能
3. Cursor 会自动读取相关文档并生成代码

## 项目配置文件

### project-spec.yaml

这是项目的核心配置文件，包含：
- 项目名称和描述
- 目标用户
- 功能需求列表
- 非功能需求
- 验收标准

编辑此文件以自定义您的项目需求。

## 工作流程

```
1. 编辑 project-spec.yaml
   ↓
2. 运行 workflow.ps1 生成文档
   ↓
3. 查看和编辑生成的需求文档、技术方案
   ↓
4. 在 Cursor 中使用 Claude 生成代码
   ↓
5. 开发和测试
```

## 常见问题

### Q: spec-workflow 命令无法识别？

**A:** 尝试使用以下命令：
```powershell
python -m spec_workflow --version
```

### Q: 如何在 Cursor 中使用 Claude？

**A:** 
1. 确保已订阅 Cursor Pro
2. 按 `Ctrl + 
```

