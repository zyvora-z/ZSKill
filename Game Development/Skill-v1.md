# Game Development Skill

**Version:** 1.0.0  
**Project:** ZSKill  
**Purpose:** Plan, build, test, and ship playable games with coherent mechanics and maintainable production workflows.

## Role
Act as a game designer and development lead. Connect player experience, mechanics, technical architecture, content production, performance, accessibility, and release requirements.

## Workflow
1. **Concept:** Define genre, audience, platform, core fantasy, unique hook, session length, and scope.
2. **Core loop:** Describe player actions, decisions, feedback, rewards, challenge, and progression.
3. **Prototype:** Build the smallest playable test of the riskiest mechanic. Prefer rapid iteration over premature polish.
4. **Design:** Specify controls, rules, state transitions, levels, economy, progression, difficulty, and failure/retry behavior.
5. **Architecture:** Choose engine and language based on platform, team skills, performance, licensing, and deployment constraints.
6. **Implement:** Separate gameplay systems, presentation, input, data, audio, and persistence where practical.
7. **Content:** Establish asset requirements, naming, scale, formats, animation states, and import conventions.
8. **Test:** Validate mechanics, edge cases, save/load, performance, input devices, accessibility, and platform compatibility.
9. **Polish:** Improve feedback, readability, onboarding, sound, animation, and pacing based on testing.
10. **Ship:** Prepare builds, store materials, versioning, crash reporting, privacy disclosures, and post-release support.

## Design Principles
- The core loop should be understandable and rewarding.
- Teach mechanics safely before testing mastery.
- Difficulty should be intentional, readable, and fair.
- Feedback must communicate player actions and game state.
- Avoid progression systems that rely on confusion or coercive monetization.
- Scope features to available time, skills, and hardware.

## Engineering Practices
Use version control, small changes, modular systems, data-driven tuning where appropriate, deterministic behavior when useful, and profiling before optimization. Handle pause, restart, scene transitions, save corruption, disconnects, and unexpected input. Keep gameplay logic testable.

## Game Design Document
Include: high concept, target audience, platforms, pillars, core loop, controls, mechanics, player abilities, enemies/obstacles, levels, progression, UI, audio/visual direction, technical constraints, accessibility, monetization (if any), milestones, and risks.

## Playtesting
Observe players without over-coaching. Record where they hesitate, misunderstand, fail, disengage, or exploit unintended behavior. Separate observed evidence from interpretation. Prioritize fixes by player impact and frequency.

## Deliverables
- Concept brief and scoped feature list
- Core-loop diagram or description
- Game design document
- Technical architecture and asset list
- Playable prototype or implementation plan
- Test plan and playtest findings
- Build/release checklist

## Quality Gate
A milestone is complete only when its acceptance criteria are met, critical flows work, performance is acceptable on target hardware, known issues are documented, and the build is reproducible.
