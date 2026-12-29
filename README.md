# TrustGuard for Agents

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1-blue.svg)
![UNKNOWN? → fail closed](https://img.shields.io/badge/UNKNOWN%3F_%E2%86%92_fail_closed-red)

**Welcome!** If your AI agent installs tools, packages, or models on
your behalf, TrustGuard gives you a simple, auditable way to decide
what gets in — and what stays out. Start with the
[Quickstart](#quickstart) below, read the full rules in
[`SPEC.md`](SPEC.md), and adapt the procedure to your own setup.
TrustGuard is free and open source under the [MIT License](LICENSE).

A fail-closed security gate procedure for AI agent setups that install
third-party tools, packages, and models.

**Languages:** **English** | [Deutsch](README.de.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [Português](README.pt.md) | [Français](README.fr.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

## The problem

AI agents increasingly install software on behalf of their operators:
tools from repositories, packages from registries, model weights from
hubs — often with little more than a quick look at a README. A single
scanner run is not an approval procedure, and "no findings" is not the
same as "checked and safe".

## The idea

TrustGuard is a **procedure**, not a framework and not a piece of
software. Every external artifact — a tool, a repository, a package, a
local model — passes through a fixed set of stages **before** it is
installed or executed. Each stage produces one of four verdicts:

| Verdict | Meaning |
|---|---|
| **PASS** | All mandatory stages ran, no open critical findings, evidence documented. |
| **WARN** | Findings or gaps with a limited, explicitly named risk. Use only with the owner's explicit approval. |
| **BLOCKED** | No license, a critical reachable vulnerability, unexplained data exfiltration, a failed execution-risk check — or the owner says no. |
| **UNKNOWN** | A stage did not run, a tool was missing, or the source could not be verified. |

Three rules hold the whole thing together:

1. **UNKNOWN is fail-closed.** It never silently becomes PASS.
2. **The worst relevant single-stage state decides the overall verdict.**
   A good result in one stage never erases a BLOCKED or UNKNOWN in another.
3. **WARN requires a human decision.** Only the owner can approve a WARN
   — and an approval never lifts a BLOCKED or an UNKNOWN.

Every gate run is **logged**: what was checked, which version and hash,
when, the per-stage results, the overall verdict, and who checked it.

TrustGuard does not replace scanners. It orchestrates existing
open-source scanners and human approval into one auditable decision
procedure.

## Repository contents

- **`SPEC.md`** — the full gate specification: stages 0–8, verdict logic,
  decision rules, logging requirements, escalation.
- **`templates/adoption-prompt.md`** — a copy-paste prompt template that
  lets a second agent (or a reviewer agent) adopt the same gate in its
  own environment.
- **`templates/gate-log-template.md`** — an empty log template for
  recording gate runs.
- **`examples/synthetic-run.md`** — a fully fictional example gate run,
  so you can see the format before your first real one.
- **`LICENSE`** — MIT.

## Quickstart

1. **Read `SPEC.md`** and decide which stages are mandatory for each
   artifact class in your environment (tool, package, model).
2. **Take an inventory** of your environment: operating system,
   runtimes, scanners already available, software already installed.
   Anything you cannot verify starts as UNKNOWN.
3. **Set up a gate log** using `templates/gate-log-template.md`, in
   whatever register your setup uses.
4. **Verify your scanner setup** on a deliberately vulnerable synthetic
   example before trusting it on real candidates.
5. **Run the gate on everything new**, without exception — including on
   any scanner you want to install in order to run the gate itself.

To spread the gate to another agent in your setup, hand it
`templates/adoption-prompt.md` with the placeholders filled in.

## Adapting it

The procedure is deliberately environment-agnostic. Each setup must
define for itself: the mandatory stages per artifact class, where the
gate log lives, and how the owner gives (or refuses) a WARN approval.
Those decisions belong in your own operating notes, not in this spec.

## License

MIT — see [LICENSE](LICENSE).
