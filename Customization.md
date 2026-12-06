# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
## Customization

WorkPilot AI lets you tune how agents work, what they're allowed to do, and how the app looks, at nearly every level — from a single task to the whole organization.

**Engines and models.** Provider, model and effort can be set per task, and changed mid-task. Several accounts can be registered per provider, each with its own default and an optional monthly budget; a project or even a single Kanban card can pin its own account. Automatic failover follows a chain you order yourself (Claude accounts, API profiles, Copilot, OpenAI, Mistral, Ollama…), so a rate-limited or expired account hands off without losing progress.

**How agents behave.** The **personal coach** learns your coding style per language from your git history and lint config and feeds those preferences to the coder and QA fixer. **Learned review conventions** let you accept or reject AI review findings; a repeatedly rejected kind of remark is downgraded and eventually stops being raised (security and critical findings never are), and the learned rules can be reviewed or reset per project. **Guardrails as code** (`workpilot.policy.yaml`) set allowed working hours, forbidden or review-required files, token budgets, and approval tiers — enforced on every provider and reviewable in an audit trail.

**Look and feel.** Seven light/dark color themes plus a theme editor, full English and French interfaces (dates and pickers follow the app's language, not the system region), and a resizable menu you rearrange yourself: drag pages between spaces, reorder pins, or hide pages unused for 30 days. Kanban cards take their color from task type, and Pixel Office characters can wear a skin you choose.

| Area | What you customize |
|---|---|
| Engines | Provider, model, effort per task; account failover order |
| Agent behavior | Coding style (coach), review conventions, policy rules |
| Interface | Themes, language (en/fr), menu layout |
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
