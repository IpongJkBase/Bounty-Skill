<div align="center">

# 📖 My Kisah Bounty Skill

**One complete bug bounty workflow — from picking a program to writing the report.**

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Skill](https://img.shields.io/badge/type-agent%20skill-orange)

Works with Claude, Hermes, OpenAI agents, and any agent that reads `SKILL.md` files.

</div>

---

## ✨ What is this?

A single, complete skill file (1,000+ lines) that teaches your AI agent how to hunt bug bounties the careful way:

```
🔍 Pick program → 🛡️ Scope gate → 🗺️ Recon → 📚 Duplicate check
      → 🎯 Hunt → 🧪 Prove with PoC → 🔁 Recheck → ✍️ Report
```

## 🚀 Quick start (1 minute)

### Option A — Download the ZIP

Grab `my-kisah-bounty-skill.zip` from the [Releases](https://github.com/IpongJkBase/Bounty-Skill/releases) page, unzip it, and drop the folder into your agent's skills directory.

### Option B — Clone

```bash
git clone https://github.com/IpongJkBase/Bounty-Skill.git
```

Then copy the skill folder to your agent:

| Agent | Copy to |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Hermes | `~/.hermes/skills/` |
| OpenAI / other agents | your agent's skills directory |

```bash
cp -r Bounty-Skill/skills/my-kisah-bounty-skill ~/.claude/skills/
```

### Option C — Single file

```bash
mkdir -p ~/.claude/skills/my-kisah-bounty-skill
curl -o ~/.claude/skills/my-kisah-bounty-skill/SKILL.md \
  https://raw.githubusercontent.com/IpongJkBase/Bounty-Skill/main/skills/my-kisah-bounty-skill/SKILL.md
```

Restart or reload your agent, then try:

> "Use the my-kisah-bounty-skill to hunt a Medium–High bug. Recap first before submitting anything."

To remove it, just delete the `my-kisah-bounty-skill` folder.

## 🧭 What's inside

| Stage | What it covers |
|---|---|
| Program discovery | Indie email programs, GitHub-hosted bounties, platforms, aggregators |
| Eligibility gate | Free submission only, scope and policy reading before any hunting |
| Recon | Pin the version, map the surface, code-first checks |
| Duplicate research | Check disclosed reports before hunting a class |
| Vulnerability classes | Auth, access control, web classics, injection, API, crypto/web3, supply chain, chaining |
| Proof gate | Code evidence `file:line` + local PoC + clean control |
| Recheck | Intensive recheck with an honest confidence % |
| Reporting | Human-like report, email, bundle, and follow-up templates |
| Platforms | HackerOne, Bugcrowd, YesWeHack, Immunefi, direct email |
| Error database | Common traps: out-of-scope assets, weak header findings, private duplicates, reply limits |

## 📏 Core rules

- Prove it twice: exact code evidence **and** a working local PoC.
- Recheck hard before submitting — scope, eligibility, duplicate risk, cost.
- Local / fork testing only. No live exploitation, no mainnet testing.
- Honest confidence %, honest severity. No inflated claims.

## 📁 Layout

```
Bounty-Skill/
├── skills/
│   └── my-kisah-bounty-skill/
│       └── SKILL.md
├── README.md
└── LICENSE
```

## ⚠️ Disclaimer

For authorized security research only. Always follow each program's scope and rules. This skill is a workflow guide — it does not guarantee any finding will be accepted.

## 📄 License

MIT — see [LICENSE](LICENSE).
