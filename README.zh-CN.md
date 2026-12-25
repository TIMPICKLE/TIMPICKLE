<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-masthead-light.svg" />
  <img src="assets/swiss-zh-masthead-light.svg" width="100%" alt="Nihao Dong — AI 工程师，Agent Harness 与 DevOps 自动化" />
</picture>

<br/>

<div align="right">
<sub>
<a href="https://github.com/TIMPICKLE"><strong>English</strong></a> · <strong>简体中文</strong> &nbsp;&nbsp;|&nbsp;&nbsp;
<a href="#selected-work">01 精选项目</a> &nbsp;·&nbsp;
<a href="#experience">02 工作经历</a> &nbsp;·&nbsp;
<a href="#education">03 教育背景</a> &nbsp;·&nbsp;
<a href="#writing">04 技术博客</a> &nbsp;·&nbsp;
<a href="#stack">05 技术栈</a> &nbsp;·&nbsp;
<a href="https://github.com/TIMPICKLE/tech-blog">Tech Blog ↗</a> &nbsp;·&nbsp;
<a href="https://blog.csdn.net/dongnihao">CSDN 归档 ↗</a>
</sub>
</div>

<br/>

我专注于面向软件工程工作流的 AI Agent 建设，核心工作围绕模型之外的工程底座（<strong>Agent Harness</strong>）展开——将确定性的流程控制与模型推理分离，构建长短期记忆、工具权限边界、失败契约以及基于外部事实的可验证交付。

早期从事医疗软件全栈开发（<strong>WebOIS</strong> Web 肿瘤信息系统，`C#` / `.NET` / `Angular`）；目前就职于上海 <strong>联影医疗（United Imaging Medical Technology）</strong> 的 <strong>AI Efficiency Program Team</strong>，负责企业级 AI 研发工具治理与教学、内部模型网关二次开发、Azure DevOps × 飞书主动驱动式多 Agent 协作平台，以及美国 FDA 法规情报监测 Agent。

<br/>

<a id="selected-work"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-sec-01-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-sec-01-light.svg" />
  <img src="assets/swiss-zh-sec-01-light.svg" width="100%" alt="01 精选项目" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/playbook-studio-web">Playbook Studio</a></strong><br/>
        <sub>WebGL 3D · AI · Cloudflare</sub>
        <br/><br/>
        <sub>
          <a href="https://playbook-d8gv8tvxiac9ddb6d-1539632452.ap-shanghai.app.tcloudbase.com/editor/index.html">在线体验 ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/playbook-studio-web/blob/main/README.md">中文文档 ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/playbook-studio-web/blob/main/docs/AI_GUIDE.md">AI 功能详解 ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-06-playbook-studio-loop-agent-vs-workflow.md">架构复盘笔记 ↗</a>
        </sub>
      </td>
      <td width="630" valign="top">
        独立实现的美式橄榄球战术工作台，覆盖布阵绘线、3D 球场演练、教练讲解台、AI 辅助分析与云端球队协作（支持 5 人腰旗与 6–12 人制）。
        <br/><br/>
        • <strong>平面 / 3D 数字球场与教练讲解台：</strong>支持传统平面与 WebGL 3D 球场一键切换、传球时序拖轴演练、出手/到达关键帧纵深实测及本机投屏提问课件<br/>
        • <strong>双引擎 AI（纯浏览器内存 BYOK）：</strong>板内 AI 助手支持先预览再应用、演练微调与一键撤销；AI 战局分析免 API Key 即可输出高对比攻防叠图、图面事实简报、13 条教练原则与条件化推演<br/>
        • <strong>Madden 战术库与团队协作：</strong>内置 13 支 NFL 球队 1,827 套战术（1,056 套可编辑）、人员组 DEPTH CHART，基于 Cloudflare Worker + D1 实现角色权限控制与最近 20 个历史版本恢复<br/>
        • <strong>面向 Agent 的一键部署：</strong>内置 <code>AGENTS.md</code> 与 7 阶段标准部署 Skill（<code>skills/playbook-studio-local-deploy/SKILL.md</code>），可直接交给编码 Agent 完成本地完整部署
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/devops-agent-chassis">devops-agent-chassis</a></strong><br/>
        <sub>Python · 标准库底座</sub>
        <br/><br/>
        <sub>
          <a href="https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/docs/ARCHITECTURE.md">架构设计 ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/docs/ROLE_RECIPES.md">角色配方 ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/roadmap/CURRENT_STATE.md">当前能力边界 ↗</a>
        </sub>
      </td>
      <td width="630" valign="top">
        面向 DevOps 数字员工的可复用工程底盘，围绕流程编排、外部接入、知识注入时机、失败契约与运行时可观测构建。
        <br/><br/>
        • Python 标准库内核，将底层运行时与业务载荷解耦，提供可选 OpenAI / Anthropic 兼容模型与 MCP 适配层<br/>
        • 支持客观验收条件 <code>DoneCriteria</code>、工具入口显式权限校验、失败清理回调注册以及声明独立工具的并发 ReAct 执行<br/>
        • 提供版本化的 Azure CodeAgent 与 SonarQube 角色配方，内置配置校验、按项目实例化、文件摘要校验与运行证据留痕
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/AzureCodeAgent_Base_Agent_chassis">AzureCodeAgent</a></strong><br/>
        <sub>Chassis · Claude Code</sub>
      </td>
      <td width="630" valign="top">
        基于共享底盘构建的受控编码 Agent 工作流：由 Azure DevOps 工作项评论触发，串联需求接收、LLM 规划、Claude Code 编码执行、本地验证与可控 PR 交付，将业务验收规则清晰收敛在应用层。
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/SonarqubeAutoFlow_MAF">SonarQube AutoFlow</a></strong><br/>
        <sub>MAF · MCP · SonarQube</sub>
      </td>
      <td width="630" valign="top">
        通过 MCP 串联 SonarQube、Claude Code 与 Azure DevOps 的代码异味自动修复工作流，探索“确定性外层流程 + Agent 驱动修复节点”的混合模式，并完整记录从 LangGraph 迁移至 Microsoft Agent Framework 的工程实践。
      </td>
    </tr>
  </tbody>
</table>

<br/>

<a id="experience"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-sec-02-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-sec-02-light.svg" />
  <img src="assets/swiss-zh-sec-02-light.svg" width="100%" alt="02 工作经历" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="210" valign="top">
        <strong>2024.12 — 至今</strong><br/>
        <sub>在职 · 上海</sub>
        <br/><br/>
        <sub>联影医疗<br/>United Imaging</sub>
      </td>
      <td width="630" valign="top">
        <strong>AI Efficiency Program Team（AI 效能提升项目组）</strong><br/>
        <sub>AI 工程 · Agent Harness · 企业级 AI 研发平台</sub>
        <br/><br/>
        • <strong>AI 研发工具管理、教学与数据分析：</strong>负责企业内部 <code>GitHub Copilot</code>、<code>Codex</code>、<code>Claude Code</code> 等 AI 工具的治理推广与培训教学，并协助开展企业内部人员使用数据分析，驱动工具落地与效能评估<br/>
        • <strong>内部模型网关二次开发（<code>New API</code>）：</strong>基于 <code>New API</code> 进行二次开发，实现模型参数的动态更新与企业内部模型资源的统一调度<br/>
        • <strong>Azure DevOps × 飞书主动驱动式 Agent Team：</strong>围绕企业内部代码平台 <code>Azure DevOps</code> 推进 AI 提效，接入 Code Agent 并打通 <code>飞书（Feishu）</code>，实现多 Agent 协作、长短期记忆存储与基于工作项的主动驱动式 Agent Team，同时沉淀 <code>MCP</code> 工具与工程底座<br/>
        • <strong>美国 FDA 法规信息监测 Agent：</strong>基于飞书机器人构建美国国家药检局（<code>FDA</code>）信息监测 Agent，实现海外药械监管动态的自动化采集与推送
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong>2021.12 — 2024.12</strong><br/>
        <sub>3 年 · 上海</sub>
        <br/><br/>
        <sub>联影医疗<br/>United Imaging</sub>
      </td>
      <td width="630" valign="top">
        <strong>全栈开发工程师 · WebOIS（Web 肿瘤信息系统）</strong><br/>
        <sub>临床医疗软件 · 全栈研发</sub>
        <br/><br/>
        • <strong>核心临床业务模块：</strong>负责 Web 肿瘤信息系统（<code>WebOIS</code>）的<strong>人员信息管理模块</strong>、<strong>报告模板模块</strong>及<strong>移动端消息通讯模块</strong>的设计与开发<br/>
        • <strong>头部医院稳定运行：</strong>系统已在<strong>瑞金医院</strong>、<strong>仁济医院</strong>、<strong>协和医院</strong>等多家大型医院临床生产环境中持续运行<br/>
        • <strong>全栈架构与医疗协议：</strong>基于 <code>C#</code> / <code>ASP.NET Core</code> / <code>ABP Framework</code> 与 <code>Angular</code> / <code>TypeScript</code> 研发，负责 <code>HL7</code> 与 <code>DICOM</code> 医疗标准协议集成
      </td>
    </tr>
  </tbody>
</table>

<br/>

<a id="education"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-sec-03-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-sec-03-light.svg" />
  <img src="assets/swiss-zh-sec-03-light.svg" width="100%" alt="03 教育背景" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="90" align="center" valign="middle">
        <a href="https://www.liverpool.ac.uk/">
          <img src="assets/university-of-liverpool.svg" height="62" alt="利物浦大学校徽" />
        </a>
      </td>
      <td width="570" valign="middle">
        <strong><a href="https://www.liverpool.ac.uk/">利物浦大学 · University of Liverpool</a></strong><br/>
        高级计算机科学硕士（MSc Advanced Computer Science）<br/>
        <sub>英国</sub>
      </td>
      <td width="180" align="right" valign="middle">
        <strong>Merit</strong><br/>
        <sub>2020 — 2021</sub>
      </td>
    </tr>
    <tr>
      <td width="90" align="center" valign="middle">
        <a href="https://www.staffs.ac.uk/">
          <img src="assets/staffordshire-university.svg" width="48" alt="斯塔福德郡大学校徽" />
        </a>
      </td>
      <td width="570" valign="middle">
        <strong><a href="https://www.staffs.ac.uk/">斯塔福德郡大学 · Staffordshire University</a></strong><br/>
        计算机科学学士（BSc Computing Science）<br/>
        <sub>英国</sub>
      </td>
      <td width="180" align="right" valign="middle">
        <strong>Upper Second (2:1)</strong><br/>
        <sub>2017 — 2020</sub>
      </td>
    </tr>
  </tbody>
</table>

<br/>

<a id="writing"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-sec-04-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-sec-04-light.svg" />
  <img src="assets/swiss-zh-sec-04-light.svg" width="100%" alt="04 技术博客" />
</picture>

在 **[TIMPICKLE/tech-blog](https://github.com/TIMPICKLE/tech-blog)** 持续记录 Agent 架构、Harness 工程、动态工作流、记忆系统、知识图谱与一线工程复盘（同时完整归档了 380 篇 CSDN 历史文章）。

<table>
  <thead>
    <tr>
      <th width="115" align="left">发布日期</th>
      <th width="645" align="left">文章标题</th>
      <th width="80" align="center">分类</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;24</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-24-webmcp-agent-collaboration-with-dots.md">从 WebMCP 到跨 Agent 协作：如何让任务跨会话继续执行？</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;22</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-agent-personal-knowledge-base-obsidian-vs-claude-kg.md">给 Agent 建个人知识库怎么选？从 Obsidian 文档图谱到 Claude 实体关系图谱的逻辑与场景拆解</a></td>
      <td width="80" align="center"><code>原创</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;22</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-knowledge-graph-construction.md">用 Claude 构建知识图谱：从非结构化文本到多跳图谱问答</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;22</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-tool-search-with-embeddings.md">基于向量嵌入的工具搜索：让 Claude 扩展到数千个工具</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;16</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-16-orchestrate-subagents-with-dynamic-workflows.md">用动态工作流规模化编排 Subagent</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;16</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-16-orchestrator-pattern-plan-big-execute-small.md">编排器模式：大模型做规划，小模型做执行</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;06</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-06-playbook-studio-loop-agent-vs-workflow.md">从一块橄榄球战术板聊起：什么时候用 Loop Agent，什么时候老老实实写流程？</a></td>
      <td width="80" align="center"><code>原创</code></td>
    </tr>
  </tbody>
</table>

<details>
<summary>更多近期文章 · 2026 年 11 月与 Harness 精选</summary>

<table>
  <thead>
    <tr>
      <th width="115" align="left">发布日期</th>
      <th width="645" align="left">文章标题</th>
      <th width="80" align="center">分类</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="115"><code>2026&#8209;11&#8209;25</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-agent-memory-components.md">Agent 记忆的构成要素（The components of agent memory）</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;11&#8209;25</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-dreaming-with-dynamic-workflow.md">用动态工作流实现 Agent “做梦”机制（Dreaming with a dynamic workflow）</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;11&#8209;25</code></td>
      <td width="645"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-knowledge-wiki-with-dynamic-workflow.md">用动态工作流构建知识 Wiki（Knowledge wiki with a dynamic workflow）</a></td>
      <td width="80" align="center"><code>解读</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;09&#8209;04</code></td>
      <td width="645"><a href="https://timpickle.blog.csdn.net/article/details/164369841">Agent 的未来属于 Harness，而不只是更强的模型</a></td>
      <td width="80" align="center"><code>CSDN</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;08&#8209;12</code></td>
      <td width="645"><a href="https://timpickle.blog.csdn.net/article/details/163698527">AI 智能体评测解密：如何为 Agent 构建可靠、可演进的评测体系</a></td>
      <td width="80" align="center"><code>CSDN</code></td>
    </tr>
  </tbody>
</table>

</details>

<sub><a href="https://github.com/TIMPICKLE/tech-blog"><strong>浏览 tech-blog 全部 390+ 篇文章 ↗</strong></a> &nbsp;·&nbsp; <a href="https://blog.csdn.net/dongnihao">CSDN 历史博客 ↗</a></sub>

<br/><br/>

<a id="stack"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-sec-05-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-sec-05-light.svg" />
  <img src="assets/swiss-zh-sec-05-light.svg" width="100%" alt="05 技术栈与生活" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="210" valign="top"><strong>编程语言</strong></td>
      <td width="630"><code>Python</code> &nbsp;·&nbsp; <code>TypeScript</code> &nbsp;·&nbsp; <code>C#</code> &nbsp;·&nbsp; <code>JavaScript</code></td>
    </tr>
    <tr>
      <td width="210" valign="top"><strong>AI 与 Agent 工程</strong></td>
      <td width="630"><code>Agent Harnesses</code> &nbsp;·&nbsp; <code>MCP</code> &nbsp;·&nbsp; <code>Claude Code</code> &nbsp;·&nbsp; <code>Codex</code> &nbsp;·&nbsp; <code>GitHub Copilot</code> &nbsp;·&nbsp; <code>LangGraph</code> &nbsp;·&nbsp; <code>Microsoft Agent Framework</code> &nbsp;·&nbsp; <code>New API</code> &nbsp;·&nbsp; <code>ReAct</code> &nbsp;·&nbsp; <code>Plan-and-Execute</code> &nbsp;·&nbsp; <code>RAG</code></td>
    </tr>
    <tr>
      <td width="210" valign="top"><strong>框架与平台</strong></td>
      <td width="630"><code>ASP.NET Core</code> &nbsp;·&nbsp; <code>ABP Framework</code> &nbsp;·&nbsp; <code>Angular</code> &nbsp;·&nbsp; <code>Cloudflare Workers / D1</code> &nbsp;·&nbsp; <code>PostgreSQL</code> &nbsp;·&nbsp; <code>Redis</code> &nbsp;·&nbsp; <code>RabbitMQ</code> &nbsp;·&nbsp; <code>Docker</code> &nbsp;·&nbsp; <code>Azure DevOps</code> &nbsp;·&nbsp; <code>飞书（Feishu）</code> &nbsp;·&nbsp; <code>HL7 / DICOM</code></td>
    </tr>
    <tr>
      <td width="210" valign="top"><strong>代码之外</strong></td>
      <td width="630">美式橄榄球（Stingers） &nbsp;·&nbsp; 篮球 &nbsp;·&nbsp; PS5 / NS &nbsp;·&nbsp; 冰美式（不加糖） &nbsp;·&nbsp; 周五按摩仪式</td>
    </tr>
  </tbody>
</table>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-zh-footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-zh-footer-light.svg" />
  <img src="assets/swiss-zh-footer-light.svg" width="100%" alt="Nihao Dong — 上海" />
</picture>
