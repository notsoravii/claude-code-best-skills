# Claude Code Best Skills

195 skills for [Claude Code](https://code.claude.com/docs/en/skills), from 109 authors. Every entry links to the original `SKILL.md` and credits the person or team who made it.

**Stars** are for the whole repository, because GitHub doesn't count stars per skill. Stars and licences were read from GitHub on 26 December 2026. "Not stated" means GitHub shows no licence for the whole repository; the skill's own folder may have one.

The skills were chosen with Claude from their own descriptions. They have not all been installed or tested.

## Install a skill

With the open source [`skills`](https://github.com/vercel-labs/skills) tool:

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

Or copy the skill's whole folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

> A skill can tell Claude to run commands on your computer. Read its `SKILL.md` and scripts before you install it. Being on this list is not a security review.

## Contents

- [Planning & Workflow](#planning--workflow) (12)
- [Code Quality & Review](#code-quality--review) (10)
- [Testing & Debugging](#testing--debugging) (10)
- [Frontend & Mobile](#frontend--mobile) (9)
- [Backend & Databases](#backend--databases) (10)
- [DevOps & Cloud](#devops--cloud) (7)
- [Security](#security) (12)
- [AI, Data & Research Engineering](#ai-data--research-engineering) (14)
- [Context & Memory](#context--memory) (8)
- [Game & Hardware](#game--hardware) (7)
- [UI & Visual Design](#ui--visual-design) (16)
- [Diagrams & Visual Explainers](#diagrams--visual-explainers) (8)
- [Video & Motion](#video--motion) (13)
- [Documents & Slides](#documents--slides) (9)
- [Writing & Editing](#writing--editing) (7)
- [Marketing & SEO](#marketing--seo) (12)
- [Product Management](#product-management) (9)
- [Research & Science](#research--science) (10)
- [Productivity & Notes](#productivity--notes) (12)

## Planning & Workflow

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [to-tickets](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/to-tickets/SKILL.md) | Splits a plan or spec into small end-to-end tickets and records which ones block others | [@mattpocock](https://github.com/mattpocock) · [repo](https://github.com/mattpocock/skills) | 357.6k | MIT |
| [grill-me](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/grill-me/SKILL.md) | Interviews you with pointed questions until the weak spots in a plan or design are settled | [@mattpocock](https://github.com/mattpocock) · [repo](https://github.com/mattpocock/skills) | 357.6k | MIT |
| [brainstorming](https://github.com/obra/superpowers/blob/HEAD/skills/brainstorming/SKILL.md) | Talks through what you want and agrees a design before any code gets written | [@obra](https://github.com/obra) · [repo](https://github.com/obra/superpowers) | 343.8k | MIT |
| [subagent-driven-development](https://github.com/obra/superpowers/blob/HEAD/skills/subagent-driven-development/SKILL.md) | Carries out a written plan by handing its independent tasks to separate subagents | [@obra](https://github.com/obra) · [repo](https://github.com/obra/superpowers) | 343.8k | MIT |
| [writing-plans](https://github.com/obra/superpowers/blob/HEAD/skills/writing-plans/SKILL.md) | Turns agreed requirements into a step-by-step implementation plan before anyone touches the code | [@obra](https://github.com/obra) · [repo](https://github.com/obra/superpowers) | 343.8k | MIT |
| [skill-creator](https://github.com/anthropics/skills/blob/HEAD/skills/skill-creator/SKILL.md) | Walks you through writing, testing and improving your own skills | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [gstack-ship](https://github.com/garrytan/gstack/blob/HEAD/ship/SKILL.md) | Merges the base branch, runs tests, updates version and changelog, then opens a pull request | [@garrytan](https://github.com/garrytan) · [repo](https://github.com/garrytan/gstack) | 145.8k | MIT |
| [find-skills](https://github.com/vercel-labs/skills/blob/HEAD/skills/find-skills/SKILL.md) | Searches for an existing agent skill that fits your task and helps you install it | [@vercel-labs](https://github.com/vercel-labs) · [repo](https://github.com/vercel-labs/skills) | 45.1k | MIT |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files/blob/HEAD/skills/planning-with-files/SKILL.md) | Keeps the plan, findings and progress in Markdown files so long tasks survive context resets | [@OthmanAdi](https://github.com/OthmanAdi) · [repo](https://github.com/OthmanAdi/planning-with-files) | 28.8k | MIT |
| [ccpm](https://github.com/automazeio/ccpm/blob/HEAD/skill/ccpm/SKILL.md) | Takes a feature from requirements document to GitHub issues, then to agents working in parallel | [@automazeio](https://github.com/automazeio) · [repo](https://github.com/automazeio/ccpm) | 8.5k | MIT |
| [babysit-pr](https://github.com/t3dotgg/tstack/blob/HEAD/skills/babysit-pr/SKILL.md) | Watches an open pull request while reviews and CI checks are still running | [@t3dotgg](https://github.com/t3dotgg) · [repo](https://github.com/t3dotgg/tstack) | 5.5k | MIT |
| [create-hooks](https://github.com/glittercowboy/taches-cc-resources/blob/HEAD/skills/create-hooks/SKILL.md) | Helps you write Claude Code hooks that check commands or automate steps on set events | [@glittercowboy](https://github.com/glittercowboy) · [repo](https://github.com/glittercowboy/taches-cc-resources) | 2k | MIT |

## Code Quality & Review

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [code-review](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/code-review/SKILL.md) | Reviews changes since a chosen commit or branch, including against the repo's own coding standards | [@mattpocock](https://github.com/mattpocock) · [repo](https://github.com/mattpocock/skills) | 357.6k | MIT |
| [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/HEAD/skills/karpathy-guidelines/SKILL.md) | Short working rules that keep edits small, state assumptions and define how success is checked | [@multica-ai](https://github.com/multica-ai) · [repo](https://github.com/multica-ai/andrej-karpathy-skills) | 243.2k | not stated |
| [ponytail](https://github.com/DietrichGebert/ponytail/blob/HEAD/skills/ponytail/SKILL.md) | Makes Claude choose the smallest complete change and reuse existing code before adding more | [@DietrichGebert](https://github.com/DietrichGebert) · [repo](https://github.com/DietrichGebert/ponytail) | 219.8k | MIT |
| [open-code-review-delegate](https://github.com/alibaba/open-code-review/blob/HEAD/skills/open-code-review-delegate/SKILL.md) | Lets a command-line tool pick files and rules while Claude reviews the changes for defects | [@alibaba](https://github.com/alibaba) · [repo](https://github.com/alibaba/open-code-review) | 61.4k | Apache-2.0 |
| [blast-radius](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/blast-radius/SKILL.md) | Looks beyond the diff for what a change could break, then tests the key safety assumption | [@cursor](https://github.com/cursor) · [repo](https://github.com/cursor/plugins) | 27.8k | not stated |
| [rust-engineer](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/rust-engineer/SKILL.md) | Writes, reviews and debugs Rust, with attention to ownership, lifetimes and trait design | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [modern-python](https://github.com/trailofbits/skills/blob/HEAD/plugins/modern-python/skills/modern-python/SKILL.md) | Sets up Python projects with uv, ruff and ty, or migrates them from older tools | [@trailofbits](https://github.com/trailofbits) · [repo](https://github.com/trailofbits/skills) | 9.2k | CC-BY-SA-4.0 |
| [golang-concurrency](https://github.com/samber/cc-skills-golang/blob/HEAD/skills/golang-concurrency/SKILL.md) | Helps design Go concurrency with channels and locks while avoiding leaked goroutines | [@samber](https://github.com/samber) · [repo](https://github.com/samber/cc-skills-golang) | 4.2k | MIT |
| [working-effectively-with-legacy-code](https://github.com/ciembor/agent-rules-books/blob/HEAD/working-effectively-with-legacy-code/SKILL.md) | Guides safe changes to hard-to-test code using characterization tests and seams, after Michael Feathers | [@ciembor](https://github.com/ciembor) · [repo](https://github.com/ciembor/agent-rules-books) | 3.6k | MIT |
| [brooks-debt](https://github.com/hyhmrright/brooks-lint/blob/HEAD/skills/brooks-debt/SKILL.md) | Finds recurring maintenance costs in a codebase and ranks which refactoring to do first | [@hyhmrright](https://github.com/hyhmrright) · [repo](https://github.com/hyhmrright/brooks-lint) | 1.6k | MIT |

## Testing & Debugging

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [systematic-debugging](https://github.com/obra/superpowers/blob/HEAD/skills/systematic-debugging/SKILL.md) | Makes Claude find the cause of a bug or failing test before it proposes a fix | [@obra](https://github.com/obra) · [repo](https://github.com/obra/superpowers) | 343.8k | MIT |
| [test-driven-development](https://github.com/obra/superpowers/blob/HEAD/skills/test-driven-development/SKILL.md) | Has Claude write a failing test first, then the code needed to make it pass | [@obra](https://github.com/obra) · [repo](https://github.com/obra/superpowers) | 343.8k | MIT |
| [verification-before-completion](https://github.com/obra/superpowers/blob/HEAD/skills/verification-before-completion/SKILL.md) | Requires running the checks and reading their output before claiming that work is finished | [@obra](https://github.com/obra) · [repo](https://github.com/obra/superpowers) | 343.8k | MIT |
| [webapp-testing](https://github.com/anthropics/skills/blob/HEAD/skills/webapp-testing/SKILL.md) | Tests local web apps in a real browser with Playwright, screenshots and logs | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [browser-testing-with-devtools](https://github.com/addyosmani/agent-skills/blob/HEAD/skills/browser-testing-with-devtools/SKILL.md) | Uses Chrome DevTools to inspect pages, console errors and other behavior in a real browser | [@addyosmani](https://github.com/addyosmani) · [repo](https://github.com/addyosmani/agent-skills) | 126.8k | MIT |
| [gh-fix-ci](https://github.com/openai/skills/blob/HEAD/skills/.curated/gh-fix-ci/SKILL.md) | Reads failing GitHub Actions logs through the gh tool, summarizes the cause and plans a fix | [@openai](https://github.com/openai) · [repo](https://github.com/openai/skills) | 30.8k | not stated |
| [ce-dogfood](https://github.com/EveryInc/compound-engineering-plugin/blob/HEAD/skills/ce-dogfood/SKILL.md) | Clicks through the flows your branch affects in a browser and fixes small breakages with tests | [@EveryInc](https://github.com/EveryInc) · [repo](https://github.com/EveryInc/compound-engineering-plugin) | 26.6k | MIT |
| [dev-browser](https://github.com/SawyerHood/dev-browser/blob/HEAD/skills/dev-browser/SKILL.md) | Controls a browser from the command line, keeping named pages open between steps | [@SawyerHood](https://github.com/SawyerHood) · [repo](https://github.com/SawyerHood/dev-browser) | 6.8k | MIT |
| [mex-statechart](https://github.com/mex-memory/mex/blob/HEAD/skills/mex-statechart/SKILL.md) | Explains complicated behavior, bugs or recovery paths by drawing checked state diagrams | [@mex-memory](https://github.com/mex-memory) · [repo](https://github.com/mex-memory/mex) | 1.8k | MIT |
| [brooks-test](https://github.com/hyhmrright/brooks-lint/blob/HEAD/skills/brooks-test/SKILL.md) | Reviews a test suite for brittle, duplicated, over-mocked or slow tests | [@hyhmrright](https://github.com/hyhmrright) · [repo](https://github.com/hyhmrright/brooks-lint) | 1.6k | MIT |

## Frontend & Mobile

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [mobile-android-design](https://github.com/wshobson/agents/blob/HEAD/plugins/ui-design/skills/mobile-android-design/SKILL.md) | Guides native Android screens built with Jetpack Compose and Material Design 3 | [@wshobson](https://github.com/wshobson) · [repo](https://github.com/wshobson/agents) | 44.1k | MIT |
| [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-best-practices/SKILL.md) | Applies Vercel's performance rules when writing, reviewing or refactoring React and Next.js code | [@vercel-labs](https://github.com/vercel-labs) · [repo](https://github.com/vercel-labs/agent-skills) | 36.4k | not stated |
| [vercel-react-native-skills](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-native-skills/SKILL.md) | Covers React Native and Expo practices for fast lists, animations and mobile components | [@vercel-labs](https://github.com/vercel-labs) · [repo](https://github.com/vercel-labs/agent-skills) | 36.4k | not stated |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/web-design-guidelines/SKILL.md) | Checks interface code against a published set of web design, usability and accessibility guidelines | [@vercel-labs](https://github.com/vercel-labs) · [repo](https://github.com/vercel-labs/agent-skills) | 36.4k | not stated |
| [flutter-expert](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/flutter-expert/SKILL.md) | Builds Flutter apps in Dart, including widgets, state management and navigation | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [vue-expert](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/vue-expert/SKILL.md) | Builds Vue 3 apps with the Composition API, Pinia stores and server rendering | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [swiftui-pro](https://github.com/twostraws/SwiftUI-Agent-Skill/blob/HEAD/swiftui-pro/SKILL.md) | Reviews SwiftUI code for outdated APIs, hard-to-maintain structure and performance problems | [@twostraws](https://github.com/twostraws) · [repo](https://github.com/twostraws/SwiftUI-Agent-Skill) | 6.8k | MIT |
| [accessibility](https://github.com/addyosmani/web-quality-skills/blob/HEAD/skills/accessibility/SKILL.md) | Audits pages against WCAG 2.2 and fixes problems such as poor screen reader support | [@addyosmani](https://github.com/addyosmani) · [repo](https://github.com/addyosmani/web-quality-skills) | 3.4k | MIT |
| [core-web-vitals](https://github.com/addyosmani/web-quality-skills/blob/HEAD/skills/core-web-vitals/SKILL.md) | Diagnoses slow loading, laggy input and layout shift using lab and real-user measurements | [@addyosmani](https://github.com/addyosmani) · [repo](https://github.com/addyosmani/web-quality-skills) | 3.4k | MIT |

## Backend & Databases

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [mcp-builder](https://github.com/anthropics/skills/blob/HEAD/skills/mcp-builder/SKILL.md) | Guides building MCP servers that connect Claude to outside services and APIs | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [api-and-interface-design](https://github.com/addyosmani/agent-skills/blob/HEAD/skills/api-and-interface-design/SKILL.md) | Guides the design of REST, GraphQL and module interfaces that stay stable over time | [@addyosmani](https://github.com/addyosmani) · [repo](https://github.com/addyosmani/agent-skills) | 126.8k | MIT |
| [prisma-8](https://github.com/prisma/orm/blob/HEAD/skills/prisma-8/SKILL.md) | Helps Claude work correctly in projects that use Prisma 8 with Postgres, SQLite or MongoDB | [@prisma](https://github.com/prisma) · [repo](https://github.com/prisma/orm) | 47.8k | Apache-2.0 |
| [django-expert](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/django-expert/SKILL.md) | Helps build Django sites and REST APIs, from models and settings to Django REST Framework | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [fastapi-expert](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/fastapi-expert/SKILL.md) | Builds Python web APIs on FastAPI, covering data models, endpoints and login flows | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [wordpress-pro](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/wordpress-pro/SKILL.md) | Develops WordPress themes, plugins and Gutenberg blocks, and sets up WooCommerce stores | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [n8n-workflow-patterns](https://github.com/czlonkowski/n8n-skills/blob/HEAD/skills/n8n-workflow-patterns/SKILL.md) | Suggests proven structures for new n8n automations, based on real workflows | [@czlonkowski](https://github.com/czlonkowski) · [repo](https://github.com/czlonkowski/n8n-skills) | 6.8k | MIT |
| [designing-data-intensive-applications](https://github.com/ciembor/agent-rules-books/blob/HEAD/designing-data-intensive-applications/SKILL.md) | Applies Martin Kleppmann's ideas to choices about consistency, replication, transactions and streams | [@ciembor](https://github.com/ciembor) · [repo](https://github.com/ciembor/agent-rules-books) | 3.6k | MIT |
| [postgres-database-migration](https://github.com/timescale/pg-aiguide/blob/HEAD/skills/postgres-database-migration/SKILL.md) | Plans and tests PostgreSQL schema changes so they can run safely on production data | [@timescale](https://github.com/timescale) · [repo](https://github.com/timescale/pg-aiguide) | 1.9k | Apache-2.0 |
| [postgres](https://github.com/timescale/pg-aiguide/blob/HEAD/skills/postgres/SKILL.md) | Covers everyday PostgreSQL work such as table design, indexes, data types, search and extensions | [@timescale](https://github.com/timescale) · [repo](https://github.com/timescale/pg-aiguide) | 1.9k | Apache-2.0 |

## DevOps & Cloud

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [ci-audit](https://github.com/garrytan/gstack/blob/HEAD/ci-audit/SKILL.md) | Looks at GitHub Actions runs to find slow steps, poor caching and wasted runner spend | [@garrytan](https://github.com/garrytan) · [repo](https://github.com/garrytan/gstack) | 145.8k | MIT |
| [observability-and-instrumentation](https://github.com/addyosmani/agent-skills/blob/HEAD/skills/observability-and-instrumentation/SKILL.md) | Adds logs, metrics, traces and alerts so problems in production can be diagnosed | [@addyosmani](https://github.com/addyosmani) · [repo](https://github.com/addyosmani/agent-skills) | 126.8k | MIT |
| [gitlab-ci-patterns](https://github.com/wshobson/agents/blob/HEAD/plugins/cicd-automation/skills/gitlab-ci-patterns/SKILL.md) | Builds multi-stage GitLab CI/CD pipelines with caching and distributed runners | [@wshobson](https://github.com/wshobson) · [repo](https://github.com/wshobson/agents) | 44.1k | MIT |
| [deploy-to-vercel](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/deploy-to-vercel/SKILL.md) | Deploys your website or app to Vercel when you ask and returns the link | [@vercel-labs](https://github.com/vercel-labs) · [repo](https://github.com/vercel-labs/agent-skills) | 36.4k | not stated |
| [gcloud](https://github.com/google/skills/blob/HEAD/skills/cloud/gcloud/SKILL.md) | Adds safety checks and trims output when Claude runs Google Cloud commands with gcloud | [@google](https://github.com/google) · [repo](https://github.com/google/skills) | 27.7k | Apache-2.0 |
| [sre-engineer](https://github.com/Jeffallan/claude-skills/blob/HEAD/plugin/skills/sre-engineer/SKILL.md) | Defines service level targets, error budgets, monitoring and incident procedures for running services | [@Jeffallan](https://github.com/Jeffallan) · [repo](https://github.com/Jeffallan/claude-skills) | 12.8k | MIT |
| [aws-advisor](https://github.com/tech-leads-club/agent-skills/blob/HEAD/packages/skills-catalog/skills/%28cloud%29/aws-advisor/SKILL.md) | Answers AWS architecture and security questions using AWS documentation tools instead of memory | [@tech-leads-club](https://github.com/tech-leads-club) · [repo](https://github.com/tech-leads-club/agent-skills) | 7.3k | custom |

## Security

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [reverse-engineer-anything](https://github.com/morluto/rea/blob/HEAD/.agents/skills/reverse-engineer-anything/SKILL.md) | Uses the REA tools to study how compiled apps, firmware and web bundles work | [@morluto](https://github.com/morluto) · [repo](https://github.com/morluto/rea) | 511k | MIT |
| [security-audit](https://github.com/cloudflare/security-audit-skill/blob/HEAD/skills/security-audit/SKILL.md) | Reviews codebases, APIs and services for vulnerabilities, from quick questions to focused audits | [@cloudflare](https://github.com/cloudflare) · [repo](https://github.com/cloudflare/security-audit-skill) | 90.3k | MIT |
| [solidity-security](https://github.com/wshobson/agents/blob/HEAD/plugins/blockchain-web3/skills/solidity-security/SKILL.md) | Helps write and audit Solidity smart contracts while avoiding common vulnerabilities | [@wshobson](https://github.com/wshobson) · [repo](https://github.com/wshobson/agents) | 44.1k | MIT |
| [secrets-management](https://github.com/wshobson/agents/blob/HEAD/plugins/cicd-automation/skills/secrets-management/SKILL.md) | Keeps passwords and keys out of CI/CD pipelines by storing and rotating them in a vault | [@wshobson](https://github.com/wshobson) · [repo](https://github.com/wshobson/agents) | 44.1k | MIT |
| [securing-aws-iam-permissions](https://github.com/mukul975/Anthropic-Cybersecurity-Skills/blob/HEAD/skills/securing-aws-iam-permissions/SKILL.md) | Tightens AWS IAM to least privilege with scoped policies, permission boundaries and credential rotation | [@mukul975](https://github.com/mukul975) · [repo](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38.2k | Apache-2.0 |
| [securing-kubernetes-on-cloud](https://github.com/mukul975/Anthropic-Cybersecurity-Skills/blob/HEAD/skills/securing-kubernetes-on-cloud/SKILL.md) | Hardens EKS, AKS and GKE clusters with pod security standards, network policies and workload identity | [@mukul975](https://github.com/mukul975) · [repo](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38.2k | Apache-2.0 |
| [triaging-security-incident](https://github.com/mukul975/Anthropic-Cybersecurity-Skills/blob/HEAD/skills/triaging-security-incident/SKILL.md) | Classifies a security incident and sets its priority using NIST and SANS response frameworks | [@mukul975](https://github.com/mukul975) · [repo](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38.2k | Apache-2.0 |
| [fp-check](https://github.com/trailofbits/skills/blob/HEAD/plugins/fp-check/skills/fp-check/SKILL.md) | Checks suspected security bugs one by one and records evidence for whether each is real | [@trailofbits](https://github.com/trailofbits) · [repo](https://github.com/trailofbits/skills) | 9.2k | CC-BY-SA-4.0 |
| [codeql](https://github.com/trailofbits/skills/blob/HEAD/plugins/static-analysis/skills/codeql/SKILL.md) | Scans your code with CodeQL, tracing how untrusted data flows between functions | [@trailofbits](https://github.com/trailofbits) · [repo](https://github.com/trailofbits/skills) | 9.2k | CC-BY-SA-4.0 |
| [semgrep](https://github.com/trailofbits/skills/blob/HEAD/plugins/static-analysis/skills/semgrep/SKILL.md) | Picks Semgrep rulesets for your languages, asks for approval, then scans the code | [@trailofbits](https://github.com/trailofbits) · [repo](https://github.com/trailofbits/skills) | 9.2k | CC-BY-SA-4.0 |
| [solve-challenge](https://github.com/ljagiello/ctf-skills/blob/HEAD/solve-challenge/SKILL.md) | Works out what kind of capture-the-flag challenge you have and routes it to a matching skill | [@ljagiello](https://github.com/ljagiello) · [repo](https://github.com/ljagiello/ctf-skills) | 3.9k | MIT |
| [cc-safety-net](https://github.com/kenryu42/cc-safety-net/blob/HEAD/skills/cc-safety-net/SKILL.md) | Explains why the CC Safety Net tool blocked a command and helps set custom rules | [@kenryu42](https://github.com/kenryu42) · [repo](https://github.com/kenryu42/cc-safety-net) | 2.3k | MIT |

## AI, Data & Research Engineering

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [firecrawl-build](https://github.com/firecrawl/firecrawl/blob/HEAD/skills/firecrawl-build/SKILL.md) | Adds Firecrawl to your app so it can search the web and scrape pages | [@firecrawl](https://github.com/firecrawl) · [repo](https://github.com/firecrawl/firecrawl) | 224.1k | AGPL-3.0 |
| [claude-api](https://github.com/anthropics/skills/blob/HEAD/skills/claude-api/SKILL.md) | Reference for building apps on the Claude API and Anthropic SDKs | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [bigquery-basics](https://github.com/google/skills/blob/HEAD/skills/cloud/bigquery-basics/SKILL.md) | Runs BigQuery SQL and manages datasets, tables, views and jobs | [@google](https://github.com/google) · [repo](https://github.com/google/skills) | 27.7k | Apache-2.0 |
| [advanced-evaluation](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/HEAD/skills/advanced-evaluation/SKILL.md) | Sets up an AI judge for subjective quality and tests it for position bias | [@muratcankoylan](https://github.com/muratcankoylan) · [repo](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18.6k | MIT |
| [retrieval-diagnostics](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/HEAD/skills/retrieval-diagnostics/SKILL.md) | Traces where a RAG pipeline loses evidence, from access checks and indexing to model input | [@muratcankoylan](https://github.com/muratcankoylan) · [repo](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18.6k | MIT |
| [tool-design](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/HEAD/skills/tool-design/SKILL.md) | Designs clear agent tool schemas and error messages, and diagnoses why tools get called wrongly | [@muratcankoylan](https://github.com/muratcankoylan) · [repo](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18.6k | MIT |
| [autoresearch](https://github.com/Orchestra-Research/AI-Research-SKILLs/blob/HEAD/0-autoresearch-skill/SKILL.md) | Runs an AI research project end to end, looping through experiments and adjusting direction | [@Orchestra-Research](https://github.com/Orchestra-Research) · [repo](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 15.5k | MIT |
| [gguf-quantization](https://github.com/Orchestra-Research/AI-Research-SKILLs/blob/HEAD/10-optimization/gguf/SKILL.md) | Converts models to compressed GGUF files so they run on ordinary computers with llama.cpp | [@Orchestra-Research](https://github.com/Orchestra-Research) · [repo](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 15.5k | MIT |
| [huggingface-gradio](https://github.com/huggingface/skills/blob/HEAD/skills/huggingface-gradio/SKILL.md) | Builds and debugs Gradio web interfaces for Python models, tools and demos | [@huggingface](https://github.com/huggingface) · [repo](https://github.com/huggingface/skills) | 11.6k | Apache-2.0 |
| [transformers-js](https://github.com/huggingface/skills/blob/HEAD/skills/transformers-js/SKILL.md) | Runs machine learning models directly in JavaScript or TypeScript using Transformers.js | [@huggingface](https://github.com/huggingface) · [repo](https://github.com/huggingface/skills) | 11.6k | Apache-2.0 |
| [trl-training](https://github.com/huggingface/skills/blob/HEAD/skills/trl-training/SKILL.md) | Helps fine-tune language models with the TRL library, covering SFT, DPO, GRPO and reward models | [@huggingface](https://github.com/huggingface) · [repo](https://github.com/huggingface/skills) | 11.6k | Apache-2.0 |
| [gemini-api-dev](https://github.com/google-gemini/gemini-skills/blob/HEAD/skills/gemini-api-dev/SKILL.md) | Helps connect your app to Google's Gemini models for text, images, video and music | [@google-gemini](https://github.com/google-gemini) · [repo](https://github.com/google-gemini/gemini-skills) | 8.2k | Apache-2.0 |
| [cuml](https://github.com/NVIDIA/skills/blob/HEAD/skills/cuml/SKILL.md) | Speeds up scikit-learn style machine learning on NVIDIA GPUs using cuML | [@NVIDIA](https://github.com/NVIDIA) · [repo](https://github.com/NVIDIA/skills) | 4.6k | Apache-2.0 |
| [create-mcp-servers](https://github.com/glittercowboy/taches-cc-resources/blob/HEAD/skills/create-mcp-servers/SKILL.md) | Guides you through building an MCP server that gives Claude new tools and data | [@glittercowboy](https://github.com/glittercowboy) · [repo](https://github.com/glittercowboy/taches-cc-resources) | 2k | MIT |

## Context & Memory

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [handoff](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/handoff/SKILL.md) | Condenses the current conversation into a document that another agent can continue from | [@mattpocock](https://github.com/mattpocock) · [repo](https://github.com/mattpocock/skills) | 357.6k | MIT |
| [graphify](https://github.com/Graphify-Labs/graphify/blob/HEAD/graphify/skill.md) | Builds a graph of a project and uses it to answer questions about architecture and files | [@Graphify-Labs](https://github.com/Graphify-Labs) · [repo](https://github.com/Graphify-Labs/graphify) | 165k | Apache-2.0 |
| [caveman](https://github.com/JuliusBrussee/caveman/blob/HEAD/skills/caveman/SKILL.md) | Makes replies very short to save tokens while keeping the technical facts | [@JuliusBrussee](https://github.com/JuliusBrussee) · [repo](https://github.com/JuliusBrussee/caveman) | 128.8k | Apache-2.0 |
| [smart-explore](https://github.com/thedotmack/claude-mem/blob/HEAD/plugin/skills/smart-explore/SKILL.md) | Reads code structure through syntax trees, so Claude finds functions without loading whole files | [@thedotmack](https://github.com/thedotmack) · [repo](https://github.com/thedotmack/claude-mem) | 124.2k | Apache-2.0 |
| [understand](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand/SKILL.md) | Turns a codebase into an interactive map of its components and how they connect | [@KnowifyLab](https://github.com/KnowifyLab) · [repo](https://github.com/KnowifyLab/Understand-Anything) | 97.7k | MIT |
| [repomix-explorer](https://github.com/yamadashy/repomix/blob/HEAD/skills/repomix-explorer/SKILL.md) | Packs a local or remote repository into one file, then searches it to answer questions | [@yamadashy](https://github.com/yamadashy) · [repo](https://github.com/yamadashy/repomix) | 30.1k | MIT |
| [ce-compound](https://github.com/EveryInc/compound-engineering-plugin/blob/HEAD/skills/ce-compound/SKILL.md) | Saves the lesson from a solved problem as a test, coding rule or repo note | [@EveryInc](https://github.com/EveryInc) · [repo](https://github.com/EveryInc/compound-engineering-plugin) | 26.6k | MIT |
| [skill-seekers](https://github.com/yusufkaraaslan/Skill_Seekers/blob/HEAD/skills/skill-seekers/SKILL.md) | Turns documentation sites, repositories or files into a reusable skill for your agent | [@yusufkaraaslan](https://github.com/yusufkaraaslan) · [repo](https://github.com/yusufkaraaslan/Skill_Seekers) | 15.6k | MIT |

## Game & Hardware

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [game-feel](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/HEAD/skills/disciplines/game-feel/SKILL.md) | Adds screen shake, hit pauses, tweens and knockback to mechanics that feel flat | [@gamedev-skills](https://github.com/gamedev-skills) · [repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 18.2k | Apache-2.0 |
| [godot-gdscript](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/HEAD/skills/godot/godot-gdscript/SKILL.md) | Helps write GDScript for Godot 4, fix parse errors and port version 3 code | [@gamedev-skills](https://github.com/gamedev-skills) · [repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 18.2k | Apache-2.0 |
| [unity-physics](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/HEAD/skills/unity/unity-physics/SKILL.md) | Fixes Unity physics problems such as objects falling through floors or triggers that never fire | [@gamedev-skills](https://github.com/gamedev-skills) · [repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 18.2k | Apache-2.0 |
| [game-loop](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/HEAD/skills/workflows/game-loop/SKILL.md) | Makes a complete game from a brief description, or keeps playtesting and improving yours | [@gamedev-skills](https://github.com/gamedev-skills) · [repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 18.2k | Apache-2.0 |
| [asset-gen](https://github.com/htdt/godogen/blob/HEAD/skills/asset-gen/SKILL.md) | Generates game images, transparent sprites, animated sprites and textured 3D models | [@htdt](https://github.com/htdt) · [repo](https://github.com/htdt/godogen) | 7.9k | MIT |
| [kicad](https://github.com/aklofas/kicad-happy/blob/HEAD/skills/kicad/SKILL.md) | Reviews KiCad schematics and circuit board layouts for design mistakes and traces connections | [@aklofas](https://github.com/aklofas) · [repo](https://github.com/aklofas/kicad-happy) | 2.2k | MIT |
| [spice](https://github.com/aklofas/kicad-happy/blob/HEAD/skills/spice/SKILL.md) | Simulates parts of a KiCad schematic to confirm filter, divider and amplifier values | [@aklofas](https://github.com/aklofas) · [repo](https://github.com/aklofas/kicad-happy) | 2.2k | MIT |

## UI & Visual Design

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [canvas-design](https://github.com/anthropics/skills/blob/HEAD/skills/canvas-design/SKILL.md) | Makes posters and other static artwork as PNG or PDF files from a written design idea | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [frontend-design](https://github.com/anthropics/skills/blob/HEAD/skills/frontend-design/SKILL.md) | Guides Claude to choose a clear visual direction, type and layout when building web interfaces | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/HEAD/.claude/skills/ui-ux-pro-max/SKILL.md) | Guides the design, build, review and repair of interfaces for web, mobile and desktop apps | [@nextlevelbuilder](https://github.com/nextlevelbuilder) · [repo](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 172k | MIT |
| [design-taste-frontend](https://github.com/Leonxlnx/taste-skill/blob/HEAD/skills/taste-skill/SKILL.md) | Builds or critiques landing pages, portfolios and dashboards so they avoid the generic AI look | [@Leonxlnx](https://github.com/Leonxlnx) · [repo](https://github.com/Leonxlnx/taste-skill) | 133.7k | MIT |
| [impeccable](https://github.com/pbakaus/impeccable/blob/HEAD/plugin/skills/impeccable/SKILL.md) | Critiques, audits, redesigns and polishes websites, dashboards, app screens and native mobile interfaces | [@pbakaus](https://github.com/pbakaus) · [repo](https://github.com/pbakaus/impeccable) | 131k | Apache-2.0 |
| [hallmark](https://github.com/Nutlope/hallmark/blob/HEAD/skills/hallmark/SKILL.md) | Steers generated interfaces away from the generic look common in AI-made designs | [@Nutlope](https://github.com/Nutlope) · [repo](https://github.com/Nutlope/hallmark) | 72.8k | MIT |
| [prototype](https://github.com/emilkowalski/skills/blob/HEAD/skills/prototype/SKILL.md) | Builds several different versions of one interface piece with a live picker to compare them | [@emilkowalski](https://github.com/emilkowalski) · [repo](https://github.com/emilkowalski/skills) | 68.2k | MIT |
| [img2threejs](https://github.com/img2threejs/img2threejs/blob/HEAD/SKILL.md) | Rebuilds the subject of a single picture as an editable Three.js model made from code | [@img2threejs](https://github.com/img2threejs) · [repo](https://github.com/img2threejs/img2threejs) | 23.8k | Apache-2.0 |
| [stitch::generate-design](https://github.com/google-labs-code/stitch-skills/blob/HEAD/plugins/stitch-design/skills/generate-design/SKILL.md) | Creates and edits app screens in Google Stitch from text prompts or images, with design variants | [@google-labs-code](https://github.com/google-labs-code) · [repo](https://github.com/google-labs-code/stitch-skills) | 19k | Apache-2.0 |
| [better-accessibility](https://github.com/jakubkrehel/skills/blob/HEAD/skills/better-accessibility/SKILL.md) | Checks and fixes keyboard use, focus, labels, forms and screen reader support against WCAG 2.2 | [@jakubkrehel](https://github.com/jakubkrehel) · [repo](https://github.com/jakubkrehel/skills) | 14.6k | MIT |
| [viewport-audit](https://github.com/jakubkrehel/skills/blob/HEAD/skills/viewport-audit/SKILL.md) | Tests an app at every width from phone to desktop, fixes breakage and saves before-and-after screenshots | [@jakubkrehel](https://github.com/jakubkrehel) · [repo](https://github.com/jakubkrehel/skills) | 14.6k | MIT |
| [threejs](https://github.com/MengTo/Skills/blob/HEAD/agent-skills/web-design/threejs/SKILL.md) | Helps build and debug interactive 3D web scenes: cameras, lights, materials, model loading and performance | [@MengTo](https://github.com/MengTo) · [repo](https://github.com/MengTo/Skills) | 14.1k | MIT |
| [logo-design](https://github.com/kaankiziltug/logo-design-skill/blob/HEAD/skills/logo-design/SKILL.md) | Takes a logo from design brief through concepts and mark type to final production files | [@kaankiziltug](https://github.com/kaankiziltug) · [repo](https://github.com/kaankiziltug/logo-design-skill) | 10k | MIT |
| [lookdev](https://github.com/arjun988/blender-skills/blob/HEAD/.claude/skills/lookdev/SKILL.md) | Tunes materials, lighting and camera in Blender over MCP, comparing screenshots until the asset looks right | [@arjun988](https://github.com/arjun988) · [repo](https://github.com/arjun988/blender-skills) | 9.6k | MIT |
| [extract-design](https://github.com/Manavarya09/design-extract/blob/HEAD/skills/extract-design/SKILL.md) | Pulls the design language from any website into Markdown, a Tailwind config and theme files | [@Manavarya09](https://github.com/Manavarya09) · [repo](https://github.com/Manavarya09/design-extract) | 5.4k | MIT |
| [beautify-github-readme](https://github.com/oil-oil/beautify-github-readme/blob/HEAD/skills/beautify-github-readme/SKILL.md) | Redesigns a GitHub README front page and draws matching SVG, PNG or animated GIF graphics | [@oil-oil](https://github.com/oil-oil) · [repo](https://github.com/oil-oil/beautify-github-readme) | 2.1k | MIT |

## Diagrams & Visual Explainers

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [archify](https://github.com/tt-a1i/archify/blob/HEAD/archify/SKILL.md) | Turns requirements, Mermaid or code into architecture, workflow, sequence, data-flow, ERD and timeline diagrams | [@tt-a1i](https://github.com/tt-a1i) · [repo](https://github.com/tt-a1i/archify) | 114.2k | Apache-2.0 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/blob/HEAD/skills/diagram-design/SKILL.md) | Draws branded flowcharts, sequence, ER, swimlane, timeline and quadrant diagrams in one consistent style | [@cathrynlavery](https://github.com/cathrynlavery) · [repo](https://github.com/cathrynlavery/diagram-design) | 84.1k | MIT |
| [anatomy](https://github.com/wheresryan22/anatomy/blob/HEAD/SKILL.md) | Makes interactive isometric SVG figures that explain a technical idea as a detailed physical object | [@wheresryan22](https://github.com/wheresryan22) · [repo](https://github.com/wheresryan22/anatomy) | 33.1k | MIT |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/blob/HEAD/skills/baoyu-infographic/SKILL.md) | Matches your content to a layout and visual style, then generates a finished infographic image | [@JimLiu](https://github.com/JimLiu) · [repo](https://github.com/JimLiu/baoyu-skills) | 28.7k | MIT |
| [visual-explainer](https://github.com/nicobailon/visual-explainer/blob/HEAD/plugins/visual-explainer/SKILL.md) | Produces self-contained HTML pages that explain systems, code changes, plans or data visually | [@nicobailon](https://github.com/nicobailon) · [repo](https://github.com/nicobailon/visual-explainer) | 11.9k | MIT |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/blob/HEAD/skills/drawio-skill/SKILL.md) | Writes and edits draw.io files for UML, BPMN, network and swimlane diagrams you can keep changing | [@Agents365-ai](https://github.com/Agents365-ai) · [repo](https://github.com/Agents365-ai/drawio-skill) | 11.5k | custom |
| [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course/blob/HEAD/SKILL.md) | Converts a codebase into an interactive one-page HTML course for people who do not code | [@zarazhangrui](https://github.com/zarazhangrui) · [repo](https://github.com/zarazhangrui/codebase-to-course) | 5.9k | not stated |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill/blob/HEAD/SKILL.md) | Generates Excalidraw files that show a workflow, architecture or concept as an editable diagram | [@coleam00](https://github.com/coleam00) · [repo](https://github.com/coleam00/excalidraw-diagram-skill) | 5.5k | not stated |

## Video & Motion

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [hyperframes](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/hyperframes/SKILL.md) | Creates, edits and renders videos written in HTML, including launch films, explainers, charts and captions | [@heygen-com](https://github.com/heygen-com) · [repo](https://github.com/heygen-com/hyperframes) | 114k | Apache-2.0 |
| [animate](https://github.com/emilkowalski/skills/blob/HEAD/skills/animate/SKILL.md) | Builds an interface animation step by step, first deciding whether it should move at all | [@emilkowalski](https://github.com/emilkowalski) · [repo](https://github.com/emilkowalski/skills) | 68.2k | MIT |
| [video-use](https://github.com/browser-use/video-use/blob/HEAD/SKILL.md) | Edits footage by conversation: transcribes, cuts, colour grades, adds overlays and burns in subtitles | [@browser-use](https://github.com/browser-use) · [repo](https://github.com/browser-use/video-use) | 32.8k | MIT |
| [manim-video](https://github.com/browser-use/video-use/blob/HEAD/skills/manim-video/SKILL.md) | Plans and renders maths, algorithm and technical explainer animations with Manim Community Edition | [@browser-use](https://github.com/browser-use) · [repo](https://github.com/browser-use/video-use) | 32.8k | MIT |
| [brag](https://github.com/latent-spaces/brag/blob/HEAD/skills/brag/SKILL.md) | Makes a short launch video from the website of the project you are working on | [@latent-spaces](https://github.com/latent-spaces) · [repo](https://github.com/latent-spaces/brag) | 24.9k | MIT |
| [watch](https://github.com/bradautomates/claude-video/blob/HEAD/skills/watch/SKILL.md) | Lets Claude watch a video link or local file by pulling its frames and transcript | [@bradautomates](https://github.com/bradautomates) · [repo](https://github.com/bradautomates/claude-video) | 24.4k | MIT |
| [gsap-core](https://github.com/greensock/gsap-skills/blob/HEAD/skills/gsap-core/SKILL.md) | Official GSAP guidance on tweens, easing, stagger and reduced-motion support for web animations | [@greensock](https://github.com/greensock) · [repo](https://github.com/greensock/gsap-skills) | 20.5k | MIT |
| [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill/blob/HEAD/skills/ffmpeg-skill/SKILL.md) | Cuts, joins, resizes and captions video and sound from one command, then checks its own output | [@kajisho5](https://github.com/kajisho5) · [repo](https://github.com/kajisho5/ffmpeg-skill) | 18.7k | MIT |
| [sound-studio](https://github.com/ConardLi/garden-skills/blob/HEAD/skills/sound-studio/SKILL.md) | Synthesises sound effects, finds free audio with licence records and mixes voice with music | [@ConardLi](https://github.com/ConardLi) · [repo](https://github.com/ConardLi/garden-skills) | 17.2k | MIT |
| [directing-stickman-videos](https://github.com/doorlessai/stickman-video-director/blob/HEAD/skills/directing-stickman-videos/SKILL.md) | Turns a topic, article or script into a finished stick-figure or whiteboard animation in MP4 | [@doorlessai](https://github.com/doorlessai) · [repo](https://github.com/doorlessai/stickman-video-director) | 14.1k | MIT |
| [remotion-best-practices](https://github.com/remotion-dev/skills/blob/HEAD/skills/remotion-best-practices/SKILL.md) | Points Claude to the right official Remotion skill for creating, captioning or rendering code-based videos | [@remotion-dev](https://github.com/remotion-dev) · [repo](https://github.com/remotion-dev/skills) | 10.3k | not stated |
| [transitions-dev](https://github.com/Jakubantalik/transitions.dev/blob/HEAD/skills/transitions-dev/SKILL.md) | Supplies CSS transitions for dropdowns, modals, badges, page changes and other common web app elements | [@Jakubantalik](https://github.com/Jakubantalik) · [repo](https://github.com/Jakubantalik/transitions.dev) | 8.1k | custom |
| [chart-animation](https://github.com/iart-ai/motion-skills/blob/HEAD/skills/chart-animation/SKILL.md) | Turns a CSV or set of numbers into an animated chart video, such as a bar race | [@iart-ai](https://github.com/iart-ai) · [repo](https://github.com/iart-ai/motion-skills) | 3.7k | MIT |

## Documents & Slides

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [docx](https://github.com/anthropics/skills/blob/HEAD/skills/docx/SKILL.md) | Creates, reads and edits Word documents and Word templates in their native file format | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [pdf](https://github.com/anthropics/skills/blob/HEAD/skills/pdf/SKILL.md) | Handles PDF files: pulls out text and tables, merges several into one and splits them apart | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [pptx](https://github.com/anthropics/skills/blob/HEAD/skills/pptx/SKILL.md) | Creates, reads and edits PowerPoint files, including pitch decks, templates and existing presentations | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [xlsx](https://github.com/anthropics/skills/blob/HEAD/skills/xlsx/SKILL.md) | Opens, edits, repairs and builds spreadsheets when the workbook itself is the main input or output | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [ppt-master](https://github.com/hugohe3/ppt-master/blob/HEAD/skills/ppt-master/SKILL.md) | Generates editable PowerPoint decks and saves reusable brand, style and layout settings | [@hugohe3](https://github.com/hugohe3) · [repo](https://github.com/hugohe3/ppt-master) | 86.9k | MIT |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides/blob/HEAD/SKILL.md) | Builds animated HTML presentations from scratch or converts existing PowerPoint files into web slides | [@zarazhangrui](https://github.com/zarazhangrui) · [repo](https://github.com/zarazhangrui/frontend-slides) | 35.1k | MIT |
| [officecli-financial-model](https://github.com/iOfficeAI/OfficeCLI/blob/HEAD/skills/officecli-financial-model/SKILL.md) | Builds Excel financial models with OfficeCLI, such as three-statement, DCF, LBO and SaaS unit economics | [@iOfficeAI](https://github.com/iOfficeAI) · [repo](https://github.com/iOfficeAI/OfficeCLI) | 34.3k | Apache-2.0 |
| [kami](https://github.com/tw93/Kami/blob/HEAD/skills/kami/SKILL.md) | Typesets resumes, one-pagers, white papers, letters and portfolios from a set of document templates | [@tw93](https://github.com/tw93) · [repo](https://github.com/tw93/Kami) | 12.9k | MIT |
| [markitdown](https://github.com/K-Dense-AI/claude-scientific-writer/blob/HEAD/skills/markitdown/SKILL.md) | Converts mixed document types to Markdown with Microsoft MarkItDown for reading, search or analysis | [@K-Dense-AI](https://github.com/K-Dense-AI) · [repo](https://github.com/K-Dense-AI/claude-scientific-writer) | 2.7k | MIT |

## Writing & Editing

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [doc-coauthoring](https://github.com/anthropics/skills/blob/HEAD/skills/doc-coauthoring/SKILL.md) | Walks you through writing a proposal, technical spec or decision document together in stages | [@anthropics](https://github.com/anthropics) · [repo](https://github.com/anthropics/skills) | 212.3k | not stated |
| [humanizer](https://github.com/blader/humanizer/blob/HEAD/SKILL.md) | Rewrites AI-sounding text so it reads like its author while keeping the meaning unchanged | [@blader](https://github.com/blader) · [repo](https://github.com/blader/humanizer) | 84.5k | MIT |
| [grammar-check](https://github.com/phuryn/pm-skills/blob/HEAD/pm-toolkit/skills/grammar-check/SKILL.md) | Finds grammar, logic and flow problems in a text and suggests small fixes without rewriting it | [@phuryn](https://github.com/phuryn) · [repo](https://github.com/phuryn/pm-skills) | 29k | MIT |
| [baoyu-translate](https://github.com/JimLiu/baoyu-skills/blob/HEAD/skills/baoyu-translate/SKILL.md) | Translates articles and other text between languages, including Chinese and English, with a refined option | [@JimLiu](https://github.com/JimLiu) · [repo](https://github.com/JimLiu/baoyu-skills) | 28.7k | MIT |
| [better-writing](https://github.com/jakubkrehel/skills/blob/HEAD/skills/better-writing/SKILL.md) | Writes and reviews interface text: labels, errors, empty states and confirmations in the product's voice | [@jakubkrehel](https://github.com/jakubkrehel) · [repo](https://github.com/jakubkrehel/skills) | 14.6k | MIT |
| [write](https://github.com/tw93/Waza/blob/HEAD/skills/write/SKILL.md) | Drafts, edits and localises Chinese or English prose, technical instructions and product copy | [@tw93](https://github.com/tw93) · [repo](https://github.com/tw93/Waza) | 7.8k | MIT |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing/blob/HEAD/SKILL.md) | Audits a draft for common AI writing patterns, then rewrites the passages that show them | [@conorbronsdon](https://github.com/conorbronsdon) · [repo](https://github.com/conorbronsdon/avoid-ai-writing) | 7.1k | MIT |

## Marketing & SEO

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [ai-seo](https://github.com/coreyhaines31/marketingskills/blob/HEAD/skills/ai-seo/SKILL.md) | Helps your content get cited in answers from ChatGPT, Perplexity and Google AI Overviews | [@coreyhaines31](https://github.com/coreyhaines31) · [repo](https://github.com/coreyhaines31/marketingskills) | 68.5k | MIT |
| [analytics](https://github.com/coreyhaines31/marketingskills/blob/HEAD/skills/analytics/SKILL.md) | Sets up or audits tracking plans, event names, GA4 and Google Tag Manager | [@coreyhaines31](https://github.com/coreyhaines31) · [repo](https://github.com/coreyhaines31/marketingskills) | 68.5k | MIT |
| [copywriting](https://github.com/coreyhaines31/marketingskills/blob/HEAD/skills/copywriting/SKILL.md) | Writes or rewrites homepage, landing, pricing and feature page copy, including which message leads | [@coreyhaines31](https://github.com/coreyhaines31) · [repo](https://github.com/coreyhaines31/marketingskills) | 68.5k | MIT |
| [cro](https://github.com/coreyhaines31/marketingskills/blob/HEAD/skills/cro/SKILL.md) | Finds why a page or form fails to convert visitors and suggests what to change first | [@coreyhaines31](https://github.com/coreyhaines31) · [repo](https://github.com/coreyhaines31/marketingskills) | 68.5k | MIT |
| [emails](https://github.com/coreyhaines31/marketingskills/blob/HEAD/skills/emails/SKILL.md) | Plans and improves automated email sequences for welcome, onboarding and lead nurturing | [@coreyhaines31](https://github.com/coreyhaines31) · [repo](https://github.com/coreyhaines31/marketingskills) | 68.5k | MIT |
| [launch](https://github.com/coreyhaines31/marketingskills/blob/HEAD/skills/launch/SKILL.md) | Plans a product or feature launch, covering early access, waitlists, timing and Product Hunt | [@coreyhaines31](https://github.com/coreyhaines31) · [repo](https://github.com/coreyhaines31/marketingskills) | 68.5k | MIT |
| [seo-audit](https://github.com/AgriciDaniel/claude-seo/blob/HEAD/skills/seo-audit/SKILL.md) | Checks a whole website for SEO problems and returns a scored, prioritised report | [@AgriciDaniel](https://github.com/AgriciDaniel) · [repo](https://github.com/AgriciDaniel/claude-seo) | 36.9k | MIT |
| [seo-content-brief](https://github.com/AgriciDaniel/claude-seo/blob/HEAD/skills/seo-content-brief/SKILL.md) | Prepares article briefs with competitor scores, keyword placement and word counts for each section, written by puneetindersingh | [@AgriciDaniel](https://github.com/AgriciDaniel) · [repo](https://github.com/AgriciDaniel/claude-seo) | 36.9k | MIT |
| [seo-schema](https://github.com/AgriciDaniel/claude-seo/blob/HEAD/skills/seo-schema/SKILL.md) | Detects, validates or generates Schema.org JSON-LD structured data for a given page | [@AgriciDaniel](https://github.com/AgriciDaniel) · [repo](https://github.com/AgriciDaniel/claude-seo) | 36.9k | MIT |
| [ads-audit](https://github.com/AgriciDaniel/claude-ads/blob/HEAD/plugins/paid-ads/skills/ads-audit/SKILL.md) | Reviews ad accounts across several platforms and reports problems without changing any campaigns | [@AgriciDaniel](https://github.com/AgriciDaniel) · [repo](https://github.com/AgriciDaniel/claude-ads) | 12.1k | MIT |
| [app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots/blob/HEAD/skills/app-store-screenshots/SKILL.md) | Builds pages that export marketing screenshots for App Store and Google Play listings | [@ParthJadhav](https://github.com/ParthJadhav) · [repo](https://github.com/ParthJadhav/app-store-screenshots) | 8.4k | MIT |
| [aso-audit](https://github.com/appeeky/aso-skills/blob/HEAD/plugin/skills/aso-audit/SKILL.md) | Reviews an App Store listing and explains why the app may not be ranking | [@appeeky](https://github.com/appeeky) · [repo](https://github.com/appeeky/aso-skills) | 2.5k | MIT |

## Product Management

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [create-prd](https://github.com/phuryn/pm-skills/blob/HEAD/pm-execution/skills/create-prd/SKILL.md) | Writes a short product requirements document covering background, objective, market segments and value propositions | [@phuryn](https://github.com/phuryn) · [repo](https://github.com/phuryn/pm-skills) | 29k | MIT |
| [pre-mortem](https://github.com/phuryn/pm-skills/blob/HEAD/pm-execution/skills/pre-mortem/SKILL.md) | Looks for ways a plan could fail and sorts risks into real, overblown and unspoken | [@phuryn](https://github.com/phuryn) · [repo](https://github.com/phuryn/pm-skills) | 29k | MIT |
| [app-store-compliance](https://github.com/mjmirza/app-store-compliance/blob/HEAD/skills/app-store-compliance/SKILL.md) | Checks a mobile app project for Apple and Google store compliance before you submit it | [@mjmirza](https://github.com/mjmirza) · [repo](https://github.com/mjmirza/app-store-compliance) | 12.3k | custom |
| [discovery-process](https://github.com/deanpeters/Product-Manager-Skills/blob/HEAD/skills/discovery-process/SKILL.md) | Takes a team from problem hypothesis through interviews, synthesis and experiments to a validated solution | [@deanpeters](https://github.com/deanpeters) · [repo](https://github.com/deanpeters/Product-Manager-Skills) | 8.5k | custom |
| [roadmap-planning](https://github.com/deanpeters/Product-Manager-Skills/blob/HEAD/skills/roadmap-planning/SKILL.md) | Turns product strategy into a sequenced roadmap through prioritisation, epic definition and stakeholder alignment | [@deanpeters](https://github.com/deanpeters) · [repo](https://github.com/deanpeters/Product-Manager-Skills) | 8.5k | custom |
| [user-story](https://github.com/deanpeters/Product-Manager-Skills/blob/HEAD/skills/user-story/SKILL.md) | Writes user stories in Mike Cohn format with testable Gherkin acceptance criteria | [@deanpeters](https://github.com/deanpeters) · [repo](https://github.com/deanpeters/Product-Manager-Skills) | 8.5k | custom |
| [measuring-pmf](https://github.com/RefoundAI/lenny-skills/blob/HEAD/skills/measuring-pmf/SKILL.md) | Judges product-market fit using customer feedback, retention benchmarks and organic growth signals | [@RefoundAI](https://github.com/RefoundAI) · [repo](https://github.com/RefoundAI/lenny-skills) | 1.7k | MIT |
| [positioning](https://github.com/RefoundAI/lenny-skills/blob/HEAD/skills/positioning/SKILL.md) | Defines a product's competitive alternatives, distinct value and target segments for its market | [@RefoundAI](https://github.com/RefoundAI) · [repo](https://github.com/RefoundAI/lenny-skills) | 1.7k | MIT |
| [user-research-cookiy](https://github.com/cookiy-ai/user-research-skill/blob/HEAD/SKILL.md) | Plans customer interviews, usability studies, screeners and surveys for user research projects | [@cookiy-ai](https://github.com/cookiy-ai) · [repo](https://github.com/cookiy-ai/user-research-skill) | 1.5k | MIT |

## Research & Science

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [last30days](https://github.com/mvanhorn/last30days-skill/blob/HEAD/skills/last30days/SKILL.md) | Researches what has been said about a topic over the past 30 days across several sources | [@mvanhorn](https://github.com/mvanhorn) · [repo](https://github.com/mvanhorn/last30days-skill) | 87.7k | MIT |
| [deep-research](https://github.com/Imbad0202/academic-research-skills/blob/HEAD/deep-research/SKILL.md) | Runs academic research with several agents: literature reviews, paper reviews, fact checks and short briefs | [@Imbad0202](https://github.com/Imbad0202) · [repo](https://github.com/Imbad0202/academic-research-skills) | 61.8k | custom |
| [polars](https://github.com/K-Dense-AI/scientific-agent-skills/blob/HEAD/skills/polars/SKILL.md) | Guides fast table processing and pandas migration in Python with the Polars DataFrame library | [@K-Dense-AI](https://github.com/K-Dense-AI) · [repo](https://github.com/K-Dense-AI/scientific-agent-skills) | 61.8k | MIT |
| [sympy](https://github.com/K-Dense-AI/scientific-agent-skills/blob/HEAD/skills/sympy/SKILL.md) | Solves algebra, calculus and equations exactly with SymPy instead of approximate numeric answers | [@K-Dense-AI](https://github.com/K-Dense-AI) · [repo](https://github.com/K-Dense-AI/scientific-agent-skills) | 61.8k | MIT |
| [nature-figure](https://github.com/Yuan1z0825/nature-skills/blob/HEAD/skills/nature-figure/SKILL.md) | Creates, revises, checks and exports scientific figures for journal papers in Python or R | [@Yuan1z0825](https://github.com/Yuan1z0825) · [repo](https://github.com/Yuan1z0825/nature-skills) | 58.3k | Apache-2.0 |
| [nature-response](https://github.com/Yuan1z0825/nature-skills/blob/HEAD/skills/nature-response/SKILL.md) | Drafts and checks replies to peer reviewers, revision cover letters and marked-up manuscripts | [@Yuan1z0825](https://github.com/Yuan1z0825) · [repo](https://github.com/Yuan1z0825/nature-skills) | 58.3k | Apache-2.0 |
| [us-stock-analysis](https://github.com/tradermonty/claude-trading-skills/blob/HEAD/skills/us-stock-analysis/SKILL.md) | Analyses a US stock's financials, business quality, valuation and chart patterns for research | [@tradermonty](https://github.com/tradermonty) · [repo](https://github.com/tradermonty/claude-trading-skills) | 11.3k | MIT |
| [research-paper-writing](https://github.com/Master-cai/Research-Paper-Writing-Skills/blob/HEAD/research-paper-writing/SKILL.md) | Improves structure, paragraph flow and presentation in machine learning, vision and NLP papers | [@Master-cai](https://github.com/Master-cai) · [repo](https://github.com/Master-cai/Research-Paper-Writing-Skills) | 9.2k | MIT |
| [research](https://github.com/Weizhena/Deep-Research-skills/blob/HEAD/skills/research-en/research/SKILL.md) | Does a first pass on a topic and produces an outline for later detailed research | [@Weizhena](https://github.com/Weizhena) · [repo](https://github.com/Weizhena/Deep-Research-skills) | 2.8k | MIT |
| [citation-management](https://github.com/K-Dense-AI/claude-scientific-writer/blob/HEAD/skills/citation-management/SKILL.md) | Finds papers in OpenAlex, PubMed and Google Scholar, extracts their metadata and validates citations | [@K-Dense-AI](https://github.com/K-Dense-AI) · [repo](https://github.com/K-Dense-AI/claude-scientific-writer) | 2.7k | MIT |

## Productivity & Notes

| Skill | What it does | Credit | Stars | Licence |
|---|---|---|---:|---|
| [i-have-adhd](https://github.com/ayghri/i-have-adhd/blob/HEAD/skills/i-have-adhd/SKILL.md) | Formats answers for readers with ADHD: next action first, numbered steps, fewer tangents | [@ayghri](https://github.com/ayghri) · [repo](https://github.com/ayghri/i-have-adhd) | 67.8k | MIT |
| [defuddle](https://github.com/obsidianmd/obsidian-skills/blob/HEAD/plugins/obsidian/skills/defuddle/SKILL.md) | Strips clutter from web pages and returns clean Markdown using the Defuddle command-line tool | [@obsidianmd](https://github.com/obsidianmd) · [repo](https://github.com/obsidianmd/obsidian-skills) | 59.9k | MIT |
| [obsidian-markdown](https://github.com/obsidianmd/obsidian-skills/blob/HEAD/plugins/obsidian/skills/obsidian-markdown/SKILL.md) | Writes Obsidian notes with correct wikilinks, embeds, callouts and properties | [@obsidianmd](https://github.com/obsidianmd) · [repo](https://github.com/obsidianmd/obsidian-skills) | 59.9k | MIT |
| [book-to-skill](https://github.com/virgiliojr94/book-to-skill/blob/HEAD/SKILL.md) | Converts a book or document, such as a PDF or EPUB, into a reusable agent skill | [@virgiliojr94](https://github.com/virgiliojr94) · [repo](https://github.com/virgiliojr94/book-to-skill) | 40.9k | MIT |
| [gws-calendar](https://github.com/googleworkspace/cli/blob/HEAD/skills/gws-calendar/SKILL.md) | Views and manages Google calendars and events through the Google Workspace command-line tool | [@googleworkspace](https://github.com/googleworkspace) · [repo](https://github.com/googleworkspace/cli) | 32.9k | Apache-2.0 |
| [gws-gmail](https://github.com/googleworkspace/cli/blob/HEAD/skills/gws-gmail/SKILL.md) | Sends, reads and manages Gmail messages through the Google Workspace command-line tool | [@googleworkspace](https://github.com/googleworkspace) · [repo](https://github.com/googleworkspace/cli) | 32.9k | Apache-2.0 |
| [gws-sheets](https://github.com/googleworkspace/cli/blob/HEAD/skills/gws-sheets/SKILL.md) | Reads and writes Google Sheets data through the Google Workspace command-line tool | [@googleworkspace](https://github.com/googleworkspace) · [repo](https://github.com/googleworkspace/cli) | 32.9k | Apache-2.0 |
| [summarize-meeting](https://github.com/phuryn/pm-skills/blob/HEAD/pm-execution/skills/summarize-meeting/SKILL.md) | Turns a meeting transcript into notes with topics, decisions, participants and action items | [@phuryn](https://github.com/phuryn) · [repo](https://github.com/phuryn/pm-skills) | 29k | MIT |
| [baoyu-youtube-transcript](https://github.com/JimLiu/baoyu-skills/blob/HEAD/skills/baoyu-youtube-transcript/SKILL.md) | Downloads YouTube transcripts and cover images, with language, chapter and speaker options | [@JimLiu](https://github.com/JimLiu) · [repo](https://github.com/JimLiu/baoyu-skills) | 28.7k | MIT |
| [notebooklm](https://github.com/teng-lin/notebooklm-py/blob/HEAD/SKILL.md) | Manages notebooks and sources in Google's Gemini Notebook (NotebookLM) from the command line or Python | [@teng-lin](https://github.com/teng-lin) · [repo](https://github.com/teng-lin/notebooklm-py) | 20.7k | MIT |
| [upskill](https://github.com/jakubkrehel/skills/blob/HEAD/skills/upskill/SKILL.md) | Studies your past agent sessions and proposes skills, hooks and automations that would save time | [@jakubkrehel](https://github.com/jakubkrehel) · [repo](https://github.com/jakubkrehel/skills) | 14.6k | MIT |
| [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain/blob/HEAD/SKILL.md) | Keeps an Obsidian vault current by rewriting existing pages and settling contradictions as sources arrive | [@eugeniughelbur](https://github.com/eugeniughelbur) · [repo](https://github.com/eugeniughelbur/obsidian-second-brain) | 5.8k | MIT |

## Credits

All credit goes to the authors linked in each row. This repository only links to their work and copies none of it. Each skill stays under its own licence. If you made something listed here and want it changed or removed, open an issue.
