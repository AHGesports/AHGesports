# Arshia Hemati

Full-stack engineer building AI automation products, workflow tools, and practical web apps.

<p>
  <a href="https://www.arshiahemati.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-arshiahemati.com-111111?style=for-the-badge&logo=vercel&logoColor=white"></a>
  <a href="https://linkedin.com/in/arshia-hemati-5358742ab"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Arshia%20Hemati-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:arshia.hemati@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-arshia.hemati%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

I like building products that turn messy workflows into something people can actually use: browser automation, job queues, agent workflows, dashboards, local tools, and polished frontends.

Some of my bigger projects are private or commercial, so this profile focuses on the public previews and the parts I can show clearly.

## Project previews

### Elyt

AI-powered browser automation platform with workflow execution, browser profile orchestration, scheduling, queue workers, and multi-provider LLM support.

<a href="https://www.arshiahemati.com/video/video.mp4">
  <img src="https://www.arshiahemati.com/video/poster.webp" alt="Elyt workflow builder preview" width="100%">
</a>

[Watch demo video](https://www.arshiahemati.com/video/video.mp4) | [Visit Elyt](https://elyt-ai.com/)

What I built into it:

- Visual workflow execution for browser tasks.
- Multi-profile browser automation flows.
- OpenAI, Anthropic, Gemini, Groq, Ollama, and LangChain integration.
- Node.js/Express backend, FastAPI automation service, Playwright, browser-use, BullMQ/Redis, Tauri desktop packaging, OpenAPI contracts, Jest, pytest, and Playwright tests.

### Synth

Agent and workflow management platform in development. It started from the lessons learned while building Elyt: agents need state, tools, retries, isolation, and a way to run useful work without turning the whole system into a black box.

<img src="https://www.arshiahemati.com/assets/simNeon.svg" alt="Synth agent workflow preview" width="100%">

Focus areas:

- Long-running agent workflows.
- Database-per-tenant design.
- Database branching experiments for isolated agent state and memory.
- Integrations with local and cloud-hosted services.

### Career Ops

AI-assisted job search system built around repeatable workflows instead of scattered notes.

- Job pipeline tracking.
- Resume/report generation.
- Batch processing for job opportunities.
- Automation skills for scanning, evaluating, and organizing job leads.

[View repository](https://github.com/AHGesports/career-ops)

### Life Workout Tracker

Small local tracker for life and workout metrics using editable TSV files and static HTML graphs.

- Simple file-based data entry.
- Weight trend charts.
- Workout consistency views.
- No heavy app stack for something that should stay easy to maintain.

[View repository](https://github.com/AHGesports/life-workout-tracker)

### Portfolio

My personal portfolio site, built with Astro and Tailwind CSS.

- Custom project sections for Elyt and Synth.
- Skills grouped by domain instead of one giant list.
- Contact flow with email and booking links.
- Static deployment focused on speed and easy hosting.

[Live site](https://www.arshiahemati.com) | [View repository](https://github.com/AHGesports/litefolio)

## Stack I use most

```text
Languages:        C#, TypeScript, JavaScript, SQL, PL/SQL, Python, C
Backend:          .NET, ASP.NET MVC/Web API/Core, Node.js, Express, Fastify, FastAPI
Frontend:         Angular, Astro, Tailwind CSS, Bootstrap, RxJS, Razor, jQuery
Databases:        Oracle, PostgreSQL, SQL Server, MySQL, Neon, LowDB
Automation/AI:    Playwright, Puppeteer, Selenium, browser-use, LangChain, MCP, OpenAI, Anthropic, Gemini
Infrastructure:   Docker, Azure, Vercel, GitHub Actions, GitLab, Gitea, Linux
Product work:     workflow builders, dashboards, schedulers, file processing, PDF/Excel, barcodes, QR codes
```

## How I build

- Keep the first version simple enough to finish.
- Split systems into services only when the boundary is real.
- Use tests where they protect behavior, contracts, and hard-to-reproduce bugs.
- Prefer boring, debuggable code over clever code.
- Document the parts that would slow down the next person.

## Current focus

- AI browser automation.
- Workflow builders and agent orchestration.
- Practical products with clean UX, useful logs, and maintainable architecture.
