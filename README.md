<div align="center">

# 📖 Bounty Skill

[![Version](https://img.shields.io/badge/version-2.1.0-blue?style=for-the-badge)](https://github.com/IpongJkBase/Bounty-Skill/releases/tag/v2.1.0)
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![Skill](https://img.shields.io/badge/skill-SKILL.md-orange?style=for-the-badge)](bounty-skill/SKILL.md)
[![Lines](https://img.shields.io/badge/skill%20size-1143%20lines-purple?style=for-the-badge)](bounty-skill/SKILL.md)
[![Agents](https://img.shields.io/badge/works%20with-Claude%20%7C%20Hermes%20%7C%20OpenAI%20%7C%20any%20agent-black?style=for-the-badge)](#-install-the-skill)

[⬇️ Download ZIP](https://github.com/IpongJkBase/Bounty-Skill/releases/tag/v2.1.0) •
[📄 Read the skill](bounty-skill/SKILL.md) •
[🚀 Quick start](#-install-the-skill) •
[💬 Example prompts](#-example-prompts) •
[❓ FAQ](#-faq)

</div>

---

## 🚀 Install the skill

<div align="center">

### ⚡ One file. One minute. Any agent. ⚡

**Download → drop it in your skills folder → restart your agent → start hunting.**

</div>

| Step | What you do | Time |
|---|---|---|
| 1️⃣ | Download **`bounty-skill.zip`** from the [latest release](https://github.com/IpongJkBase/Bounty-Skill/releases/tag/v2.1.0) | 10 seconds |
| 2️⃣ | Extract it into your agent's skills folder (table below) | 20 seconds |
| 3️⃣ | Restart or reload your agent | 10 seconds |
| 4️⃣ | Say: *“Use the bounty skill…”* | done ✅ |

### 📦 Option A — Download the ZIP (easiest)

1. Go to the [latest release](https://github.com/IpongJkBase/Bounty-Skill/releases/tag/v2.1.0)
2. Download **`bounty-skill.zip`**
3. Extract it into your agent's skills folder
4. Restart or reload your agent

### 🧬 Option B — Clone the repo

```bash
git clone https://github.com/IpongJkBase/Bounty-Skill.git
cp -r Bounty-Skill/bounty-skill <your-skills-dir>/
```

### 🎯 Option C — Single file, straight from GitHub

```bash
mkdir -p <your-skills-dir>/bounty-skill
curl -L https://raw.githubusercontent.com/IpongJkBase/Bounty-Skill/main/bounty-skill/SKILL.md \
  -o <your-skills-dir>/bounty-skill/SKILL.md
```

### 🗂️ Where is my skills folder?

| Agent | Skills folder |
|---|---|
| **Claude Code** | `~/.claude/skills/` |
| **Hermes** | `~/.hermes/skills/` |
| **OpenAI / Codex-style agents** | your agent's configured skills directory |
| **Any other agent** | wherever it loads `SKILL.md` folders from — check its docs |

After installing, your folder should look like this:

```text
<your-skills-dir>/
└── bounty-skill/
    └── SKILL.md
```

> ✅ **Check it worked:** ask your agent *“Use the bounty skill and recap the proof gate.”* If it answers with code evidence + local PoC + clean control, you're in.

### 🗑️ Remove it

Delete the `bounty-skill` folder. That's it. No config, no leftovers.

---

## 🤔 Why does this skill exist?

Most bug bounty time is not lost finding bugs. It is lost on:

- 🎯 Hunting a program that **cannot pay** you (credit-only, closed, fee-gated, out of scope)
- 👯 Submitting a bug someone else **already reported privately** → duplicate, $0
- 🧪 Sending a finding with **no working proof** → closed as informative
- 📝 Writing a report a triager **cannot reproduce** in two minutes
- 🔁 Repeating the **same mistakes** hunt after hunt

**Bounty Skill** is one complete, original workflow distilled from hundreds of bug-bounty and security skills plus real hunt outcomes — paid, duplicate, rejected, and held — into a single `SKILL.md` your AI agent can follow end to end.

> 🧠 The structure is the lesson. The error database at the end was paid for in real $0 results, so you don't have to pay for it again.

---

## ✨ Features at a glance

| | Feature | What it does for you |
|---|---|---|
| 🚪 | **Program selection gate** | Free submission only, cash/token programs only, credit-only skipped before you burn an hour |
| 🔭 | **Recon playbook** | Pin the version, map the surface, code-first recon before touching anything |
| 👯 | **Duplicate research** | HexBrain disclosed-report checks after recon, before hunting a class |
| 🐛 | **Every major vuln class** | Auth, access control, web classics, injection, API, crypto/web3, supply chain, chaining |
| 🧾 | **Proof gate** | Code evidence `file:line` **plus** a local PoC **plus** a clean control — or it doesn't ship |
| 🔁 | **Intensive recheck** | Attack your own finding, score confidence %, downgrade honestly |
| 📋 | **Recap before submit** | Candidate / unproven / no bug — with type, confidence, and realistic payout |
| ✍️ | **Human-like reports** | Standard, email, bundle, and follow-up templates that read like a person wrote them |
| 🏟️ | **Platform notes** | HackerOne, Bugcrowd, YesWeHack, Immunefi, and direct-email routes |
| 📊 | **Submission tracking** | Waves, statuses, duplicates, and what to do after you hit send |
| 🪤 | **Error database** | Real traps: out-of-scope assets, by-design hardening, private duplicates, reply limits |
| 🚫 | **$0 class list** | The finding types that almost always pay nothing — skip them early |

---

## 🗺️ The workflow

```text
┌─────────────────────────────────────────────────────────────────┐
│  1  DISCOVER     find programs that are open and can pay        │
│  2  GATE         free submit? cash/token? in scope? eligible?   │
│  3  RECON        pin version · map surface · read the code      │
│  4  DUPLICATES   HexBrain disclosed-report research             │
│  5  HUNT         vuln classes, Medium–High impact first         │
│  6  PROVE        file:line + local PoC + clean control          │
│  7  RECHECK      attack your own finding · confidence %         │
│  8  RECAP        candidate / unproven / no bug — then decide    │
│  9  REPORT       human-like, PoC inside, easy to reproduce      │
│ 10  TRACK        status, replies, duplicates, lessons learned   │
└─────────────────────────────────────────────────────────────────┘
```

### Stage by stage

| Stage | Name | The question it answers |
|---|---|---|
| 1 | Program discovery | Where are the open programs that can actually pay? |
| 2 | Eligibility & cost gate | Can I submit for free, and am I allowed to? |
| 3 | Scope & policy reading | Is this exact asset in scope, right now? |
| 4 | Recon | What is this thing, which version, where is the code? |
| 5 | Duplicate research | Has this already been reported and disclosed? |
| 6 | Vulnerability classes | What should I actually look for, in detail? |
| 7 | Proof gate | Can I prove it with code + PoC + control? |
| 8 | Writing the PoC | Is my proof small, clean, and rerunnable? |
| 9 | Intensive recheck | Does it survive my own attempts to kill it? |
| 10 | Recap before submit | Submit, hold, or drop — and why? |
| 11 | Report writing | Can a triager reproduce this in two minutes? |
| 12 | Platform notes | How does this platform's triage actually work? |
| 13 | Submission waves & tracking | What did I send, where, and what came back? |
| 14 | After submission | How do I reply, follow up, and close the loop? |
| 15 | Writeup techniques | What are hunters publishing that I should check? |
| 16 | Error database | Which traps have already cost real money? |
| 17 | Workflow summary | The whole hunt on one page |

---

## 🐛 Vulnerability classes covered

<details>
<summary><b>🔐 Account takeover & authentication</b></summary>

OAuth state/session binding, password-reset token lifecycle, OTP logic, session fixation, login CSRF, account-linking flows, and the small state-machine bugs that turn into full takeover.

</details>

<details>
<summary><b>🚧 Access control & authorization</b></summary>

IDOR/BOLA, broken function-level authorization, privilege escalation, tenant isolation failures, and role checks that exist in the UI but not on the server.

</details>

<details>
<summary><b>🌐 Web application classics</b></summary>

XSS with real impact, CSRF on state-changing actions, open redirect chains, clickjacking where it matters, and the difference between a finding and a footnote.

</details>

<details>
<summary><b>💉 Injection & server-side</b></summary>

SQLi, SSRF, SSTI, command injection, XXE, deserialization sinks, path traversal, and how to prove each one locally without touching production.

</details>

<details>
<summary><b>🔌 API & business logic</b></summary>

Mass assignment, rate-limit and quota bypass, race conditions, price/amount manipulation, workflow skipping, and logic bugs no scanner will ever find.

</details>

<details>
<summary><b>⛓️ Crypto, web3 & smart contracts</b></summary>

Accounting and rounding bugs, oracle misuse, access control on-chain, signature replay, vault/share math, and proving impact on a local fork — never on mainnet.

</details>

<details>
<summary><b>📦 Archives, SDKs & supply chain</b></summary>

Zip/tar extraction traversal, unsafe deserialization in SDKs, amount-conversion corruption, dependency confusion, and installer/uninstaller privilege bugs.

</details>

<details>
<summary><b>🔗 Chaining</b></summary>

How two "low" bugs become one medium: info leak + IDOR, open redirect + OAuth, SSRF + cloud metadata patterns, and when a chain is real versus wishful thinking.

</details>

<details>
<summary><b>🚫 Classes that usually pay $0</b></summary>

Missing headers alone, report-only CSP, self-XSS, trivial info disclosure, hardening-only notes, and other findings that eat your credits and your weekend. The skill names them so you can skip them in minute one.

</details>

---

## 🏟️ Platforms covered

| Platform | What's in the skill |
|---|---|
| **HackerOne** | Scope reading, signal, identity verification, report structure, triage expectations |
| **Bugcrowd** | Priority (P1–P5) thinking, duplicate handling, private-report reality |
| **YesWeHack** | Credit economy — recheck hard before you spend a single credit |
| **Immunefi** | Submission-fee traps, severity math, when to walk away |
| **Direct email** | Indie programs with a `security@` inbox: how to write so a human replies |
| **Other routes** | GitHub-hosted programs, aggregators, social announcements, search patterns |

---

## 💬 Example prompts

Copy, paste, adapt:

```text
Use the bounty skill. Find open bug bounty programs with free submission
and cash or token rewards. Skip credit-only programs. Give me a shortlist
with scope, reward range, and why each one is worth hunting.
```

```text
Use the bounty skill to hunt this target. Read the scope first, do recon,
check disclosed reports for duplicates, then look for Medium–High impact
bugs. Prove anything you find with code evidence and a local PoC.
```

```text
Recheck this finding intensively. Try to kill it: scope, eligibility,
duplicate risk, by-design behavior, prerequisites. Give me an honest
confidence percentage and a realistic payout range.
```

```text
Write the report for this finding. Human-like, short, exact file and line,
PoC and output included, impact explained in plain words.
```

```text
Recap before submit: candidate bug / unproven / no bug, with bug type,
confidence %, and realistic reward for each item.
```

---

## 🧾 The proof gate (the heart of the skill)

Nothing gets submitted on a hunch. Every candidate must pass **all three**:

```text
✅  Code evidence    exact file:line in the in-scope asset
✅  Local PoC        runnable proof with real output
✅  Clean control    the same test on fixed/expected behavior passes clean
```

Missing one? It's **"unproven"** — held, not sent. That one rule prevents most duplicates, most informative closures, and most lost credits.

---

## 🪤 Error database — traps that already cost money

| Trap | Lesson |
|---|---|
| Bug valid, asset **out of scope** | Check the in-scope asset list *before* recommending submit |
| Header/CSP finding, confidence collapses on recheck | Generic hardening starts at low confidence, always |
| Reply bundle too long for the platform limit | Split per finding, under the character limit, from draft one |
| Valid bug, **private duplicate** | Public duplicate checks can't see private reports — price that risk in |
| Program quietly closed / platform shutting down | Verify the program is still open right before submitting |
| Scope temporarily suspended for a component | Read policy notices, not just the scope table |
| Submission fee bigger than the likely reward | Do the math first; walking away is a valid hunt result |

---

## 📁 Repository layout

```text
Bounty-Skill/
├── bounty-skill/
│   └── SKILL.md      ← the complete skill (1,143 lines, v2.1.0)
├── README.md         ← you are here
└── LICENSE           ← MIT
```

---

## ❓ FAQ

<details>
<summary><b>Is this a scanner or an exploit tool?</b></summary>

No. It's a workflow skill — a `SKILL.md` file that teaches an AI agent *how to hunt*: program selection, recon, duplicate research, proof, recheck, and reporting. It contains no exploit code for live targets.

</details>

<details>
<summary><b>Does it test live systems or mainnet?</b></summary>

No. The workflow is local-first: read code, prove with a local PoC or fork, and only submit a report. Live exploitation and mainnet testing are explicitly out of bounds in the skill's hard rules.

</details>

<details>
<summary><b>Which agents can use it?</b></summary>

Any agent that loads `SKILL.md` skill folders — Claude Code, Hermes, OpenAI/Codex-style agents, and others. It's one Markdown file with standard frontmatter (`name`, `description`, `version`, `author`, `license`).

</details>

<details>
<summary><b>Why "free submission, cash/token only"?</b></summary>

Because paying a fee or stake to submit, or hunting programs that only offer a name in an advisory, is how hunters go broke slowly. The gate is opinionated on purpose — edit the skill if your strategy differs.

</details>

<details>
<summary><b>Can I edit it for my own workflow?</b></summary>

Yes — MIT license. Fork it, change the gates, add your own error database entries. Your $0 lessons are the most valuable part; write them down.

</details>

<details>
<summary><b>What does "confidence %" mean?</b></summary>

An honest estimate that a finding is accepted *and* paid, after recheck: scope, eligibility, duplicate risk (including private duplicates), prerequisites, and by-design risk all priced in. A falling confidence on recheck is reported falling — that's the system working.

</details>

---


## 🆕 What's new in v2.1.0

Eight companion skills joined the library (3,822 custom skills total):
`scope-analysis`, `program-selection`, `duplicate-triage`, `dupcheck`,
`origin-ip-discovery`, `ssl-pinning-bypass`, `deep-link-and-ipc-abuse`,
and `chain-hunter`. Stage 16B folds their methods into this skill in
brief original form: scope tables before recon, program scoring before
committing time, a duplicate check right before submit, passive origin
IP discovery, mobile pinning/deep-link surface, and exploit chaining.

---

## ⚠️ Disclaimer

This skill is for **authorized security research only**: programs that invite testing, within their published scope and rules. Always read and follow each program's policy. Nothing here promises that a finding will be accepted or paid — triage decisions belong to the program. You are responsible for how you use this workflow.

---

## 📜 License

[MIT](LICENSE) © ipongjkbase — use it, fork it, make it yours.

<div align="center">

**⭐ If this skill saves you one duplicate submission, it already paid for itself.**

Made with real hunt notes, real duplicates, and real lessons.

</div>
