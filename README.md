# Zero AI Platform - AI 智能管家

[![Status](https://img.shields.io/badge/status-active-brightgreen)]()
[![Python](https://img.shields.io/badge/python-3.13-blue)]()
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d7)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

Zero AI Platform 是一个基于 Python 的智能 Agent 应用，集成了 **LangChain**、**MCP**、**Skills** 等前沿 AI 技术，提供智能对话、自定义智能体、任务自动化、频道通讯、MCP 扩展等核心能力，轻松构建属于你自己的 AI 管家。

![主界面](images\1.png)

---

## 项目简介

Zero AI Platform 是一款面向开发者和 AI 爱好者的智能 Agent 平台。支持多种大语言模型（含 Ollama 本地模型）、多智能体协作、任务调度、频道对接（如聊天平台）、技能扩展等。**所有核心数据均存储在用户本地**，保障隐私安全。

---

## 快速开始

### 运行应用

1. 双击 `main.exe`
2. 打开浏览器访问 `http://localhost:8000/`
3. 开始配置你的 AI 智能管家！

### 系统要求

- **操作系统**：Windows 10 / 11 (64 位)
- **内存**：建议 4GB 以上
- **磁盘空间**：约 500MB
- **运行时**：已内置 Python 3.13，无需额外安装

---

## 核心亮点

- **开箱即用** – 双击 `main.exe` 即可启动，内置 Python 运行时
- **强大的 Agent 能力** – 支持 Agent / Deep Agent 模式，具备记忆、技能、文件管理
- **多智能体协作** – 支持多智能体编排，可自由组合不同子智能体
- **高度可扩展** – 支持 MCP 工具、自定义技能（Skills）、记忆规则
- **任务自动化** – 待办、定时、循环任务，绑定 Agent 执行
- **安全可控** – 内置安全规则，拒绝危险操作；数据完全本地化
- **多模型支持** – 兼容多个厂商 API 和 Ollama 本地模型
- **友好界面** – 现代化 Web UI，支持多模态输入（语音、图片、视频、文档）

---

## 功能预览

| 模块     | 说明                                                         |
| -------- | ------------------------------------------------------------ |
| 工作台   | 选择智能体/多智能体聊天，支持多模态上传，显示思考过程和正文内容，管理对话历史 |
| 智能体   | 创建/配置智能体（Agent / Deep Agent）、多智能体（model / models 模式） |
| 历史记录 | 查看、编辑、删除、导出对话记录（单组或全部）                 |
| 任务规划 | 创建待办、定时、循环任务，绑定 Agent 执行，查看执行历史      |
| 频道管理 | 配置聊天平台（如QQ、微信、企业微信、飞书、钉钉等），接入系统智能体 |
| 工具管理 | 管理系统内置工具，添加/配置 MCP 外部工具                     |
| 文件管理 | 管理 Agent 的行为规则（AGENTS.md）、用户偏好（preferences.md）、自定义技能、工作区文件 |
| 系统配置 | 模型提供商、主题、邮箱、安全、搜索、多模态等全局设置         |

---

## 项目结构

```
main/
├── main.exe                     # Windows 可执行文件（入口）
└── _internal/                   # 运行时依赖目录
    ├── data/                    # 数据存储
    │   ├── memory/              # 记忆目录
    │   │   ├── AGENTS.md        # Agent 行为规则
    │   │   └── preferences.md   # 用户偏好设置
    │   ├── zero_ai.db           # 主数据库
    │   ├── agent_cache.db       # 代理缓存数据库
    │   ├── agent_memory.db      # 代理记忆数据库
    │   └── agent_store.db       # 代理存储数据库
    ├── static/                  # Web 静态资源
    │   ├── index.html           # 前端入口页面
    │   ├── favicon.svg          # 网站图标
    │   ├── icons.svg            # 图标集
    │   └── assets/              # 编译后的前端资源（JS/CSS）
    ├── skills/                  # 技能插件目录
    │   └── skill-creator/       # 技能创建与改进技能
    └── ...                      # Python 运行时依赖库
```

---

## 技术架构

### 核心依赖

| 组件 | 版本 | 用途 |
|------|------|------|
| Python | 3.13 | 运行时环境 |
| LangChain | - | Agent 框架与工具链 |
| MCP | 1.27.0 | Model Context Protocol 扩展 |
| Selenium | - | 浏览器自动化 |
| Redis | 7.4.0 | 缓存与消息队列 |
| bcrypt | - | 密码哈希加密 |
| PyCryptodome | - | AES/RSA/DES 等加密算法 |
| NumPy | 2.4.4 | 数值计算 |
| Tokenizers | - | 模型分词器 |

### 加密与安全

- **密码加密**：使用 bcrypt 哈希算法
- **对称加密**：AES（ECB/CBC/CFB/CTR/OFB/OCB 模式）、DES
- **非对称加密**：RSA
- **哈希算法**：MD5、SHA-1/224/256/384/512、BLAKE2、Keccak
- **通信安全**：SSL/TLS 加密

---

## 核心功能

### 工作台

- 选择自己搭建的智能体或多智能体进行对话
- 支持多模态输入（语音、图片、视频、文档）
- 显示 Agent 思考过程和正文内容
- 管理历史对话、创建新对话

> 参考图如下

![工作台](images\1.2.png)

![多模态文件上传](images\1.3.png)

![思考过程显示](images\2.png)

![正文内容](images\3.png)

![历史记录](images\4.png)

![系统配置选择Ollama本地大模型](images\42.png)

![智能体换为Ollama本地大模型](images\41.png)

![选择Ollama本地大模型的智能体对话](images\40.png)

### 智能体管理

- **智能体列表**：查看/编辑已有智能体和多智能体
- **创建智能体**：Deep Agent 支持技能、记忆、文件管理，而 Agent 不支持
- **配置参数**：模型、温度、系统提示等
- **多智能体**：支持 model（统一模型）和 models（每个子智能体独立模型）模式

> 参考图如下

![智能列表](images\5.png)

![智能列表](images\8.png)

![创建智能体](images\6.png)

![智能体的配置参数](images\7.png)

![多智能体](images\9.png)

![多智能体](images\12.png)

![创建多智能体](images\10.png)

![多智能体的配置参数](images\11.png)

### 历史记录

- 查看、编辑、删除对话
- 导出单组对话或全部对话
- 支持查看对话详情

> 参考图如下

![对话历史消息](images\13.png)

![查看历史对话详情](images\16.png)

![查看历史对话详情](images\17.png)

![导出单组对话记录](images\15.png)

![导出全部历史对话消息](images\14.png)

### 任务规划

- 创建待办、定时、循环任务
- 绑定指定 Agent 执行任务
- 查看任务执行历史

> 参考图如下

![任务列表](images\18.png)

![创建任务](images\19.png)

![查看任务执行历史](images\20.png)

### 频道管理

- 配置外部聊天平台（如微信、飞书等）
- 通过平台与系统智能体对话

> 参考图如下

![频道列表](images\21.png)

![添加频道](images\22.png)

### 工具管理

- **内置工具**：计算器、时间、搜索、天气、网页爬取等
- **MCP 工具**：查看/添加外部 MCP 服务器

> 参考图如下

![内置工具](images\23.png)

![MCP列表](images\24.png)

![添加MCP](images\25.png)

### 文件管理

- **记忆**：`AGENTS.md`（行为规则）、`preferences.md`（用户偏好）
- **技能**：可创建/改进技能，如 `skill-creator`、运动抖音文案生成器等
- **工作区**：管理系统生成的工作文件
- 存储路径：`~/.data/`

> 参考图如下

![记忆和技能列表](images\26.png)

![记忆md文件](images\27.png)

![记忆md文件](images\27.1.png)

![技能列表](images\28.png)

![技能列表](images\29.png)

![技能列表](images\30.png)

### 系统配置

- 模型提供商（含 Ollama 本地配置）
- 主题配置 
- 邮箱配置（用于通知） 
- 通用配置 
- 安全配置 
- 搜索配置 
- 多模态配置
- 系统信息

> 参考图如下

![模型提供商](images\31.png)

![模型提供商](images\32.png)

![主题配置](images\33.png)

![邮箱配置](images\34.png)

![通用配置](images\35.png)

![安全配置](images\36.png)

![搜索配置](images\37.png)

![多模态配置](images\38.png)

![系统信息](images\39.png)

---

## 内置资源

### 内置工具

| 工具名称 | 功能描述 |
|---------|---------|
| calculator | 数学计算和数值验证 |
| get_current_time | 获取当前系统时间 |
| smart_search_tool | 智能搜索与信息验证 |
| weather_query | 天气预报查询 |
| web_crawling | 网页内容提取 |
| get_user_info | 查找用户信息 |
| save_user_info | 保存用户信息 |

### 内置记忆和技能

> 存储路径：`main\_internal\data\`

| 类型 | 文件/目录        | 描述                        |
| ---- | ---------------- | --------------------------- |
| 记忆 | `memory/AGENTS.md`      | AI Agent 行为准则与系统规则 |
| 记忆 | `memory/preferences.md` | 用户偏好设置                |
| 技能 | `skills/skill-creator/` | 创建和改进 Skill 的技能     |

---

## 安全说明

- **完全本地化** – 应用完全本地化部署，数据库、配置、记忆均存储在用户电脑
- **安全规则** – 内置 Agent 安全规则，拒绝执行危险操作（如删除系统文件等）
- **加密通信** – 使用 SSL/TLS 进行安全通信
- **密码加密** – 密码数据使用 Bcrypt 哈希加密
- **算法支持** – 支持多种加密算法（AES、RSA、DES 等）

---

## 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

---

## 联系方式

- 项目主页：[lcx9451](https://github.com/lcx9451)
- 邮箱支持：`1405164278@qq.com`

---

**Zero AI Platform** – 你的本地 AI 管家，更懂你，更安全。
