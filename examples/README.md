# ZSKill — Examples & Usage Patterns

This page demonstrates how to choose and provide ZSKill instructions. These are illustrative prompt templates, not claims that a skill runs automatically.

## 1. Use one dedicated skill

Choose one skill when the task has a clear discipline.

**Example: Web Development**

1. Open [Web Development](../Web%20Development/Skill-v1.md).
2. Add its complete instructions to your AI tool.
3. Provide a concrete task:

```text
Using the Web Development skill, plan and implement a responsive
website for a small product. First clarify assumptions, then propose
the architecture, implement the required files, and provide test steps.
Do not claim that code was executed unless it was actually tested.
```

## 2. Combine dedicated skills

Choose multiple skills when the deliverable crosses disciplines.

**Example: a small online store**

- [Product Management](../Product%20Management/Skill-v1.md): define users, scope, and acceptance criteria.
- [UI/UX Design](../UI-UX%20Design/Skill-v1.md): design the shopping and checkout experience.
- [Web Development](../Web%20Development/Skill-v1.md): implement the application.
- [API Development](../API%20Development/Skill-v1.md): define backend contracts.
- [Software Testing & QA](../Software%20Testing%20%26%20QA/Skill-v1.md): plan and verify tests.
- [Technical SEO](../Technical%20SEO/Skill-v1.md): review crawlability and metadata.

Provide the relevant skill instructions to the AI tool. The files do not automatically connect or load each other.

## 3. Start with All-in-One, then specialize

Use [ZSKill All-in-One](../ZSKill%20All-in-One/Skill-v1.md) to classify a broad request and identify the relevant disciplines.

Then add the dedicated skill or skills for the critical parts of the work. For deep specialist tasks, using the dedicated skill is recommended.

## 4. A useful task brief

A strong request usually includes:

- **Goal:** what should be achieved?
- **Context:** what already exists?
- **Constraints:** platform, budget, tools, deadlines, and exclusions.
- **Deliverables:** code, plan, design, analysis, or documentation.
- **Acceptance criteria:** how will the result be judged?
- **Verification:** what must be tested, cited, or reviewed?

## 5. Before accepting the result

- Check that the output meets the stated requirements.
- Review assumptions and any missing information.
- Test code and commands in the intended environment.
- Verify external facts and links.
- Review security, privacy, accessibility, and licensing where relevant.
- Ask the assistant to identify anything it could not verify.

---

**Tip:** A focused skill is usually the best starting point for a focused task. Use All-in-One to coordinate broader work, not to replace specialist guidance.
