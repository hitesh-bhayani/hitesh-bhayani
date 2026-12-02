# Hitesh Bhayani

### Lead Frontend / Full-Stack Engineer · AI-augmented engineering · Platform migrations

Engineer with **10 years** in enterprise SaaS, EdTech and real-time gaming, currently leading a team of 4 at TapClicks. I take on work that has stalled or has no owner, such as a mid-flight framework migration or a security clean-up, and turn it into something the team can keep running without me. Based in Bengaluru.

---

## Selected work

| Project | What it shows | Stack | Links |
|---|---|---|---|
| [**agentic-pr-review**](https://github.com/hitesh-bhayani/agentic-pr-review) | A GitHub Action that checks a pull request against the ticket it claims to implement, using Claude: requirement coverage, likely regressions and overlap with other open PRs, in one comment that updates on every push. A human makes the final call. | JavaScript, GitHub Actions, Claude API | [Live page](https://hitesh-bhayani.github.io/agentic-pr-review/) |
| [**signals-playground**](https://github.com/hitesh-bhayani/signals-playground) | The same reactive graph and benchmarks on Vue reactivity, Preact Signals, Solid, alien-signals and the TC39 Signals polyfill: glitch-freedom, lazy vs eager evaluation and batching, side by side. | JavaScript, Vite | [Live demo](https://hitesh-bhayani.github.io/signals-playground/) |
| [**MindVault**](https://github.com/hitesh-bhayani/MindVault) | A local bookmark manager that tags links with a language model running on your own machine, so nothing leaves it. | Python, FastHTML, SQLite, Ollama | |
| [**MetaShield**](https://github.com/hitesh-bhayani/metashield) | Inspect, edit and export metadata for images and PDFs entirely in the browser. Nothing is uploaded. | React, TypeScript, Vite | [Live demo](https://hitesh-bhayani.github.io/metashield/) |

Two smaller apps built in about 30 minutes each, as quick exercises with an AI-assisted workflow: [Focus Flow](https://github.com/hitesh-bhayani/focus-flow) ([live](https://hitesh-bhayani.github.io/focus-flow/)) and [Crypto Pulse](https://github.com/hitesh-bhayani/crypto-pulse) ([live](https://hitesh-bhayani.github.io/crypto-pulse/)).

---

## Experience

**Lead Frontend Engineer, TapClicks** (Oct 2024 to present)

- **Platform migration:** took over a stalled **AngularJS to Vue** migration of the core reporting platform and carried it to production (dashboards, widgets, Report Studio and export) for **500+ enterprise accounts**, including a full rewrite of a core service that could not be ported incrementally.
- **No downtime:** ran legacy and modern stacks side by side, module by module, so feature work continued throughout. Shipped Pivot Table, PowerPoint export and Permalink inside the migration window.
- **Leverage:** built the shared component library and design system the platform now runs on; introduced code splitting and lazy loading, and used P95/P99 benchmarking to find and fix production bottlenecks.
- **Application security:** started the team's security remediation program and added a **Semgrep gate to CI** that blocks only newly introduced issues, so legacy noise does not punish the team.
- **Agentic engineering:** built an agentic PR-review workflow (Jira ticket, PR and related changes in; requirement coverage, regressions and conflicts out) with a human making the final call, and a Claude API tool that builds demo dashboards through the product's own APIs and verifies them with a Chrome extension.

**Before this**

- **SportyBet (Apertum Online), Senior Frontend Engineer:** cut load time **30%** and grew engagement **25%** on the platform's highest-traffic surface (Vue.js, GSAP).
- **upGrad, Senior Software Engineer:** rebuilt core marketing pages in Next.js with SSR, lifting visitor-to-lead conversion **20%** and lead-to-payment **5%**.
- **TapClicks (ReportGarden), Full Stack Developer:** built the charting library, form engine and data tables the product still runs on; cut production outages by about **50%**. Recruited back in 2024 to lead the frontend.

---

## Stack

- **Frontend:** Vue.js, React, Next.js, TypeScript, JavaScript (ES6+), AngularJS, SSR, D3.js, design systems
- **AI:** Claude / Anthropic API, MCP, agentic coding workflows (Claude Code, Cursor), multi-agent review pipelines
- **Backend and tools:** Node.js, Python, PHP, REST APIs, MongoDB, Jest, Cypress, Docker, CI/CD, Semgrep

## Next

Building in public over the coming months: Python and FastAPI services, MCP servers and LLM evaluation harnesses, one repository at a time.

---

[LinkedIn](https://linkedin.com/in/hiteshbhayani) · [Email](mailto:hiteshbhayani28@gmail.com)

*Open to Lead and Staff roles across frontend and full-stack, where architecture, migration risk and mentorship meet.*
