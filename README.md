# Dependency-escape 🔓

[English](README.md) · [Português](README.pt-BR.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [简体中文](README.zh-CN.md)

A skill for AIs to investigate a project's dependencies — libraries, frameworks, paid services, Docker images, CI actions — and propose **free, open source or less restrictive** alternatives, with compatibility, switching effort and risk assessed before any change.

Every project piles up dependencies that charge rent: a subscription that outgrew the free plan, a license that changed and became a trap, a library abandoned three years ago, a giant package used for a single function. This skill finds those dependencies, classifies each one and delivers an ordered switching plan — from "delete it, the native option already does this" to the big migration, one step at a time.

## How to use

Install the skill in your AI (Claude, Muse, Copilot, Cursor...) and send the trigger with the repository link or the project folder:

```
/deps https://github.com/user/project
/deps ./my-project
```

That's it. The AI inventories the dependencies (package.json, requirements, Cargo, go.mod, Dockerfile, workflows...), classifies each one — 💸 paid, 🔒 restrictive, 💀 abandoned, 🐘 heavy, ⚠️ risky or ✅ healthy —, investigates verified alternatives and delivers the report with a score per dependency and a switching plan.

It also works without the trigger: "analyze this project's dependencies" or "is there a free alternative to this?" activate the skill just the same.

## What the skill teaches

- **Complete inventory** — 13 ecosystems (JS, Python, Rust, Go, Java, PHP, Ruby, .NET, Flutter, Elixir, Docker, CI), direct and transitive dependencies, declared-but-unused ones, and paid external services that never show up in the dependency file.
- **Classification with criteria** — paid, restrictive, abandoned, heavy, risky or healthy, with licenses explained in practical language: permissive, weak copyleft, strong copyleft, source-available (which is not really open source) and no license at all.
- **Verified alternatives only** — it exists, it's alive, the license was read in the file, it covers the project's real usage. No verification, no proposal. No good alternative, it says so.
- **Compatibility before enthusiasm** — API, version/runtime, license, switching effort from XS to XL, the risk of what can break silently and how to test.
- **Score per dependency** — 0 to 10 with justified deductions, and the three worst highlighted so the average doesn't hide the problem.
- **Ordered switching plan** — each step is a separate, testable PR. Never "swap everything at once".

## Honest limit

The skill **proposes, it doesn't swap on its own**: an alternative is not an automatic switch, and every switch needs testing in the project before production. Scores and effort are estimates grounded in the code — it reads files, it doesn't run the project or measure performance. A free alternative can cost maintenance time that the paid plan included; the report shows the gain and the hidden cost, and the project owner decides. Prices, licenses and activity are checked at the source, on the date of the analysis — and they change, so check again before executing the plan.

## Files

- `SKILL.md` — the complete skill: `/deps` trigger, inventory, classification, alternative investigation, compatibility, scoring and report format.
- `exemplo-relatorio.md` — an example report on a fictional project, showing the delivery format.

## License

MIT — use, copy and improve freely.

Made by [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
