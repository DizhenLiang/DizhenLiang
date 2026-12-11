<div align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="梁迪臻 — AI 工程师 × AI 产品经理：把长任务 Agent 做成可验证的系统与可交付的产品">
</div>

---

## 你好，我是梁迪臻

Monash University 计算机科学学士，现居国内。**求职意向：AI 工程师 / AI 产品经理**——两个身份我做的是同一件事的两个面：让长任务 Agent 的「做完了」变成可查询、可回放、可判断的事实。

工程上，我关心执行权威、崩溃后的确定性重放、并发写入的唯一口径；产品上，我关心用户能不能看见进度、在关键处插入判断、拿到能验收的交付。中间那条线是评测：没有可复算判据，两边的结论都站不住。

## 快速入口

- **简历** — [AI 工程师](https://dizhenliang.github.io/assets/resume-engineer.pdf) · [AI 产品经理](https://dizhenliang.github.io/assets/resume-pm.pdf)
- **介绍片** — [Apex-Agent 79.8s](https://dizhenliang.github.io/assets/apex-agent-promo.mp4)：1920×1080 / 30fps，全代码自绘产品界面，带 BGM/SFX
- **在线主页** — [dizhenliang.github.io](https://dizhenliang.github.io/)：生产设施 / 部署 / 优化 / 评测 / 心得五个展开页
- **现场体验** — [apexagent.cc.cd](https://apexagent.cc.cd)：需登录、国内需代理；控制台当前为空态，产品形态以介绍片为准

## 我做过什么

### Apex-Agent · 长任务 Agent 运行时与评测体系（2026.03–至今，私有项目）

从零搭的一套「会说话的黑匣子」：执行权威只有一个（Temporal Workflow），其余都是派生视图；PostgreSQL 只做可从 History 重建的读模型；看板、轨迹、Live Canvas 都从同一个权威投影出来。

- **工程侧**：Activity 单写入口 + 三层卡口把写权限钉死在一个文件；fail-closed 而非 fail-open；判活只认取活线程心跳，端口在听不算活着。
- **产品侧**：需求进看板、进度浮灵动岛、成品落画布；人与 agent 的边界做成显式授权面，而不是提示词里的一句「请注意」。
- **评测侧**：跑前锁口径、跑后逐格复算；落盘审计与交付判分共用路径解析，宣称交付而零落盘直接 0 分。

数字与口径：1,211 次提交 / 258,283 行自研代码 / 61 个 API 路由 / 162 个测试文件 / 76 条守卫（`git` 在工作区 HEAD 复算，2026-11-02）。**仓库保持私有**，欢迎邮件交流或索取演示；产品形态见上方介绍片。

### 蔡司光学 · 端到端质量数据分析平台（2025.07–至今）

数据分析工程师。从光学量测数据到可追溯的质量分析链路——这段经历给了我一个直到现在还在用的习惯：**先定计数法，再写结论**。

## 我怎么工作

- **断言要能变红** —— 一条永远不会失败的断言不是测试，是装饰。守卫写完必做「红证」：在源码副本上做 8 种改坏，逐条观察到变红才算过。
- **结构强制 > 提示词祈祷** —— 写路径收敛在单文件，静态检查可证伪、零运行时成本；「请诚实」不构成契约。
- **注释只当线索，不当证据** —— 判断「真的在跑」只认调用方计数；`src/` 零调用、触发点为零，注释里写着「每 30s 在跑」也不算接线。
- **数字先定计数法，再写进任何文档** —— 同一范围单遍求和 258,283 行，`xargs wc -l | tail -1` 只剩 71,506；台账 206 行 ≠ 206 个结论，去重后只有 81 格。
- **诚实面对统计效力** —— 每个范式只有 6–7 对配对样本，这些是方向性信号，不是可推广结论；没有样本量支撑的结论宁可不报。

更长的工程取证与产品取舍写在[在线主页](https://dizhenliang.github.io/)的五个展开页里。

## 技术栈

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Temporal](https://img.shields.io/badge/Temporal-6B4EFF?style=flat-square&logo=temporal&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-0078D4?style=flat-square&logo=modelcontextprotocol&logoColor=white)

## 联系

- **求职意向**：AI 工程师 / AI 产品经理
- 邮箱：[liangdizhen@qq.com](mailto:liangdizhen@qq.com)
- GitHub：[@DizhenLiang](https://github.com/DizhenLiang)
- 个人主页：[dizhenliang.github.io](https://dizhenliang.github.io/)
- 简历：[工程师版](https://dizhenliang.github.io/assets/resume-engineer.pdf) · [产品经理版](https://dizhenliang.github.io/assets/resume-pm.pdf)
- 介绍片：[Apex-Agent 79.8s](https://dizhenliang.github.io/assets/apex-agent-promo.mp4)

<!--
  发布说明（不属于渲染内容）：
  1. 本仓库为 GitHub Profile（README.md + assets/readme/hero.svg），是个人主页，不是 Apex-Agent 项目仓库。
  2. 简历 PDF 与介绍片托管在 DizhenLiang/DizhenLiang.github.io 的 assets/ 下。
  3. Apex-Agent / apex-agent-cloud 保持私有；公开的是架构事实、介绍片与体验入口，不含仓库代码。
-->
