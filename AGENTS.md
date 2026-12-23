# Monorepo Migration Planner for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

Plan a multi-repo to monorepo migration: tooling choice, history preservation, CI redesign, phased rollout.

Use it when: Your team's repos have drifted apart and shared code is copy-pasted.

It produces: A migration plan: inventory, tooling decision, history strategy, CI/build design, phase plan with exit criteria.

## Agent instructions

When a request matches this skill, follow the Monorepo Migration Planner for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Repos involved and sizes
- Languages and build tools
- Team size and release cadence
- Pain points driving the move

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Inventory honestly

Repo sizes, coupling, shared libraries, divergent versions of the same code.

### 2. Choose tooling by constraints

Build system and task runner matched to languages and team experience, with trade-offs stated.

### 3. Preserve history deliberately

Subtree/filter-repo approach per repo, and what history you accept losing.

### 4. Design CI for scale

Affected-only builds, caching, ownership rules per package.

### 5. Phase the rollout

Pilot with two repos, exit criteria, then waves; keep old repos read-only, not deleted.

### 6. Govern the result

Code owners, versioning policy, and how releases work per package.

## Output format

A migration plan: inventory, tooling decision, history strategy, CI/build design, phase plan with exit criteria.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A migration plan: inventory, tooling decision, history strategy, CI/build design, phase plan with exit criteria.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never promise the migration fixes process problems by itself.
- Flag secrets in old history before importing anything.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Overpower (Overpower) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
