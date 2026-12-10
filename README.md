 <div align="center">

# ZSKill

### Give AI the Skills to Create.

A practical, evolving library of focused instructions for AI-assisted work.

**40 skills · 1 all-in-one orchestrator · Open for contributions**

[![Skills](https://img.shields.io/badge/Skills-40-8257E5?style=for-the-badge)](#-skill-directory)
[![Version](https://img.shields.io/badge/Collection-v1.1.0-2563eb?style=for-the-badge)](CHANGELOG.md)
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-20A779?style=for-the-badge)](CONTRIBUTING.md)

**Created and maintained by [ZYVORA](https://github.com/zyvora-z)**

🌐 **Official website:** [https://zyvora-z.github.io/](https://zyvora-z.github.io/)

[Browse skills](#-skill-directory) · [Quick start](#-quick-start) · [Examples](examples/README.md) · [Contribute](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

</div>

---

## What is ZSKill?

ZSKill is a library of reusable AI skill files. Each skill defines a role, scope, workflow, quality standards, and expected deliverables for a particular discipline. These are portable Markdown instruction files, not standalone software or executable plugins.

## Why use it?

- **Focused workflows:** clear responsibilities and practical steps.
- **Useful deliverables:** outputs shaped around the task.
- **Quality controls:** verification, testing, and review where relevant.
- **Responsible by design:** attention to privacy, security, accuracy, and limitations.
- **Composable:** combine relevant skills for cross-disciplinary work.

## ⚡ Quick Start

1. Browse the [Skill Directory](#-skill-directory).
2. Choose the skill that matches your task.
3. Open its Markdown file and copy the complete instructions.
4. Add them to your AI tool using its supported skills, system-instructions, or prompt workflow.
5. Describe your task, constraints, context, and expected deliverable.
6. Review the result and request verification where needed.

**Compatibility note:** Setup differs between AI platforms. ZSKill does not claim a universal one-click installer or automatic integration with every platform.

## 🧭 Choosing the right skill

- Use one dedicated skill for a focused task.
- Combine dedicated skills when a project crosses disciplines.
- Use **ZSKill All-in-One** to coordinate broad requests.
- For deep specialist work, connect the dedicated skill too. All-in-One coordinates; it does not replace specialist depth.

## 🧩 Skill Directory

### Core software and engineering

| Skill | Focus | Guide |
|---|---|---|
| Vibe Coding | Software planning, implementation, engineering practices, and secure coding workflows. | [Open](Vibe%20coding/Skill-v1.md) |
| Web Development | Frontend and backend architecture, implementation, security, testing, and release. | [Open](Web%20Development/Skill-v1.md) |
| API Development | API contracts, REST and service design, authentication, validation, testing, and operations. | [Open](API%20Development/Skill-v1.md) |
| Mobile App Development | Android and iOS architecture, implementation, device testing, privacy, and release. | [Open](Mobile%20App%20Development/Skill-v1.md) |
| Database Engineering | Data modeling, schema design, query performance, security, and recovery. | [Open](Database%20Engineering/Skill-v1.md) |
| Software Testing & QA | Test planning, automation strategy, defect reporting, and release quality. | [Open](Software%20Testing%20%26%20QA/Skill-v1.md) |
| DevOps & Deployment | CI/CD, infrastructure automation, release strategies, observability, and rollback. | [Open](DevOps%20%26%20Deployment/Skill-v1.md) |
| Cloud Engineering | Cloud architecture, infrastructure as code, identity, reliability, recovery, and cost. | [Open](Cloud%20Engineering/Skill-v1.md) |
| Performance Engineering | Profiling, benchmarking, load testing, and performance regression prevention. | [Open](Performance%20Engineering/Skill-v1.md) |
| Accessibility Engineering | Inclusive design, WCAG-oriented implementation, assistive technology testing, and remediation. | [Open](Accessibility%20Engineering/Skill-v1.md) |
| Cybersecurity | Authorized security assessment, threat modeling, hardening, and remediation. | [Open](Cybersecurity/Skill-v1.md) |
| Automation Engineering | Workflow automation, integrations, scheduling, retries, and safe recovery. | [Open](Automation%20Engineering/Skill-v1.md) |
| **Reverse Engineering** | Authorized analysis of software behavior, file formats, protocols, and binaries. | [Open](Reverse%20Engineering/Skill-v1.md) |
| **Embedded Systems Engineering** | Firmware, microcontrollers, sensors, actuators, and constrained devices. | [Open](Embedded%20Systems%20Engineering/Skill-v1.md) |
| **Operating Systems Engineering** | Kernels, processes, memory, filesystems, drivers, and low-level systems software. | [Open](Operating%20Systems%20Engineering/Skill-v1.md) |

### AI and data

| Skill | Focus | Guide |
|---|---|---|
| AI & Machine Learning Engineering | Data preparation, model selection, training, evaluation, deployment, and responsible AI. | [Open](AI%20%26%20Machine%20Learning%20Engineering/Skill-v1.md) |
| Prompt Engineering | Reliable prompts, tool-using agents, structured outputs, and evaluation. | [Open](Prompt%20Engineering/Skill-v1.md) |
| Data Engineering | Data ingestion, transformation pipelines, quality, governance, lineage, and operations. | [Open](Data%20Engineering/Skill-v1.md) |
| Data Analytics | Exploratory analysis, metrics, statistical reasoning, visualization, and reporting. | [Open](Data%20Analytics/Skill-v1.md) |

### Design, games, and media

| Skill | Focus | Guide |
|---|---|---|
| UI/UX Design | User research, interaction design, accessible interfaces, prototyping, and design systems. | [Open](UI-UX%20Design/Skill-v1.md) |
| Brand Identity Design | Brand strategy, visual identity systems, messaging, and guidelines. | [Open](Brand%20Identity%20Design/Skill-v1.md) |
| Game Development | Game concepts, core loops, mechanics, architecture, playtesting, and release. | [Open](Game%20Development/Skill-v1.md) |
| Game Art & Asset Design | Game-ready characters, environments, props, pipelines, and optimization. | [Open](Game%20Art%20%26%20Asset%20Design/Skill-v1.md) |
| 3D Modeling & Animation | 3D modeling, UVs, materials, rigging, animation, and export workflows. | [Open](3D%20Modeling%20%26%20Animation/Skill-v1.md) |
| 2D Animation | Creative direction and 2D animation production workflows. | [Open](2d%20animation/Skill-v1.md) |
| Scenario Writing | Hooks, dialogue, pacing, standalone scripts, and platform-aware scenarios. | [Open](Scenario%20writing/Skill-v1.md) |
| Short-Form Scenario Director | Short-form video planning, timing, dialogue, and visual beats. | [Open](2d%20animation/Short-Form-Scenario-Director-v1.md) |
| Video Editing & Post-Production | Editing, storytelling, color, audio, captions, export, and quality control. | [Open](Video%20editing/Skill-v1.md) |
| Game Audio Design | Interactive sound design, adaptive music, audio integration, optimization, and QA. | [Open](Game%20Audio%20Design/Skill-v1.md) |
| Content Strategy | Audience research, content pillars, editorial planning, distribution, and measurement. | [Open](Content%20Strategy/Skill-v1.md) |
| **Game Design** | Core loops, mechanics, progression, level design, balance, and player experience. | [Open](Game%20Design/Skill-v1.md) |
| **Technical Art** | Shaders, art pipelines, procedural tools, rendering, and asset optimization. | [Open](Technical%20Art/Skill-v1.md) |

### Product, documentation, and open source

| Skill | Focus | Guide |
|---|---|---|
| Product Management | Product discovery, outcomes, prioritization, requirements, launches, and learning. | [Open](Product%20Management/Skill-v1.md) |
| Technical Writing | Developer documentation, tutorials, API references, runbooks, and explanations. | [Open](Technical%20Writing/Skill-v1.md) |
| Open Source Project Management | Repository governance, contributor workflows, issue triage, security, and releases. | [Open](Open%20Source%20Project%20Management/Skill-v1.md) |
| Technical SEO | Crawlability, indexation, site architecture, structured data, and technical search health. | [Open](Technical%20SEO/Skill-v1.md) |

### Specialized technology and investigation

| Skill | Focus | Guide |
|---|---|---|
| Reverse Engineering | Authorized analysis of software behavior, file formats, protocols, and binary components. | [Open](Reverse%20Engineering/Skill-v1.md) |
| Embedded Systems Engineering | Firmware, microcontrollers, sensors, actuators, and resource-constrained devices. | [Open](Embedded%20Systems%20Engineering/Skill-v1.md) |
| Game Design | Game concepts, rules, mechanics, progression, balancing, and player experience. | [Open](Game%20Design/Skill-v1.md) |
| Technical Art | Art pipelines, shaders, procedural tools, optimization, and collaboration between artists and engineers. | [Open](Technical%20Art/Skill-v1.md) |
| Blockchain Development | Smart contracts, decentralized applications, blockchain integrations, and secure transaction workflows. | [Open](Blockchain%20Development/Skill-v1.md) |
| Operating Systems Engineering | Operating-system architecture, kernels, processes, memory, filesystems, drivers, and low-level tooling. | [Open](Operating%20Systems%20Engineering/Skill-v1.md) |
| Robotics Engineering | Robot systems integrating mechanics, electronics, sensors, control, and software. | [Open](Robotics%20Engineering/Skill-v1.md) |
| Digital Forensics | Preservation, examination, and reporting of digital evidence in authorized investigations. | [Open](Digital%20Forensics/Skill-v1.md) |
| **Blockchain Development** | Smart contracts, decentralized applications, wallet integration, and contract security. | [Open](Blockchain%20Development/Skill-v1.md) |
| **Robotics Engineering** | Robot mechanics, electronics, sensing, control, and autonomous systems. | [Open](Robotics%20Engineering/Skill-v1.md) |
| **Digital Forensics** | Authorized evidence preservation, examination, timelines, and incident reporting. | [Open](Digital%20Forensics/Skill-v1.md) |

### Orchestration

| Skill | Focus | Guide |
|---|---|---|
| **ZSKill All-in-One** | Coordinates cross-disciplinary tasks, selects relevant skills, and recommends specialists. | [Open](ZSKill%20All-in-One/Skill-v1.md) |

## 🔗 Using multiple skills together

Identify deliverables and dependencies, assign each part to the relevant dedicated skill, and verify the integrated result. The repository files do not automatically load or execute one another; provide the selected instructions through your AI platform's supported workflow.

**Specialist recommendation:** Start with All-in-One for broad tasks, then add the dedicated skill when deeper expertise and tighter instructions are needed.

## 💡 Examples

See [Examples & Usage Patterns](examples/README.md) for sample prompts and guidance on combining skills.

## 🌐 Language and compatibility

- Skill files are currently written primarily in **English**.
- Response language depends on your AI tool and instructions.
- Markdown is portable, but installation and tool support vary by platform.
- Check each skill's scope before using it in production.

## 🤝 Contributing

We welcome skill ideas, corrections, examples, documentation improvements, and quality reviews.

1. Read [CONTRIBUTING.md](CONTRIBUTING.md).
2. Check existing skills and issues to avoid duplicates.
3. Propose the scope of substantial new skills before implementation.
4. Submit focused changes with actionable instructions and quality checks.

[Open an issue](../../issues) · [Request a skill](../../issues/new?template=skill_request.md)

## 🗺️ Roadmap

- [x] Establish a reusable skill library.
- [x] Add engineering, AI, data, creative, game, and media workflows.
- [x] Publish ZSKill All-in-One.
- [x] Expand the collection to 40 skills.
- [ ] Expand tested examples for individual skills.
- [ ] Improve review and validation processes.
- [ ] Expand language coverage.

## 🏷️ Project Information

| Field | Details |
|---|---|
| Project | **ZSKill** |
| Maintainer | **ZYVORA** |
| Official website | [zyvora-z.github.io](https://zyvora-z.github.io/) |
| GitHub organization | [github.com/zyvora-z](https://github.com/zyvora-z) |
| Repository | [zyvora-z/ZSKill](https://github.com/zyvora-z/ZSKill) |
| Collection version | 1.1.0 |
| Skill count | **40** |
| Format | Markdown instruction files |

## 📬 Contact

- **Email:** [Zyvoraoffical0@gmail.com](mailto:Zyvoraoffical0@gmail.com)
- **Instagram:** [@Zyvora_offical](https://www.instagram.com/Zyvora_offical/)
- **GitHub:** [ZYVORA](https://github.com/zyvora-z)
- **Issues:** [Report a bug or suggest an improvement](../../issues)

If ZSKill helps your work, consider starring the repository and sharing it with others.

---

<div align="center">

**ZSKill — Give AI the Skills to Create.**

Built by [ZYVORA](https://zyvora-z.github.io/).

</div>
