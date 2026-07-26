# AI 民生百事通

> 面向居民的一站式智能办事助手

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📖 项目简介

AI 民生百事通是一款面向社区居民的轻量化 AI 民生服务应用，聚焦群众日常生活中的高频需求，帮助用户更加便捷地获取民生信息和办理公共事务。

项目围绕**政策解读、办事指引、材料清单生成、社区问题报修**等场景展开。用户可以通过文字、图片或文档进行咨询，AI 将结合知识库进行理解和分析，以通俗易懂的方式解读政策内容，生成办事流程和所需材料清单，并针对社区问题提供规范化报修建议，帮助居民减少信息获取成本，提高办事效率。

### 目标人群

- 🏘️ 社区居民
- 👴 老年群体
- 🤔 对政策和办事流程不熟悉的用户
- 🙋 有日常民生咨询需求的普通群众

### 项目目标

打造一款聚焦民生服务场景的智能助手，帮助居民解决"看不懂政策、不会办业务、找不到流程"等实际问题，降低公共服务使用门槛，提升居民办事效率，让 AI 真正服务于日常生活。

---

## 🚧 项目状态

> **当前阶段：项目初始化 & 需求调研**

本项目目前处于早期规划阶段，以下内容将逐步完善：

- [x] 项目文档框架搭建
- [x] Git 团队协作规范制定
- [ ] 用户需求调研
- [ ] 技术方案设计
- [ ] 原型设计
- [ ] MVP 开发
- [ ] 用户测试
- [ ] 正式发布

---

## 📁 项目结构

```
├── AGENTS.md           # AI 在本仓库中的强约束执行规则
├── project-governance/ # 项目架构管理：仓库结构、依赖、环境与发布规则
├── docs/               # 项目文档总目录
│   ├── README.md       # 文档导航：每份文档是干什么的、什么时候看
│   ├── 01-product/     # 产品需求和页面原型
│   ├── 02-architecture/# 技术架构、接口、数据库设计
│   ├── 03-delivery/    # 任务拆分、测试与验收
│   ├── 04-ai-collaboration/ # AI 协作与 Prompt 规范
│   └── 05-team/        # Git 与团队协作规范
├── src/                # 源代码（待开发）
├── README.md           # 项目说明
└── package.json        # 项目配置
```

---

## 📚 文档入口

如果你是第一次看这个项目，建议先按下面顺序进入：

1. [docs/README.md](D:/00good-toman/docs/README.md)
   作用：总导航，告诉你每份文档是干什么的、什么时候用。
2. [docs/01-product/产品需求文档PRD.md](D:/00good-toman/docs/01-product/产品需求文档PRD.md)
   作用：理解项目目标、场景和 MVP 范围。
3. [docs/02-architecture/技术架构与开发计划.md](D:/00good-toman/docs/02-architecture/技术架构与开发计划.md)
   作用：理解技术路线、模块边界和开发阶段。
4. [docs/03-delivery/全流程开发执行蓝图.md](D:/00good-toman/docs/03-delivery/全流程开发执行蓝图.md)
   作用：按阶段和模块驱动从原型到上线的实际开发推进。
5. [docs/03-delivery/测试与验收清单.md](D:/00good-toman/docs/03-delivery/测试与验收清单.md)
   作用：理解什么叫“做完”和怎么验收。
6. [AGENTS.md](D:/00good-toman/AGENTS.md)
   作用：约束 AI 在本仓库中的执行纪律。
7. [project-governance/README.md](D:/00good-toman/project-governance/README.md)
   作用：查看仓库结构、模块边界、环境与发布治理规则。

### 按场景快速找文档

- 做需求分析：看 [docs/01-product/产品需求文档PRD.md](D:/00good-toman/docs/01-product/产品需求文档PRD.md) 和 [docs/01-product/页面原型描述文档.md](D:/00good-toman/docs/01-product/页面原型描述文档.md)
- 做技术设计：看 [docs/02-architecture/技术架构与开发计划.md](D:/00good-toman/docs/02-architecture/技术架构与开发计划.md)、[docs/02-architecture/接口联调契约文档.md](D:/00good-toman/docs/02-architecture/接口联调契约文档.md)、[docs/02-architecture/数据库表设计与API清单.md](D:/00good-toman/docs/02-architecture/数据库表设计与API清单.md)
- 做开发交付：看 [docs/03-delivery/全流程开发执行蓝图.md](D:/00good-toman/docs/03-delivery/全流程开发执行蓝图.md)、[docs/03-delivery/项目初始化与任务拆分方案.md](D:/00good-toman/docs/03-delivery/项目初始化与任务拆分方案.md) 和 [docs/03-delivery/测试与验收清单.md](D:/00good-toman/docs/03-delivery/测试与验收清单.md)
- 用 AI 协作开发：看 [AGENTS.md](D:/00good-toman/AGENTS.md)、[docs/04-ai-collaboration/AI协作与Vibe Coding执行手册.md](D:/00good-toman/docs/04-ai-collaboration/AI协作与Vibe%20Coding执行手册.md)、[docs/04-ai-collaboration/Prompt与AI输出规范文档.md](D:/00good-toman/docs/04-ai-collaboration/Prompt与AI输出规范文档.md)
- 看团队协作方式：看 [docs/05-team/Git团队协作规范.md](D:/00good-toman/docs/05-team/Git团队协作规范.md)
- 做仓库结构、依赖治理、环境或发布设计：看 [project-governance/README.md](D:/00good-toman/project-governance/README.md)

---

## 🛠 技术栈（规划中）

具体技术栈将在技术方案设计阶段确定，初步方向包括：

- **前端**: 待定（React / Vue / 小程序）
- **后端**: 待定
- **AI**: 大语言模型 + RAG 知识库检索 + 多模态识别
- **数据**: 待定

---

## 📝 贡献

项目目前为个人开发阶段，暂时不开放外部贡献。如有建议或想法，欢迎提 Issue。

## 📄 许可证

MIT License
