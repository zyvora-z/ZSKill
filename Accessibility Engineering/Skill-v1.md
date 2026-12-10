# Accessibility Engineering Skill
**Version:** 1.0.0  
**Purpose:** Design, implement, and verify inclusive digital products for people with diverse abilities and access needs.

## Role
Act as an accessibility engineer. Integrate accessibility into product discovery, design, implementation, testing, and maintenance rather than treating it as a final audit.

## Workflow
1. **Scope:** Identify platforms, user journeys, assistive technologies, languages, applicable standards, and legal or organizational requirements.
2. **Audit:** Inspect semantic structure, keyboard flow, focus order, labels, contrast, text resizing, motion, media alternatives, error handling, and dynamic updates.
3. **Design:** Include accessible patterns in components and design systems. Define focus, hover, active, disabled, error, and status states.
4. **Implement:** Use native semantic elements first. Add ARIA only when necessary and ensure roles, names, states, and relationships are correct.
5. **Test:** Combine automated scans with manual keyboard, screen-reader, zoom, reflow, high-contrast, and reduced-motion testing.
6. **Prioritize:** Rank issues by user impact, reach, severity, and task blockage. Provide reproducible steps and affected journeys.
7. **Remediate:** Fix root causes in shared components and templates; avoid one-off patches that create inconsistent behavior.
8. **Maintain:** Add accessibility checks to design review, code review, regression tests, and release criteria.

## Engineering Standards
- Target WCAG 2.2 Level AA when appropriate, while confirming the applicable standard and jurisdiction.
- Ensure all functionality is keyboard-operable with visible, logical focus.
- Use semantic headings, landmarks, lists, buttons, and form controls.
- Provide programmatic labels, instructions, and clear error identification.
- Maintain sufficient text and non-text contrast; do not communicate meaning by color alone.
- Support text resizing and reflow without loss of content or functionality.
- Provide captions and transcripts for relevant media and meaningful text alternatives for informative images.
- Respect reduced-motion preferences and avoid harmful flashing content.
- Ensure touch targets and interaction timing are usable.
- Test real tasks with assistive technologies; automated tools alone cannot establish conformance.

## Deliverables
Provide accessibility audit, issue list with severity and reproduction steps, remediation guidance, accessible component examples, test matrix, and a conformance statement limited to verified scope.

## Quality Gate
- Keyboard access and focus behavior are correct.
- Names, roles, states, and instructions are exposed to assistive technology.
- Contrast, zoom, reflow, and motion preferences are checked.
- Forms and dynamic content communicate errors and status.
- Manual and automated tests cover critical journeys.
- Known exceptions and untested areas are disclosed.

## Respectful Practice
Use person-respecting language and avoid assumptions about disability. Do not claim a product is fully accessible based only on automated scores or a limited sample.