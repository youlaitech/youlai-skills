# 标杆 README 拆解

按「可借鉴点」组织，不复制原文。链接为撰写时核实过的真实仓库。

## Buddy Switch（多账号桌面应用，中文）

https://github.com/NextAgentX/qoder-trae-workbuddy-switch

- 首屏一句话把痛点压成动作：「把『现在登的是哪个号』变成一次点击」
- 「定位与使用边界」引用块紧跟简介：个人项目、不承诺维护、非商业许可，先说清再用
- 功能表用「emoji + 短语标题 + 一句话」两列式，标题本身就是卖点（「该做的事自己冒出来」）
- 多形态表（桌面/webui/Docker/演示）明确每种形态**不能做什么**（Docker 无图形客户端能力）
- 「三条硬纪律」把设计原则收敛成可记住的短句
- 能力矩阵（平台 × 能力）+ 作用域表 + 端口速查表，复杂系统全靠表格降维
- 截图由脚本从演示构建生成并注明虚构数据，改版重跑即同步
- 贡献引导写成「你可以做的事 × 起点」，接新平台指到具体文件
- 排障、自动轮换策略等长内容全部 `<details>` 折叠

## bat（CLI 工具，Rust）

https://github.com/sharkdp/bat

- 标题即定位：「A cat(1) clone with syntax highlighting and Git integration」
- How to Use 在安装之前：先展示价值再谈成本
- 安装按包管理器一行一命令；batcat 命名冲突等坑紧跟对应平台行
- 与 fzf/ripgrep/man/git 的集成给可复制组合命令，覆盖真实工作流
- 定制项（主题/样式/pager）分节 + 表格；行为细节（何时加 -X 参数）写清条件
- Project goals 四条 + 替代品对比链接，边界清楚

## zustand（React 状态库）

https://github.com/pmndrs/zustand

- 开头直接回答选型问题：Why over Redux / Why over Context，各两三个 bullet
- 最小示例完整可跑（create → 组件绑定），「store 本身就是 hook」一句讲透心智模型
- Recipes 模式：异步、持久化、immer、vanilla、TS 各一小节，代码为主
- 已知陷阱显式 ⚠ 警告并链接 issue（RSC 隐私问题、subscribe 中间件边界）
- 深度内容全部链到文档站，README 只留高频路径

## LobeHub（AI 平台，大型项目）

https://github.com/lobehub/lobe-chat

- 首屏链接行放齐：官网·Cloud·Changelog·Docs·Blog·Issues·Discord
- 特性用「拟人化能力」表述（Finds its own work / Gets more expert），配 Day 1 → Month 3  adoption 时间线讲故事
- 文档索引表：Section × Coverage，几十个子系统一张表导航
- 自托管给 A/B 两条路径（Docker Compose 推荐 / 一键部署），先决条件明确
- 多语言 README 独立文件互链

## Elysia（Bun 框架，极简派）

https://github.com/elysiajs/elysia

- README 几乎只有：名称 + 一句话（Ergonomic Framework for Humans）+ 文档/Discord 链接 + 横幅图
- 适用条件：文档站完善、社区活跃时 README 可以只做门面；文档不全时不可模仿

## 方法论出处

- Making A Great Readme（mattcool.tech, 2025-12）：首屏五件套、徽章 ≤5、电梯陈述正反例、支持预期诚实
- freeCodeCamp README 结构指南（2025-11）：「clone 后 10 分钟跑起来」作为 README 成败标准
- DEV Community 高转化 README（2026-11）：Mermaid 替代架构 PNG、30 秒 Quick Start、目录树注释
- GitLab 官方 README 模板：栏目候选集（Name/Description/Badges/Visuals/Installation/Usage/Support/Roadmap/Contributing/License/Project status）

## 共性规律

1. 首屏回答「是什么、给谁、凭什么」，60 秒内给出可跑路径
2. 表格 > 散文，图 > 段落，可数事实 > 形容词
3. 诚实边界（坑、限制、维护状态）是信任资产不是减分项
4. README 是门面 + 高频路径，深度内容链出去
5. 一切数字、命令、截图与实现同步，改版即更新
