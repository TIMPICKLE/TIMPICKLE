<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-masthead-light.svg" />
  <img src="assets/swiss-masthead-light.svg" width="100%" alt="Nihao Dong — AI Engineer, Agent Harnesses, DevOps Automation" />
</picture>

<br/>

<div align="right">
<sub>
<a href="#selected-work">01 Work</a> &nbsp;·&nbsp;
<a href="#experience">02 Experience</a> &nbsp;·&nbsp;
<a href="#education">03 Education</a> &nbsp;·&nbsp;
<a href="#writing">04 Writing</a> &nbsp;·&nbsp;
<a href="#stack">05 Stack</a> &nbsp;·&nbsp;
<a href="https://github.com/TIMPICKLE/tech-blog">Tech Blog ↗</a> &nbsp;·&nbsp;
<a href="https://blog.csdn.net/dongnihao">CSDN Archive ↗</a>
</sub>
</div>

<br/>

I build agents for software engineering workflows. My work centers on the **harness around the model** — separating deterministic workflow control from model reasoning, structuring short- and long-term memory, enforcing tool permission boundaries, and verifying outcomes against external facts.

I began in full-stack clinical software development on **WebOIS** (`C#` / `.NET` / `Angular`). Today, I work on the **AI Efficiency Program Team** at **United Imaging Medical Technology** in Shanghai, building proactive multi-agent DevOps workflows, enterprise coding-agent tooling, customized LLM gateway infrastructure, and regulatory intelligence agents.

<br/>

<a id="selected-work"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-sec-01-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-sec-01-light.svg" />
  <img src="assets/swiss-sec-01-light.svg" width="100%" alt="01 Selected Work" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/playbook-studio-web">Playbook Studio</a></strong><br/>
        <sub>WebGL 3D · AI · Cloudflare</sub>
        <br/><br/>
        <sub>
          <a href="https://playbook-d8gv8tvxiac9ddb6d-1539632452.ap-shanghai.app.tcloudbase.com/editor/index.html">Live demo ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/playbook-studio-web/blob/main/README.en.md">English README ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/playbook-studio-web/blob/main/docs/AI_GUIDE.en.md">AI feature guide ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-06-playbook-studio-loop-agent-vs-workflow.md">Architecture note ↗</a>
        </sub>
      </td>
      <td width="630" valign="top">
        Independent American football tactical workspace for play design, 3D rehearsal, coaching review, AI-assisted analysis, and team collaboration (5v5 flag and 6–12 player formats).
        <br/><br/>
        • <strong>Flat &amp; 3D Board + Coach Film Room:</strong> instant toggle between flat field and WebGL 3D digital board, pass-timing rehearsal, keyframe depth telemetry, and interactive on-device lessons<br/>
        • <strong>Dual-Engine AI (Browser-Memory BYOK):</strong> preview-first board assistant with one-click undo, plus zero-key matchup analysis with diagram fact briefs, 13 coaching principles, and conditional scenarios<br/>
        • <strong>Madden Library &amp; Team Sync:</strong> 13 NFL teams / 1,827 plays (1,056 editable), personnel DEPTH CHARTs, Cloudflare Worker + D1 cloud sync with role permissions and 20-version history<br/>
        • <strong>Agent-Ready Deployment:</strong> ships <code>AGENTS.md</code> and a 7-phase Agent Skill (<code>skills/playbook-studio-local-deploy/SKILL.md</code>) for automated local setup
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/devops-agent-chassis">devops-agent-chassis</a></strong><br/>
        <sub>Python · Stdlib Runtime</sub>
        <br/><br/>
        <sub>
          <a href="https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/docs/ARCHITECTURE.md">Architecture ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/docs/ROLE_RECIPES.md">Role recipes ↗</a><br/>
          <a href="https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/roadmap/CURRENT_STATE.md">Current state ↗</a>
        </sub>
      </td>
      <td width="630" valign="top">
        Reusable engineering foundation for DevOps agents organized around orchestration, connectors, knowledge injection, failure contracts, and observability.
        <br/><br/>
        • Python standard-library core separating runtime control from business payloads, with optional OpenAI / Anthropic-compatible model and MCP adapters<br/>
        • Objective <code>DoneCriteria</code>, explicit tool-entry permission checks, registered failure-cleanup callbacks, and opt-in parallel ReAct tool execution<br/>
        • Versioned Azure CodeAgent and SonarQube role recipes with configuration checks, per-project instances, file-digest verification, and runtime evidence
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/AzureCodeAgent_Base_Agent_chassis">AzureCodeAgent</a></strong><br/>
        <sub>Chassis · Claude Code</sub>
      </td>
      <td width="630" valign="top">
        Controlled coding-agent workflow triggered by Azure DevOps work-item comments. Assembles task intake, planning, Claude Code execution, local verification, and configurable PR delivery on the shared chassis while keeping business criteria in the application layer.
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong><a href="https://github.com/TIMPICKLE/SonarqubeAutoFlow_MAF">SonarQube AutoFlow</a></strong><br/>
        <sub>MAF · MCP · SonarQube</sub>
      </td>
      <td width="630" valign="top">
        Code-smell remediation workflow connecting SonarQube, Claude Code, and Azure DevOps through MCP. Pairs a deterministic outer pipeline with an agent-driven repair step and documents the migration from LangGraph to Microsoft Agent Framework.
      </td>
    </tr>
  </tbody>
</table>

<details>
<summary>Verification snapshot · devops-agent-chassis (September 2026)</summary>

The [September 16 implementation record](https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/changelog/role-recipes-2026-09-16.md) reports **418 passed / 1 skipped** in local regression tests. The [role-recipe CI run](https://github.com/TIMPICKLE/devops-agent-chassis/actions/runs/35044157900) passed Python 3.9 / 3.13 recipe checks and offline reuse checks for existing roles. Enterprise live acceptance and measured productivity gains remain open work.

</details>

<br/>

<a id="experience"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-sec-02-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-sec-02-light.svg" />
  <img src="assets/swiss-sec-02-light.svg" width="100%" alt="02 Experience" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="210" valign="top">
        <strong>2024.12 — Present</strong><br/>
        <sub>Current · Shanghai</sub>
        <br/><br/>
        <sub>United Imaging<br/>Medical Technology</sub>
      </td>
      <td width="630" valign="top">
        <strong>AI Efficiency Program Team</strong><br/>
        <sub>AI Engineering · Agent Harnesses · Enterprise AI Tooling</sub>
        <br/><br/>
        • <strong>AI Tooling Governance, Training &amp; Analytics:</strong> Managed enterprise rollout, developer training, and enablement for <code>GitHub Copilot</code>, <code>Codex</code>, and <code>Claude Code</code>; analyzed internal developer usage data to track adoption and guide enablement strategy<br/>
        • <strong>LLM Gateway Customization (<code>New API</code>):</strong> Performed secondary development on <code>New API</code> to support dynamic model parameter updates and centralized internal model routing<br/>
        • <strong>Azure DevOps × Feishu Proactive Agent Team:</strong> Built AI engineering automation for internal <code>Azure DevOps</code> by embedding coding agents and integrating <code>Feishu</code> — enabling multi-agent collaboration, short- and long-term memory persistence, and work-item-driven proactive agent teams alongside reusable <code>MCP</code> tooling<br/>
        • <strong>FDA Regulatory Intelligence Agent:</strong> Developed a <code>Feishu</code> bot-driven monitoring agent to track U.S. <code>FDA</code> regulatory updates and medical-device intelligence
      </td>
    </tr>
    <tr>
      <td width="210" valign="top">
        <strong>2021.12 — 2024.12</strong><br/>
        <sub>3 years · Shanghai</sub>
        <br/><br/>
        <sub>United Imaging<br/>Medical Technology</sub>
      </td>
      <td width="630" valign="top">
        <strong>Full Stack Engineer · WebOIS</strong><br/>
        <sub>Web Oncology Information System · Clinical Software</sub>
        <br/><br/>
        • <strong>Core Clinical Modules:</strong> Designed and delivered the <strong>Personnel Information Management</strong>, <strong>Report Template</strong>, and <strong>Mobile Messaging &amp; Communication</strong> modules for the Web Oncology Information System (<code>WebOIS</code>)<br/>
        • <strong>Hospital Production Operations:</strong> Deployed and continuously running in clinical production across major hospitals including <strong>Ruijin Hospital</strong>, <strong>Renji Hospital</strong>, and <strong>Peking Union Medical College Hospital (PUMCH)</strong><br/>
        • <strong>Architecture &amp; Protocols:</strong> Full-stack engineering with <code>C#</code> / <code>ASP.NET Core</code> / <code>ABP Framework</code> and <code>Angular</code> / <code>TypeScript</code>, integrating clinical workflows over <code>HL7</code> and <code>DICOM</code> protocols
      </td>
    </tr>
  </tbody>
</table>

<br/>

<a id="education"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-sec-03-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-sec-03-light.svg" />
  <img src="assets/swiss-sec-03-light.svg" width="100%" alt="03 Education" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="90" align="center" valign="middle">
        <a href="https://www.liverpool.ac.uk/">
          <img src="assets/university-of-liverpool.svg" height="62" alt="University of Liverpool Coat of Arms" />
        </a>
      </td>
      <td width="570" valign="middle">
        <strong><a href="https://www.liverpool.ac.uk/">University of Liverpool</a></strong><br/>
        MSc Advanced Computer Science<br/>
        <sub>United Kingdom</sub>
      </td>
      <td width="180" align="right" valign="middle">
        <strong>Merit</strong><br/>
        <sub>2020 — 2021</sub>
      </td>
    </tr>
    <tr>
      <td width="90" align="center" valign="middle">
        <a href="https://www.staffs.ac.uk/">
          <img src="assets/staffordshire-university.svg" width="48" alt="Staffordshire University Emblem" />
        </a>
      </td>
      <td width="570" valign="middle">
        <strong><a href="https://www.staffs.ac.uk/">Staffordshire University</a></strong><br/>
        BSc Computing Science<br/>
        <sub>United Kingdom</sub>
      </td>
      <td width="180" align="right" valign="middle">
        <strong>Upper Second</strong><br/>
        <sub>2017 — 2020</sub>
      </td>
    </tr>
  </tbody>
</table>

<br/>

<a id="writing"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-sec-04-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-sec-04-light.svg" />
  <img src="assets/swiss-sec-04-light.svg" width="100%" alt="04 Writing" />
</picture>

I write in Chinese in **[TIMPICKLE/tech-blog](https://github.com/TIMPICKLE/tech-blog)** on agent architecture, harness engineering, dynamic workflows, memory, knowledge graphs, and production engineering notes (alongside 380 archived CSDN posts).

<table>
  <thead>
    <tr>
      <th width="115" align="left">Published</th>
      <th width="635" align="left">Article</th>
      <th width="90" align="center">Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;24</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-24-webmcp-agent-collaboration-with-dots.md">从 WebMCP 到跨 Agent 协作：如何让任务跨会话继续执行？</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;22</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-agent-personal-knowledge-base-obsidian-vs-claude-kg.md">给 Agent 建个人知识库怎么选？从 Obsidian 文档图谱到 Claude 实体关系图谱的逻辑与场景拆解</a></td>
      <td width="90" align="center"><code>Original</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;22</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-knowledge-graph-construction.md">用 Claude 构建知识图谱：从非结构化文本到多跳图谱问答</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;22</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-tool-search-with-embeddings.md">基于向量嵌入的工具搜索：让 Claude 扩展到数千个工具</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;16</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-16-orchestrate-subagents-with-dynamic-workflows.md">用动态工作流规模化编排 Subagent</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;16</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-16-orchestrator-pattern-plan-big-execute-small.md">编排器模式：大模型做规划，小模型做执行</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;12&#8209;06</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-06-playbook-studio-loop-agent-vs-workflow.md">从一块橄榄球战术板聊起：什么时候用 Loop Agent，什么时候老老实实写流程？</a></td>
      <td width="90" align="center"><code>Original</code></td>
    </tr>
  </tbody>
</table>

<details>
<summary>Earlier posts · November 2026 &amp; Harness highlights</summary>

<table>
  <thead>
    <tr>
      <th width="115" align="left">Published</th>
      <th width="635" align="left">Article</th>
      <th width="90" align="center">Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="115"><code>2026&#8209;11&#8209;25</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-agent-memory-components.md">Agent 记忆的构成要素（The components of agent memory）</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;11&#8209;25</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-dreaming-with-dynamic-workflow.md">用动态工作流实现 Agent “做梦”机制（Dreaming with a dynamic workflow）</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;11&#8209;25</code></td>
      <td width="635"><a href="https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-knowledge-wiki-with-dynamic-workflow.md">用动态工作流构建知识 Wiki（Knowledge wiki with a dynamic workflow）</a></td>
      <td width="90" align="center"><code>Notes</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;09&#8209;04</code></td>
      <td width="635"><a href="https://timpickle.blog.csdn.net/article/details/164369841">Agent 的未来属于 Harness，而不只是更强的模型</a></td>
      <td width="90" align="center"><code>CSDN</code></td>
    </tr>
    <tr>
      <td width="115"><code>2026&#8209;08&#8209;12</code></td>
      <td width="635"><a href="https://timpickle.blog.csdn.net/article/details/163698527">AI 智能体评测解密：如何为 Agent 构建可靠、可演进的评测体系</a></td>
      <td width="90" align="center"><code>CSDN</code></td>
    </tr>
  </tbody>
</table>

</details>

<sub><a href="https://github.com/TIMPICKLE/tech-blog"><strong>Browse all 390+ posts in tech-blog ↗</strong></a> &nbsp;·&nbsp; <a href="https://blog.csdn.net/dongnihao">CSDN legacy archive ↗</a></sub>

<br/><br/>

<a id="stack"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-sec-05-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-sec-05-light.svg" />
  <img src="assets/swiss-sec-05-light.svg" width="100%" alt="05 Stack and Beyond" />
</picture>

<table>
  <tbody>
    <tr>
      <td width="210" valign="top"><strong>Languages</strong></td>
      <td width="630"><code>Python</code> &nbsp;·&nbsp; <code>TypeScript</code> &nbsp;·&nbsp; <code>C#</code> &nbsp;·&nbsp; <code>JavaScript</code></td>
    </tr>
    <tr>
      <td width="210" valign="top"><strong>AI &amp; Agent Engineering</strong></td>
      <td width="630"><code>Agent Harnesses</code> &nbsp;·&nbsp; <code>MCP</code> &nbsp;·&nbsp; <code>Claude Code</code> &nbsp;·&nbsp; <code>Codex</code> &nbsp;·&nbsp; <code>GitHub Copilot</code> &nbsp;·&nbsp; <code>LangGraph</code> &nbsp;·&nbsp; <code>Microsoft Agent Framework</code> &nbsp;·&nbsp; <code>New API</code> &nbsp;·&nbsp; <code>ReAct</code> &nbsp;·&nbsp; <code>Plan-and-Execute</code> &nbsp;·&nbsp; <code>RAG</code></td>
    </tr>
    <tr>
      <td width="210" valign="top"><strong>Frameworks &amp; Platform</strong></td>
      <td width="630"><code>ASP.NET Core</code> &nbsp;·&nbsp; <code>ABP Framework</code> &nbsp;·&nbsp; <code>Angular</code> &nbsp;·&nbsp; <code>Cloudflare Workers / D1</code> &nbsp;·&nbsp; <code>PostgreSQL</code> &nbsp;·&nbsp; <code>Redis</code> &nbsp;·&nbsp; <code>RabbitMQ</code> &nbsp;·&nbsp; <code>Docker</code> &nbsp;·&nbsp; <code>Azure DevOps</code> &nbsp;·&nbsp; <code>Feishu</code> &nbsp;·&nbsp; <code>HL7 / DICOM</code></td>
    </tr>
    <tr>
      <td width="210" valign="top"><strong>Beyond Code</strong></td>
      <td width="630">American Football (Stingers) &nbsp;·&nbsp; Basketball &nbsp;·&nbsp; PS5 / NS &nbsp;·&nbsp; Iced Americano (no sugar) &nbsp;·&nbsp; Friday Massage Ritual</td>
    </tr>
  </tbody>
</table>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swiss-footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/swiss-footer-light.svg" />
  <img src="assets/swiss-footer-light.svg" width="100%" alt="Nihao Dong — Shanghai" />
</picture>
