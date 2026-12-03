# SOLID — Five Questions About a Design

Apply the normative CD rules and exceptions in [the skill](../SKILL.md), and applicable clean-code rules. These techniques are not automatic transformations or exemptions from standards. A directly observed rule violation does not require a runtime defect.

Original guidance based on Robert C. Martin, *Clean Architecture* (2017), Chapters 7–11. These principles help make a design easier to change; they do not prescribe a number of types or interfaces.

## Instructions

1. **Single Responsibility (SRP):** Identify who needs each rule and why it changes. Separate unrelated rules when changes to one would unnecessarily affect the other. Keep related state and behaviour together.
2. **Open–Closed (OCP):** If an existing or approved variation repeatedly forces changes to stable policy, consider a focused extension point. Do not invent one for hypothetical future cases.
3. **Liskov Substitution (LSP):** When one implementation replaces another, check that consumers can still rely on the promised results, failures and side effects. Matching method names is not enough.
4. **Interface Segregation (ISP):** Give consumers the capabilities they actually need. Do not force unrelated dependencies on them, but do not split a cohesive contract into tiny interfaces merely to satisfy a rule.
5. **Dependency Inversion (DIP):** Keep important rules independent of replaceable technical details when the boundary requires it. Let the policy define the contract it needs rather than depending on a vendor's implementation. A concrete dependency may still be the simplest correct local design.

Apply these together. Identify the actual change, consumer or risk each extra boundary addresses. Compare the simpler alternative and its costs. Use [class design](design.md) and [abstraction decisions](abstraction-decisions.md) for local trade-offs; respect the approved architecture for component boundaries.
