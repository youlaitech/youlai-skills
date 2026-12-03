# youlai-skills

面向通用项目的 Agent Skills，覆盖 Web、移动端、后端、数据库和文档。每个 Skill 独立安装，按任务加载所需规则与示例。

## 安装与使用

```bash
# 选择需要的 Skill 和编码助手
npx skills add youlaitech/youlai-skills

# 仅安装前后端与移动端规范
npx skills add youlaitech/youlai-skills --skill vue3-element-admin spring-boot uniapp
```

安装方式和支持的助手以 [Skills CLI](https://github.com/vercel-labs/skills) 为准。Skill 是否自动加载由助手决定；支持显式调用的助手也可以使用 `$vue3-element-admin` 等名称。仅修改本仓库不会自动更新已经安装的副本。

## 项目开发

| Skill                                                    | 适用范围                                                          |
| -------------------------------------------------------- | ----------------------------------------------------------------- |
| [vue3-element-admin](skills/vue3-element-admin/SKILL.md) | Vue 3、Element Plus 管理后台；API、CRUD、路由权限、状态与实时连接 |
| [uniapp](skills/uniapp/SKILL.md)                         | Vue 3、TypeScript 移动端；Wot UI、页面分包与 H5 / 小程序差异      |
| [spring-boot](skills/spring-boot/SKILL.md)               | Spring Boot 项目；模型分层、持久层、安全与会话 |

三端统一使用 `UserQuery` 等查询类型名。后端保留 Form、Query、DTO、VO 的职责分类；前端按用途使用 Form、Item、Detail。方法、类和类型文档展开多行，简短字段说明可单行；注释解释职责与约束，不复述代码。这些是项目约定，并非社区唯一命名或排版。

## 界面与设计

| Skill                                                  | 适用范围                                                                 |
| ------------------------------------------------------ | ------------------------------------------------------------------------ |
| [modern-admin-ui](skills/modern-admin-ui/SKILL.md)     | 管理后台 UI 的现代化设计、评审与改造；导航、筛选、表格、分栏、状态与令牌 |

该 Skill 把“现代、沉浸、扁平、大气、克制”等形容词转成可验收的界面结果，并给出模式尺寸、反模式与评审清单。适用于新页面设计、旧页面去传统化、UI 走查和改版验收。

## 其他后端

| Skill                                | 适用范围                              |
| ------------------------------------ | ------------------------------------- |
| [nestjs](skills/nestjs/SKILL.md)     | NestJS 模块、接口、验证、持久化与认证 |
| [gin](skills/gin/SKILL.md)           | Go、Gin、GORM                         |
| [django](skills/django/SKILL.md)     | Django REST Framework                 |
| [fastapi](skills/fastapi/SKILL.md)   | FastAPI、SQLAlchemy async             |
| [thinkphp](skills/thinkphp/SKILL.md) | ThinkPHP                              |
| [laravel](skills/laravel/SKILL.md)   | Laravel、Eloquent                     |
| [aspnet](skills/aspnet/SKILL.md)     | ASP.NET Core、Entity Framework Core   |
| [rust](skills/rust/SKILL.md)         | Axum、SeaORM、PostgreSQL              |

框架版本和可用 API 以目标项目的依赖清单、锁文件及源码为准，不依据 Skill 推断已升级。

## 数据库、文档与工具

| Skill                                        | 适用范围                                   |
| -------------------------------------------- | ------------------------------------------ |
| [mysql-design](skills/mysql-design/SKILL.md) | MySQL 表、字段、索引与数据库命名           |
| [doc-standard](skills/doc-standard/SKILL.md) | 项目使用指南、组件参考、代码示例和部署文档 |
| [readme-craft](skills/readme-craft/SKILL.md) | 开源项目 README、仓库简介与项目介绍页      |
| [blog-writing](skills/blog-writing/SKILL.md) | 中文技术博客的组织、讲解和精简             |
| [git-version](skills/git-version/SKILL.md)   | 提交信息、版本号、标签和变更记录           |

## 维护 Skill

沿用 [Agent Skills 格式](https://agentskills.io/specification) 与[编写建议](https://agentskills.io/skill-creation/best-practices)：

```text
skills/<skill-name>/
├── SKILL.md       必需：核心规则与任务入口
├── references/    按需读取的规则和示例
├── scripts/       有重复执行价值的辅助脚本
└── assets/        用于产出文件的模板和素材
```

按需创建目录，不建空骨架；UI 元数据可按宿主助手需要放在 `agents/`，不作为通用格式的必需项。

- `SKILL.md` 的 frontmatter 包含 `name` 与 `description`；名称与目录一致，描述用第三人称说清「做什么、何时用」，不罗列所有关键词。正文控制在 500 行内，超出部分拆到引用文件。
- 入口保留每次都需要的规则，详细示例放在引用文件，并说明何时读取。引用使用相对路径，不依赖维护者电脑的绝对路径。
- 一条规则只维护一处，区分官方机制、社区惯例和项目选择。不复制整本手册，不用“最佳实践”替代具体约束。
- 版本和契约从项目核对；改名同步源码、生成模板、演示和使用文档。保留有用的边界，删除失效示例与重复说明。
- 更新后验证 frontmatter、引用与格式；复杂流程用真实任务验用，检查是否会生成不存在的 API 或错误架构。格式通过不代表内容已经可靠。
