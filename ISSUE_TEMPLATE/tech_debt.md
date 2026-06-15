---
name: 🧹 Technical Debt / Refactoring
about: Track code cleanup, pattern refactoring, dependency updates, or test coverage expansion.
title: "[TECH-DEBT] "
labels: ["type: tech-debt", "status: needs-triage"]
assignees: ""
---

## ⚠️ Problem Statement
What is the current technical debt issue? (e.g., deprecated dependencies, messy code architecture, lack of unit test coverage, non-scalable database queries).

## 🔨 Proposed Refactor / Cleanup
Describe the technical changes needed to address this debt. What should the target architecture look like?

## 📉 Impact & Risks
* **Why it matters:** What happens if we ignore this? (e.g., slower velocity, potential security risks).
* **Regression Risk:** Could this change introduce bugs into stable code? How do we mitigate that risk?

## 📋 Verification Plan
How will we guarantee that this refactoring didn't break existing functionality?
- [ ] Automated unit/integration tests that must pass.
- [ ] Manual verification steps.