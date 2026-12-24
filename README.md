<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:667eea,100:764ba2&amp;height=200&amp;section=header&amp;text=Nihao%20Dong&amp;fontSize=50&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=AI%20Engineer%20%7C%20Agent%20Harnesses%20%7C%20DevOps%20Automation&amp;descSize=16&amp;descAlignY=58&amp;descAlign=50" width="100%" alt="Nihao Dong — AI Engineer, Agent Harnesses, DevOps Automation"/>
</div>

<br/>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=667EEA&center=true&vCenter=true&repeat=true&width=620&height=45&lines=Building+Verifiable+Agent+Workflows;From+Medical+Software+to+Agent+Engineering;Engineering+Harnesses+for+Reliable+Agents)](https://git.io/typing-svg)

</div>

<div align="center">

[Projects](#selected-projects) · [Writing](#recent-blog-posts) · [Experience](#experience) · [Education](#education) · [Tech Blog](https://github.com/TIMPICKLE/tech-blog)

</div>

---

## 🧑‍💻 About Me

```yaml
name: Nihao Dong
location: Shanghai, China
company: United Imaging Medical Technology
role: AI Efficiency Program Team
prev_role: Full Stack Engineer @ WebOIS
focus: Agent Engineering | Agent Harnesses | DevOps Automation
blog: https://github.com/TIMPICKLE/tech-blog
```

I build agents for software engineering workflows. My recent work focuses on the harness around the model: orchestration, tools, context, permission boundaries, failure handling, and verifiable outcomes.

I started in full-stack medical software development with C# / .NET and Angular. Today, I work on AI engineering and developer tooling, connecting coding agents to existing DevOps systems and turning project-specific workflows into reusable components.

---

## 🔭 Current Focus

- 🤖 **Agent harnesses:** separate workflow control from model reasoning, define tool permissions, and check completion against facts and external state
- ⚙️ **DevOps automation:** connect Azure DevOps work items and SonarQube issues to planning, code changes, validation, and reviewable pull requests
- 🧩 **Reusable agent components:** assemble business payloads on a shared runtime, inject versioned knowledge at lifecycle events, and package existing roles as reproducible recipes
- 🔎 **Verification and observability:** record task traces, tool calls, failure details, and acceptance evidence so results can be inspected and regressions tested

---

<a id="selected-projects"></a>

## 🚀 Selected Projects

### [devops-agent-chassis](https://github.com/TIMPICKLE/devops-agent-chassis)

A reusable engineering foundation for DevOps agents, organized around orchestration, connectors, knowledge injection, failure contracts, and observability.

- Python standard-library core with separate business payloads and optional model / MCP integrations
- Objective `DoneCriteria`, explicit tool-entry permission checks, and registered failure-cleanup callbacks
- Versioned Azure CodeAgent and SonarQube role recipes with configuration checks, per-project instances, and file-digest checks
- Runtime evidence, opt-in parallel execution of declared-independent ReAct tools, and OpenAI / Anthropic-compatible model adapters

[Architecture](https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/docs/ARCHITECTURE.md) · [Role recipes](https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/docs/ROLE_RECIPES.md) · [Current capabilities and limits](https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/roadmap/CURRENT_STATE.md)

<details>
<summary>Verification snapshot · September 2026</summary>

The [September 16 implementation record](https://github.com/TIMPICKLE/devops-agent-chassis/blob/main/changelog/role-recipes-2026-09-16.md) reports **418 passed / 1 skipped** in local regression tests. The [role-recipe CI run](https://github.com/TIMPICKLE/devops-agent-chassis/actions/runs/35044157900) passed Python 3.9 / 3.13 recipe checks and offline reuse checks for existing roles.

These checks cover the documented regression and offline integration scope. Enterprise live acceptance and measured productivity gains remain open work.

</details>

### [AzureCodeAgent · Chassis-based implementation](https://github.com/TIMPICKLE/AzureCodeAgent_Base_Agent_chassis)

A controlled coding-agent workflow triggered by Azure DevOps work-item comments. It assembles task intake, planning, Claude Code execution, local checks, and configurable PR delivery on the shared chassis. Business-specific completion criteria and delivery logic stay in the application layer.

### [SonarQube AutoFlow · Microsoft Agent Framework](https://github.com/TIMPICKLE/SonarqubeAutoFlow_MAF)

A code-smell remediation workflow connecting SonarQube, Claude Code, and Azure DevOps through MCP. The project explores a deterministic outer workflow with an agent-driven repair step, and documents the migration from LangGraph to Microsoft Agent Framework.

### [Playbook Studio](https://github.com/TIMPICKLE/playbook-studio-web)

An independent American football tactical workspace for play design, 3D WebGL rehearsal, Coach Film Room teaching, AI-assisted analysis, and team collaboration (5v5 flag and 6–12 player formats).

- **Flat & 3D digital board + Coach Film Room:** instant switch between flat field and WebGL 3D board, timeline pass rehearsal, release/arrival keyframe depth comparisons, and on-device interactive coaching lessons
- **Dual-engine AI workspace (browser-memory BYOK):** in-board AI assistant with preview-first editing, rehearsal, and one-click undo, alongside zero-key AI matchup analysis (diagram fact briefs, 13 coaching principles, and conditional scenarios)
- **Madden library & cloud collaboration:** 13 NFL teams / 1,827 plays (1,056 editable), personnel DEPTH CHARTs, Cloudflare Worker + D1 cloud sync with role-based permissions and 20-version history
- **Agent-ready local deployment:** ships `AGENTS.md` and a 7-phase Agent Skill (`skills/playbook-studio-local-deploy/SKILL.md`) for automated setup

[Live demo](https://playbook-d8gv8tvxiac9ddb6d-1539632452.ap-shanghai.app.tcloudbase.com/editor/index.html) · [English README](https://github.com/TIMPICKLE/playbook-studio-web/blob/main/README.en.md) · [AI guide](https://github.com/TIMPICKLE/playbook-studio-web/blob/main/docs/AI_GUIDE.en.md) · [Engineering note: Loop Agent vs Workflow](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-06-playbook-studio-loop-agent-vs-workflow.md)

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**AI / Agent Engineering**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft_Agent_Framework-0078D4?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-667EEA?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white)

**Frameworks & Tools**

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)

**Patterns:** ReAct · Plan-and-Execute · RAG

**Also:** ASP.NET Core · ABP Framework · GitHub Copilot

</div>

---

<a id="experience"></a>

## 💼 Experience

<table>
  <thead>
    <tr>
      <th align="left" colspan="2">
        <strong>United Imaging Medical Technology</strong> &nbsp;·&nbsp; <sub>Shanghai, China &nbsp;|&nbsp; 2021.12 – Present</sub>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="200" valign="top">
        <strong>2024.12 – Present</strong><br/>
        <img src="https://img.shields.io/badge/Current_Role-667EEA?style=flat-square" alt="Current Role"/>
      </td>
      <td width="640" valign="top">
        <strong>AI Efficiency Program Team</strong><br/>
        <sub>AI Engineering &amp; Developer Tooling</sub>
        <br/><br/>
        • Agent Architecture &amp; Harness Engineering<br/>
        • GitHub Copilot Enterprise Administration &amp; Rollout<br/>
        • MCP Development &amp; AI Tooling
      </td>
    </tr>
    <tr>
      <td width="200" valign="top">
        <strong>2021.12 – 2024.12</strong><br/>
        <sub>3 years</sub>
      </td>
      <td width="640" valign="top">
        <strong>Full Stack Engineer · WebOIS</strong><br/>
        <sub>Medical Software Development</sub>
        <br/><br/>
        • <code>C#</code> / <code>ASP.NET Core</code> / <code>ABP Framework</code><br/>
        • <code>Angular</code> / <code>TypeScript</code><br/>
        • <code>HL7</code> / <code>DICOM</code> Medical Protocol Integration
      </td>
    </tr>
  </tbody>
</table>

---

<a id="education"></a>

## 🎓 Education

<table>
  <tbody>
    <tr>
      <td width="90" align="center" valign="middle">
        <a href="https://www.liverpool.ac.uk/">
          <img src="assets/university-of-liverpool.svg" height="68" alt="University of Liverpool Coat of Arms"/>
        </a>
      </td>
      <td width="590" valign="middle">
        <strong><a href="https://www.liverpool.ac.uk/">University of Liverpool</a></strong><br/>
        MSc Advanced Computer Science<br/>
        <sub>2020 – 2021 &nbsp;·&nbsp; United Kingdom</sub>
      </td>
      <td width="160" align="center" valign="middle">
        <img src="https://img.shields.io/badge/Result-Merit-667EEA?style=flat-square" alt="Merit"/>
      </td>
    </tr>
    <tr>
      <td width="90" align="center" valign="middle">
        <a href="https://www.staffs.ac.uk/">
          <img src="assets/staffordshire-university.svg" width="54" alt="Staffordshire University Emblem"/>
        </a>
      </td>
      <td width="590" valign="middle">
        <strong><a href="https://www.staffs.ac.uk/">Staffordshire University</a></strong><br/>
        BSc Computing Science<br/>
        <sub>2017 – 2020 &nbsp;·&nbsp; United Kingdom</sub>
      </td>
      <td width="160" align="center" valign="middle">
        <img src="https://img.shields.io/badge/Honours-Upper_Second-764BA2?style=flat-square" alt="Upper Second"/>
      </td>
    </tr>
  </tbody>
</table>

---

<a id="recent-blog-posts"></a>

## 📝 Recent Blog Posts

I write in Chinese in **[tech-blog](https://github.com/TIMPICKLE/tech-blog)** about agent architecture, harness engineering, dynamic workflows, memory, knowledge graphs, and practical implementation (alongside a 380-post CSDN archive).

| Published | Article | Type |
| --- | --- | :---: |
| 2026&#8209;12&#8209;24 | [从 WebMCP 到跨 Agent 协作：如何让任务跨会话继续执行？](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-24-webmcp-agent-collaboration-with-dots.md) | `Notes` |
| 2026&#8209;12&#8209;22 | [给 Agent 建个人知识库怎么选？从 Obsidian 文档图谱到 Claude 实体关系图谱的逻辑与场景拆解](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-agent-personal-knowledge-base-obsidian-vs-claude-kg.md) | `Original` |
| 2026&#8209;12&#8209;22 | [用 Claude 构建知识图谱：从非结构化文本到多跳图谱问答](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-knowledge-graph-construction.md) | `Notes` |
| 2026&#8209;12&#8209;22 | [基于向量嵌入的工具搜索：让 Claude 扩展到数千个工具](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-22-tool-search-with-embeddings.md) | `Notes` |
| 2026&#8209;12&#8209;16 | [用动态工作流规模化编排 Subagent](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-16-orchestrate-subagents-with-dynamic-workflows.md) | `Notes` |
| 2026&#8209;12&#8209;16 | [编排器模式：大模型做规划，小模型做执行](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-16-orchestrator-pattern-plan-big-execute-small.md) | `Notes` |
| 2026&#8209;12&#8209;06 | [从一块橄榄球战术板聊起：什么时候用 Loop Agent，什么时候老老实实写流程？](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-12-06-playbook-studio-loop-agent-vs-workflow.md) | `Original` |

<details>
<summary>Earlier posts · November 2026 &amp; Harness highlights</summary>

| Published | Article | Type |
| --- | --- | :---: |
| 2026&#8209;11&#8209;25 | [Agent 记忆的构成要素（The components of agent memory）](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-agent-memory-components.md) | `Notes` |
| 2026&#8209;11&#8209;25 | [用动态工作流实现 Agent “做梦”机制（Dreaming with a dynamic workflow）](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-dreaming-with-dynamic-workflow.md) | `Notes` |
| 2026&#8209;11&#8209;25 | [用动态工作流构建知识 Wiki（Knowledge wiki with a dynamic workflow）](https://github.com/TIMPICKLE/tech-blog/blob/main/posts/2026-11-25-knowledge-wiki-with-dynamic-workflow.md) | `Notes` |
| 2026&#8209;09&#8209;04 | [Agent 的未来属于 Harness，而不只是更强的模型](https://timpickle.blog.csdn.net/article/details/164369841) | `CSDN` |
| 2026&#8209;08&#8209;12 | [AI 智能体评测解密：如何为 Agent 构建可靠、可演进的评测体系](https://timpickle.blog.csdn.net/article/details/163698527) | `CSDN` |

</details>

<br/>

<div align="center">

[![Tech Blog](https://img.shields.io/badge/Tech_Blog-Browse_All_390%2B_Posts-667EEA?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TIMPICKLE/tech-blog)
&nbsp;
[![CSDN Blog](https://img.shields.io/badge/CSDN-Archive-FC5531?style=for-the-badge)](https://blog.csdn.net/dongnihao)

</div>

---

## 📊 GitHub Stats
<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=TIMPICKLE&amp;theme=tokyonight&amp;hide_border=true&amp;background=0D1117" alt="GitHub Streak"/>
</div>

---

## 🏈 Life Beyond Code

<div align="center">

`🏈 American Football (Stingers)` · `🏀 Basketball` · `🎮 PS5 / NS` · `☕ Iced Americano (no sugar)` · `💆 Friday Massage Ritual`

</div>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=TIMPICKLE&amp;color=667eea&amp;style=flat-square&amp;label=Profile+Views" alt="Profile Views"/>
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:667eea,100:764ba2&amp;height=120&amp;section=footer" width="100%" alt="Purple gradient wave footer"/>
