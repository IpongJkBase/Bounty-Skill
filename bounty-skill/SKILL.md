---
name: bounty-skill
description: Original complete bug bounty workflow by ipongjkbase — free-submission cash/token programs only, scope and eligibility gate, recon, HexBrain duplicate research, every major vulnerability class in detail, code-evidence plus local PoC proof gate, PoC writing, intensive recheck with confidence scoring, human-like report templates, platform notes for HackerOne Bugcrowd YesWeHack Immunefi and email, submission tracking, and recap-before-submit. Use when hunting, validating, rechecking, or reporting a bug bounty finding.
version: 2.1.0
author: ipongjkbase
license: MIT
---

# Bounty Skill

One workflow, start to payout: pick a program that can actually pay, prove
the bug twice, recheck it until it survives your own attacks, then report
it like a human. Distilled from hundreds of local bug-bounty and security
skills plus real hunt outcomes — paid, duplicate, rejected, and held — into
one original method. Nothing here is copied text; the structure is the
lesson, and the error database at the end is paid for in real $0 results.

This complete edition covers, in order:

1. Hard rules that never bend
2. Program discovery — where paying programs actually hide
3. Eligibility and cost gate
4. Scope and policy reading
5. Recon, lightweight and policy-safe
6. Duplicate research with HexBrain, before hunting a class
7. Vulnerability classes in detail, category by category
8. Proof gate — code evidence plus PoC plus control
9. Writing the PoC so triage can rerun it in minutes
10. Intensive recheck and confidence scoring
11. Recap before submit, then the report itself
12. Report templates (email, platform, bundle, follow-up)
13. Platform notes: HackerOne, Bugcrowd, YesWeHack, Immunefi, email, others
14. Submission waves and tracking
15. After submission: triage replies, duplicates, appeals, payout
16. Writeup techniques checklist
17. Error database — check before similar work
18. Additions in v2.1.0 — scope analysis, program selection,
    duplicate check, origin IP, mobile pinning/deep links, chaining
19. Output discipline

## The one rule

> **No code evidence + no PoC = no report.**
> A candidate needs BOTH exact `file:line` evidence AND a runnable
> local/fork PoC with captured output and a clean control case.
> Anything missing one leg is "unproven" and is never submitted.

Code alone can be dead code, guarded elsewhere, or by-design. A PoC alone,
without a code location, cannot be fixed or verified by the vendor. Both
legs together are what separate a paid report from a speculative one.

## Hard rules (never break)

1. **Free submission only.** Skip any program with a submission fee, paid
   credits, required stake/deposit, or a paid plan needed to report.
   Internal platform points that cost no money are acceptable, but spend
   them like they are scarce: recheck repeatedly before burning one,
   because a wasted credit is a wasted future submission.
2. **Cash or token reward only.** Credit-only programs (Hall of Fame,
   advisory name, CVE credit, recognition) are skipped, never hunted.
   Testnet coins worth roughly $0 are not a reward. Tokens must have a
   real market or a credible path to one.
3. **Medium–High severity target.** Discard valid Lows; they consume the
   same hours and the same submission slots for near-zero payout.
   Exception: a program that explicitly pays goodwill for unique
   hardening, and only when the user orders that submission.
4. **No live/mainnet testing.** Local code review, local builds, forks,
   and official testnets only. Never exploit production, drain funds,
   touch other users' data, prove XSS on a live service, or "test-break"
   anything. If impact can only be shown live, show it locally and say so.
5. **Scope before everything.** Verify the exact asset is in scope before
   recommending submission — a valid bug on an out-of-scope asset pays $0
   no matter how good the PoC is. Check temporary scope suspensions and
   policy category exclusions too, not just code validity.
6. **Recap before submit.** Before any report is sent, present:
   `Candidate found / Unproven / No bug`, with bug type, reward range,
   and confidence %. The user picks what gets submitted. Full delegation
   of strategy does not remove this checkpoint unless explicitly changed.
7. **Report includes the PoC itself** — code/steps plus output, inside the
   report, not a promise to send it later when asked.
8. **Secrets stay secret.** If you find exposed keys, env files, heapdumps,
   session stores, or database dumps: stop, do not download or read the
   contents, redact anything already seen, and report only the exposure
   fact (URL, status code, response size versus a random fallback path).
9. **Own accounts only.** No fake accounts, no fake KYC data, no stolen
   credentials, no other people's data. Test accounts are yours, in your
   name, with empty balances unless the program says otherwise.
10. **Honest method, always.** State truthfully how the bug was found:
    local code review, local/fork PoC, official testnet. Never claim live
    testing that did not happen, and never hide testing that did.
11. **Never promise validity or reward.** Odds, ranges, and risks only.
    A finding is "candidate" until triage accepts it and "paid" only
    when the balance actually moved.
12. **Batch actions, fewest confirmations.** One big commit, one bundled
    approval, one recap — never per-file or per-item loops that flood
    the user with cards.

## Stage 1 — Program discovery

Where paying programs hide, in rough order of yield for a solo hunter:

### 1.1 Direct-email indie programs

Small SaaS, crypto startups, WordPress plugin vendors, developer tools with
a `/security` page or a `security@` address. Few participants, fast
replies, rewards from a few dollars to thousands. The quieter the program,
the lower the private-duplicate risk — but verify the mailbox is alive
(MX records) and the program page is current before investing hours.

### 1.2 GitHub-hosted bounty programs

Projects that keep a `bounties` repository, a `SECURITY.md` with reward
tiers, or a security policy file naming a submission route. Open-source
code means local review is possible, which fits the proof gate perfectly.
Check recent commits: an active project patches and pays; a dead project
does neither.

### 1.3 Platforms

HackerOne, Bugcrowd, YesWeHack, Immunefi, Patchstack, HackenProof, and
similar. Each platform has its own economics: credits, reputation,
signal, submission fees, KYC timing. Read the platform rules before
hunting on it, not after finding a bug you cannot afford to submit.
Detailed notes per platform are in Stage 13.

### 1.4 Aggregators and lists

Bug-bounty listing sites index programs by reward, scope type, and route.
Useful for discovery, dangerous for decisions: aggregator data goes stale,
programs pause, rewards change. Always verify on the official page.

### 1.5 Social announcements

New programs and audit competitions are often announced on X first,
sometimes with whitelist or early-registration windows before launch.
Registering early is cheap; hunting before scope is published is not.
Check: is registration free, is reward cash/token, when does it go live,
and is AI-assisted work allowed?

### 1.6 Search patterns that work

- `bug bounty security@ reward`
- `"responsible disclosure" "reward" <niche>`
- `site:github.com bounties security`
- `<product> security.txt`
- `<vendor> "bug bounty program"`
- `<chain> "audit competition" registration`

### 1.7 Target selection heuristics

Prefer: small or quiet scope, few participants, open-source code you can
read locally, recent commits, clear reward table, direct route, money-
moving or account-holding features. Hunt small and large targets alike —
the gate decides, not size — but price competition into confidence:
a famous hardened target has near-zero odds without a specific angle,
while a quiet program with fresh code is where solo hunters get paid.

Avoid: programs that are credit-only, fee-gated, paused, expired,
"coming soon" with no date, or whose scope is only hosted production
with no code and no testnet, when your method is local proof.

## Stage 2 — Eligibility and cost gate

Check every box before spending an hour. One failure = skip the target,
record why, and move on. The next target is worth more than a dead one.

- [ ] **Live today** on the official page: not expired, paused,
      deprecated, closed, or "coming soon". Verify platform status
      immediately before submission too — platforms close without notice,
      and a perfect report to a closed platform pays $0.
- [ ] **Free submission**: no fee, no deposit, no stake, no paid plan,
      no purchased credits. Internal points earned free are acceptable
      but scarce; know your balance before hunting for that platform.
- [ ] **Cash/token reward** with a published table. Recognition-only,
      Hall of Fame, advisory credit, and worthless testnet coins fail.
- [ ] **In-scope assets fit the method**: code reviewable locally, a
      forkable contract, or an official testnet. Hosted-only scope that
      demands live testing does not fit the no-live-testing rule.
- [ ] **Exact asset in scope**: the specific repo, domain, contract, or
      app you will report is named in the in-scope list — not merely
      related to the project. Related-but-unlisted assets are the most
      expensive scope mistake.
- [ ] **Exclusions read**: known issues, out-of-scope classes (missing
      headers alone, self-XSS, clickjacking on non-sensitive pages,
      generic rate-limiting, theoretical issues), category exclusions
      such as restricted-content disclosure, and temporary suspensions
      of whole asset classes.
- [ ] **AI/automation rules read**: some programs ban AI-assisted
      reports, some accept them only at High/Critical with a working
      PoC, some cap severity for automated findings. Obey the bar
      exactly; false positives can mean a permanent ban.
- [ ] **Submission limits known**: reports per day or per wallet, reply
      character limits, one-finding-per-report versus bundles, cooldowns.
      Split drafts to fit limits from the first draft, not after a
      rejection or a truncated reply.
- [ ] **Account requirements known**: email only, SMS, credit card,
      KYC before submission versus KYC at payout. KYC is allowed when
      submission is free; the user performs KYC personally.
- [ ] **Route works**: security email MX active, or platform form loads
      and accepts the account you actually have.
- [ ] **Payout fits**: chain-matched wallet ready, payout method you can
      actually receive. A reward you cannot receive is not a reward.
      One payout wallet per report, matched to the program's chain.
- [ ] **Duplicate pre-check**: changelog, issues, advisories, known-issue
      lists, and disclosed reports searched for your bug class.

Write the gate result at the top of the target notes. If the gate fails,
the notes say why in one line, so the same dead target is never re-hunted
by accident months later.

## Stage 3 — Scope and policy reading

Read the whole policy, not the summary. Extract and note:

- Exact in-scope assets: domains, repos, contracts, app IDs, versions —
  and what is explicitly out, including lookalike assets.
- Severity definitions and reward per tier: their table, not generic
  CVSS. A Medium in their table pays Medium money even in a program
  whose headline says six figures.
- PoC requirements: required or optional, local/fork only or testnet
  allowed, video/screenshot expectations, runnable-code expectations.
- Disclosure rules: embargo period, public disclosure allowed or not,
  safe-harbor wording, credit naming.
- Response-time promises and the follow-up window if they go silent.
- Duplicate policy: first reporter wins, how duplicates are marked,
  whether duplicate points or partial credit exist.
- Rate limits, reply length limits, bundle rules, resubmission rules.
- Known issues and accepted risks: anything listed there is $0 by
  definition, however valid.

Pin the code version under review: repo URL, commit hash, release tag,
deployed version. A bug in an old version that is already fixed is a
duplicate, not a finding. A bug in a newer unreleased branch may be
out of scope. The pinned version goes in the report.

## Stage 4 — Recon

Lightweight, policy-safe observation only. Rate-limit yourself; a few
careful requests beat a scanner flood, and recon observations are leads,
never evidence.

### 4.1 Pin and map

- Pin the target version as above; note deployed-versus-repo drift.
- Map the attack surface: entry points, auth boundaries, roles,
  money-moving functions, file handling, parsers, callbacks and
  webhooks, admin surfaces, background jobs, third-party integrations.
- Note crown-jewel assets first: funds, accounts, private data,
  signing keys, admin control. Hunt where impact lives.
- Read recent commits and changelogs: fresh code and incomplete patches
  are where bugs cluster. A fix commit often points at the sibling
  handler that did not get fixed.

### 4.2 Public-surface checks

1. **Security headers** — framing protection and CSP on key pages, checked
   more than once because headers differ per route and CDN edge. Missing
   framing protection alone is weak; it matters only with a sensitive
   clickjackable action and no other defense. Generic header/CSP findings
   start at low confidence by default: staged rollouts make them
   by-design more often than bugs.
2. **CORS** — does the API reflect arbitrary `Origin` values, and does it
   also send credentials allowed? Reflection plus credentials on
   authenticated endpoints is the dangerous combination; a wildcard on
   public data usually is not.
3. **Open redirect** — login, logout, and return-url parameters that
   bounce to an attacker domain. Impact rises when chained with OAuth
   or token leakage.
4. **Exposed files** — request the classic paths and one random nonsense
   path; compare status and size. Same size as the random fallback means
   a generic error page. Different means stop: do not download or read
   contents; report the exposure fact only.
5. **security.txt** — the official contact and policy link. Its absence
   plus no contact page usually means no program.
6. **MX check** — confirm the security mailbox domain receives mail
   before writing a report to it.
7. **Public bundles** — shipped JavaScript for hardcoded keys, service
   tokens, internal endpoints, debug flags. A publishable anon key is
   usually fine; a service or secret key in client code is a finding.
   Redact values in notes; never test a leaked key live.
8. **Platform forms** — open the submission form once before hunting, so
   evidence is collected in the shape the form demands.

### 4.3 Code-first recon

- Grep for danger patterns per class (Stage 7), then read surrounding
  code by hand. Scanner output is a lead, never evidence.
- Compare sibling handlers: the one handler that forgot the check its
  siblings have is the classic bug shape in plugins, APIs, and CLIs.
- Follow the money and the identity: every function that moves funds,
  changes balances, links accounts, resets credentials, or grants roles
  gets read end to end.
- Note trust boundaries: user input, webhook payloads, imported files,
  archive entries, RPC responses, oracle values, model output. Bugs live
  where untrusted data crosses into trusted code without validation.

## Stage 5 — Duplicate research (HexBrain)

Research comes after recon and BEFORE vulnerability-class review, never
at the bottom of the workflow. Hunting a class that was disclosed last
month on the same program is the fastest way to earn a duplicate.

HexBrain maps disclosed HackerOne reports by vulnerability class, weakness,
and program, with full write-ups, playbooks, bypasses, and payloads.

- Hosted: https://hexbrainai.com (API key from the account page)
- Local: `~/workspace/hexbrainai`, dev server on port 3210,
  REST under `/api/v1/<tool>`, MCP under `/api/mcp`
- Tools include: class listing, report search, report fetch, test
  planning, attack-surface mapping, CVE lookup, bypass search, payload
  search, testing playbooks, and program history.

Use it to answer, before hunting:

- Was this bug class already reported on this program? Same root cause?
- What does this program actually pay for, and at what severity?
- Which classes are rarely reported here — where is the open ground?
- What bypasses and payload variants do disclosed reports use?

Rules: research only. Learn technique from writeups; never copy another
researcher's report, and never resubmit a disclosed bug as new. Public
duplicate checks cannot eliminate private-duplicate risk — technically
valid reports still close as duplicates of private earlier reports.
Price that risk into confidence instead of pretending it is zero.

Also check, outside HexBrain: project changelog, GitHub issues and
advisories, CVE databases, known-issue pages, and recent fix commits
touching the same code you are about to report.

## Stage 6 — Vulnerability classes in detail

Impactful classes only; skip trivial XSS, info disclosure, and self-XSS.
For each lead, name the attacker, the prerequisite, and the concrete
impact before writing any PoC. If you cannot name all three, it is not
a candidate yet. Work the classes that fit the target's stack, and skip
classes the policy excludes.

### 6.1 Account takeover and authentication

- **Account takeover paths** — any route ending with attacker control of
  a victim account: reset-token leaks or predictability, email change
  without re-authentication, session fixation, OAuth account linking
  without proof of ownership of both sides.
- **OAuth state not bound to session/user** — login CSRF and
  account-linking CSRF: the callback trusts `state` presence without
  tying it to the initiating session, so an attacker completes a flow
  in the victim's browser or links the attacker's identity to the
  victim's account. Prove with code: where state is generated, stored,
  and (not) compared.
- **Auth bypass by missing middleware** — endpoints missing the auth
  check their siblings have. Compare route tables; find the one handler
  that forgot. Also: auth checked on the page but not the API behind it.
- **Broken auth by simple fuzzing** — auth endpoints that accept
  malformed, empty, type-confused, or duplicated parameters and fail
  open. Fuzz locally against the handler logic, never production.
- **OTP lifecycle flaws** — codes that never expire, survive reuse,
  remain valid after password change, leak in responses or logs, or
  can be raced; OTP step skippable by calling the next endpoint
  directly; rate limits counted per session instead of per account.
- **Password reset flaws** — tokens reusable, non-expiring, generated
  with weak randomness, leaked via Referer or logs, or reset links
  poisonable through the Host header.
- **MFA bypass** — MFA enforced at login but not on sensitive actions,
  low-entropy backup codes, remember-device cookies that never rotate,
  MFA enrollment removable without the second factor.
- **OAuth protocol flaws** — missing or unvalidated `state`, wildcard
  redirect URIs, code reuse, PKCE absent on public clients, token
  leakage through open redirects, scope filtering done client-side
  while the server accepts any scope.
- **SAML flaws** — signature wrapping, unsigned assertions accepted,
  NameID confusion between tenants, comment injection in NameID.
- **Session flaws** — tokens in local storage beside an XSS sink, no
  rotation after login or password change, sessions surviving logout
  server-side, concurrent-session controls absent where promised.
- **JWT flaws** — `alg=none`, weak HMAC secrets, `kid` traversal or
  injection, RS256-to-HS256 confusion, missing expiry/audience/issuer
  validation, tokens accepted across environments or tenants.
- **Captcha fail-open** — verification that passes on error or timeout,
  token reuse across forms, client-side-only checks, missing hostname
  or action binding.
- **Brute-force surface** — login/OTP endpoints without rate limiting
  or lockout, especially short OTPs with long validity. Prove from
  code (no limiter in the handler chain), not by hammering production.

### 6.2 Access control and authorization

- **IDOR** — object IDs in URLs or bodies without ownership checks;
  the handler loads by ID and never compares to the session user.
  Client-sent `owner_id`/`user_id` believed by the server is the
  classic shape.
- **Privilege escalation** — low-role users reaching admin functions,
  role fields mass-assignable at signup or profile update, invitation
  flows that let the invitee choose their own role.
- **Missing function-level authorization** — UI hides the button, API
  does not check. Always test the API the UI calls, in code.
- **Restricted content via API** — content locked in the web UI but
  returned in full by REST/GraphQL/mobile endpoints. Check policy
  category exclusions first: some platforms exclude this class.
- **Tenant isolation failures** — cross-tenant reads or writes through
  shared caches, predictable IDs, search indexes, or export jobs.
- **Guest and anonymous access** — guest-user permissions reaching
  files, records, or GraphQL fields meant for members; anonymous
  endpoints that were only ever tested while logged in.

### 6.3 Web application classics

- **XSS** — stored beats reflected beats DOM. Trace source to sink:
  raw HTML insertion APIs, framework escape hatches, template safe
  filters. Prove the payload survives sanitization in a local render.
  Event-driven DOM XSS hides in hash-change handlers, message
  listeners, and iframe triggers — read the listeners, not just forms.
- **CSRF** — state-changing requests with cookie auth and no token or
  SameSite defense; verify the framework default is enabled on that
  exact route, and check GET-based state changes.
- **Clickjacking** — only with a sensitive one-click action (transfer,
  delete, authorize) and no framing protection. Otherwise hardening.
- **CORS** — credentialed reflection of arbitrary origins on private
  data; null-origin trust; regex origin checks that match attacker
  subdomains.
- **Open redirect** — chain value with OAuth and token flows; check
  protocol-relative and backslash bypasses in allowlists.
- **Host header attacks** — reset links, cache keys, and absolute URLs
  built from Host or forwarded-host headers without an allowlist.
- **Cache poisoning** — unkeyed headers or cookies reflected into
  cached responses, proven stored and served to others locally.
- **HTML injection** — user content rendered as HTML in emails, PDFs,
  invoices, admin panels; often stored XSS with a different victim.
- **Prototype pollution** — merge/extend helpers writing `__proto__`
  paths, leading to auth bypass, config overwrite, or RCE in Node.
  Prove the polluted property changes a security decision locally.

### 6.4 Injection and server-side

- **SQL/NoSQL injection** — string-built queries, ORM raw escape
  hatches, sort/order parameters (often missed), second-order flows
  where stored input reaches a query later.
- **Command injection** — shell commands with interpolated input,
  argument injection through filenames and flags, unsafe `exec`
  wrappers in CLIs and SDKs.
- **SSTI** — user input inside template strings; sandbox escapes for
  the engine in use; email and PDF templates are frequent sinks.
- **XXE** — XML parsers with external entities enabled: uploads,
  imports, SAML, SVG, office documents.
- **Path traversal / LFI** — file paths built from user input without
  normalization plus prefix check; download, template, and locale
  parameters; symlink following during extraction or serving.
- **RCE sinks** — eval, dynamic code loading, template/engine escapes,
  deserialization to code execution, plugin/theme upload execution.
- **SSRF** — server fetching user-supplied URLs: webhooks,
  import-from-URL, PDF generators, image proxies, RAG fetchers.
  Judge allowlist quality in code: DNS rebinding, redirect following,
  decimal/octal IP forms, cloud metadata reachability. Prove locally;
  do not probe their cloud.
- **Deserialization** — unsafe unserialize/pickle/YAML load on
  attacker-controlled bytes; signed-but-unverified payloads; session
  data deserialized from cookies.
- **HTTP request smuggling** — front/back-end disagreement on length
  headers, only where the architecture makes it plausible.
- **File upload** — extension/MIME checks, web-accessible storage,
  SVG script content, image-parser bugs, archive extraction chains.
- **Source and secret exposure** — version-control directories, backup
  files, source maps with secrets, directory listing. Report exposure;
  never exfiltrate contents.
- **Subdomain takeover** — dangling DNS pointing at unclaimed services.
  Verify from DNS and provider fingerprints; do not claim the
  subdomain unless policy invites it.

### 6.5 API and business logic

- **API misconfiguration** — verbose errors, debug endpoints in
  production, GraphQL introspection exposing sensitive schema, mass
  assignment of privileged fields.
- **Shadow and deprecated APIs** — old versions missing the auth or
  validation added later; mobile endpoints the web UI never calls;
  internal APIs reachable without the gateway checks.
- **GraphQL** — field-level authorization gaps, batching to bypass
  rate limits, nested-query denial of service, mutations missing
  ownership checks, guest access to member fields.
- **gRPC and WebSocket** — missing per-method auth, absent origin
  checks on socket upgrade, handlers trusting client-sent user IDs,
  cross-site WebSocket hijacking where cookies authenticate.
- **Amount and price corruption** — conversion functions that silently
  corrupt values: leading-dot decimals becoming zero, rounding
  producing invalid characters, decimal-place mismatches between
  display and settlement, currency confusion. Money math bugs are
  Medium–High when they misstate what users send or receive.
- **Payment verification gaps** — order ID, amount, or currency not
  compared with the stored order; one payment replayed across many
  orders; webhook signatures verified against the wrong secret or
  not at all; success callbacks trusted without server confirmation.
- **Limit and cooling-off bypass** — daily limits, withdrawal delays,
  and lock periods bypassed through alternate assets, wrapped tokens,
  queued changes that apply after state moved, or re-registration.
  Queued loosening changes that still apply during a later-extended
  lock are a proven shape: the apply step checks only the ready time,
  not the current lock.
- **Race conditions** — check-then-act without locks or transactions:
  double spend, double claim, parallel limit bypass. Prove with a
  local harness against the code logic, not by racing production.
- **Coupon, referral, and reward logic** — stacking, self-referral,
  client-chosen free-plan fields, reward claims without the qualifying
  action, referral attribution overwrite.
- **Rate limiting** — report only where policy accepts it and impact
  is concrete: OTP, coupon, payout, claim endpoints. Generic
  "no rate limit" is usually noise and often excluded.

### 6.6 Crypto, web3, and smart contracts

- **Access control** — privileged functions missing role checks,
  initializer callable twice, proxy admin confusion, unprotected
  upgrade paths, pre-initialization of another user's account or vault
  to block or hijack setup.
- **Re-initialization drains** — initialize functions that reset owner
  or accounting on an already-funded contract, escrow, or trust.
- **Accounting math** — wrong formulas, rounding favoring the attacker,
  decimal mismatches, fee-on-transfer and rebasing token assumptions,
  residual-balance sweeps that take funds belonging to the pool,
  share-price manipulation through donation.
- **Oracle edge values** — spot price from a manipulable pool, stale
  price without heartbeat checks, zero or negative prices converted
  to zero and locking funds, single-source liquidation pricing.
  Price the precondition honestly: if the feed cannot realistically
  print the edge value and an admin can rescue, confidence is low.
- **Reentrancy** — state updated after external calls; cross-function
  and read-only reentrancy through view functions other protocols
  trust; callback hooks on token receipt.
- **Signature flaws** — missing nonce, chain ID, or domain binding so
  signatures replay across chains or contexts; zero-address recovery
  accepted; malleable signatures; auditor or admin parameters that
  stay stale after rotation; verification that does not pin the
  expected chain or anchor.
- **Energy/gas undercharge** — metering that counts encoded words
  instead of actual work, aliased or overlapping ABI offsets making
  one signature validate many times for a fraction of the price.
  Resource-amplification bugs need honest severity: bounded impact
  is Low–Medium, not critical denial of service.
- **MEV and ordering** — only where the protocol promises protection
  it does not deliver; generic sandwiching is usually out of scope.
- **Wallet, SDK, and frontend** — signing requests that misrepresent
  what is signed, RPC URL injection, seed or key handling in client
  code, address-format confusion, short-address directory records
  that resolve to the wrong recipient, supply-chain of wallet
  libraries, swap/bridge checks bypassed by closed accounts or
  replaced delegates.
- **Extension and dApp surface** — preview screens that hide dangerous
  authority changes, lock that does not lock other windows, watcher
  or tenure clocks resettable forever, daily-limit checks that read
  a different asset than the one moving.

### 6.7 Archives, SDKs, supply chain, and platforms

- **Archive extraction (Zip Slip and friends)** — extraction without
  entry-name validation; parent-directory entries, absolute paths,
  and symlinks writing outside the destination. Impact is real when
  archives come from third parties and extraction runs with the
  victim's privileges. Also check size caps that only apply when a
  length header exists, and decompression bombs where policy allows.
- **Dev servers and local tools** — tunnel, preview, or custom-UI
  servers binding all interfaces without authentication, letting the
  local network read files or proxy the dev server. Check the bind
  address in code and prove reachability locally.
- **Unauthenticated agent/MCP servers** — tool endpoints reachable
  without auth, tool descriptions that smuggle instructions, RAG
  poisoning chained into SSRF or tool calls, model output flowing
  unsanitized into HTML, SQL, or shell.
- **SDK verification bugs** — signature or webhook verification that
  fails open, timing-unsafe comparisons, secret keys logged or sent
  to analytics, downgrade to plain HTTP through attacker-influenced
  config, TLS verification disabled in importers and examples that
  users copy into production.
- **Supply chain** — CI workflows running untrusted pull-request code
  with secrets, unpinned actions, dependency confusion on internal
  package names, install scripts fetching remote code, release
  artifacts that do not match the tagged source.
- **WordPress plugins and themes** — AJAX handlers missing capability
  and nonce checks, REST routes with weak permission callbacks,
  settings import trusting keys or hosts, stored XSS via shortcode
  attributes, deserialization sinks reachable by subscribers.
  Compare sibling handlers; check the current version, because patch
  waves close whole classes at once.
- **Mobile apps and SDKs** — secrets shipped in the binary (a key in
  a million phones is public), WebView bridges exposed to arbitrary
  origins, deep links triggering sensitive actions, insecure token
  storage, certificate pinning absent where promised.
- **Desktop and CLI tools** — local privilege escalation through
  uninstallers, updaters, helper services, writable install paths,
  symlink following in cleanup scripts, argument injection from
  crafted filenames or URLs.
- **Document-driven abuse** — one document, spreadsheet, or template
  creating, deleting, or exfiltrating cloud data through macros,
  external references, or import features.

### 6.8 Chaining

Two Lows that chain into account takeover or fund loss outrank one
isolated Medium. Always ask "what does this unlock?" — open redirect
plus OAuth, XSS plus token storage, SSRF plus metadata, IDOR plus
export, info leak plus reset flow. Report the chain as one finding
with the final impact, and show each link in the PoC. Severity is
judged on the end state, not the weakest link.

### 6.9 Classes that usually pay $0

Missing headers alone, generic CSP weakness, self-XSS, clickjacking
without a sensitive action, rate-limiting in the abstract, verbose
errors without data, theoretical issues needing impossible
preconditions, bugs in dead products with no users and no funds.
Hunt them only inside an explicit goodwill-hardening program, on
user order, with low confidence stated up front.

## Stage 7 — Proof gate

A candidate passes only with all five:

1. **Code evidence** — exact `file:line` in the pinned, in-scope
   version, with the flawed logic quoted and explained in one or two
   sentences. Name the sibling handler that does it correctly when
   one exists; contrast convinces triage faster than assertion.
2. **PoC** — runnable locally, on a fork, or on an official testnet;
   deterministic; captured output showing the vulnerable behavior.
3. **Control case** — same setup with the trigger removed, or the
   check enabled, behaving safely. The control proves the bug, not
   the environment, caused the result.
4. **Attacker path** — who attacks, what they need (no account, free
   account, low-privilege role), what they gain, how repeatable it
   is. If the path needs the victim's own data, a compromised server,
   or a prior critical bug, say so; that usually kills eligibility.
5. **Falsification attempt** — actively try to kill the finding
   (Stage 9). A candidate that survives your own attack survives
   triage far more often.

Verdicts, used consistently in recaps and tracking:

- **Candidate found** — gate passed; eligible for recap and submission.
- **Unproven** — interesting, missing a leg; held, never sent as proven.
- **No bug** — clean, excluded, known, or by-design; recorded, $0.

## Stage 8 — Writing the PoC

- **Local/fork/testnet only.** Mirror the vulnerable logic in minimal
  code, run the project's own test harness, fork the chain, or use
  the official testnet with your own test accounts. Never exploit
  the live service to prove impact.
- **Minimal and readable.** Smallest script that shows the impact:
  setup, trigger, assertion of the bad outcome. A triager should
  understand it in one read and rerun it in minutes.
- **Faithful mirror rule.** When mirroring logic instead of running
  the original, diff the mirror against the original word for word
  and state that honestly in the report. If the toolchain to run the
  original is unavailable, say so; do not pretend otherwise.
- **Include the control** in the same script or beside it: vulnerable
  path succeeds, guarded path fails, both outputs captured.
- **Capture output verbatim**: command, versions, commit, result.
  Save as text beside the report notes for the target.
- **Deterministic.** No timing luck, no network dependence, no
  randomness without a fixed seed. Rerun at least twice before recap.
- **No secrets, no real data.** Dummy keys, local addresses, test
  accounts, empty balances. Redact anything sensitive that appears.
- **Name files clearly**: `poc_<bug>.<ext>`, `poc-output.txt`, kept
  with the report so follow-up questions are answered from files,
  not memory.
- **State the method truthfully** in the report: local code review
  and local/fork PoC, no live testing — only when true.

PoC shapes by class, briefly: unit test against the handler for auth
and IDOR; fork test with balance assertions for contract accounting;
standalone mirror with input/output table for conversion bugs;
extraction into a temp directory for archive traversal; bind-address
plus local request for dev-server exposure; state-machine script for
lock, limit, and queue logic.

## Stage 9 — Intensive recheck and confidence %

Before recommending submission, attack your own finding. Rechecking is
not ceremony; it is where scope misses, by-design behavior, and
private-duplicate risk get priced in while they are still free.

- Rerun the PoC at least twice; try to make it fail with edge inputs.
- Recheck the scope asset list, exclusions, severity tier definitions,
  submission cost, rate limits, reply limits, and platform status —
  again, today, on the official page.
- Search duplicates once more: changelog, issues, advisories, CVE,
  HexBrain program history, recent fix commits in the same files.
- Ask the kill questions: Is this by-design or a staged rollout?
  Does an admin, guardian, or upgrade path rescue the impact?
  Is the precondition attacker-controlled, or does it need a feed,
  a market, or a victim behavior that may never occur? Is the
  product alive, funded, and used? Does a framework default or
  middleware check you missed already stop this?
- Verify the version: still vulnerable in the current release, still
  deployed, still in scope. A fixed-yesterday bug is a duplicate.
- Downgrade honestly when evidence weakens. A confidence drop on
  recheck is a success, not a failure — report the fall plainly,
  with the reason, before the user decides.

Confidence guide (chance accepted AND paid):

- **70%+** — in scope, proven, impactful, low duplicate risk: submit.
- **40–69%** — real bug with a named risk (duplicate, severity
  dispute, precondition): submit if free; warn before spending
  scarce platform credits.
- **20–39%** — weak or contested: only on explicit user order, or
  inside an explicit goodwill-hardening program.
- **Below 20%** — do not submit. Record as unproven and move on.

Always state together: bug type, confidence %, realistic reward from
their tier table, and the main risk in one line. Realistic means the
tier triage will actually assign, not the headline maximum.

## Stage 10 — Recap before submit

Recap first, in this shape, and let the user pick what gets sent:

```text
Candidate found
1. <Target> — <bug type>, confidence X%, realistic $A–B. Risk: <one line>.

Unproven
2. <Target> — confidence X%, held: <missing proof or failed gate>.

No bug
3. <Target> — checked clean / excluded / known, $0, not sent.
```

Honest counts always: "hunt 20" means 20 targets actually checked,
listed by name. No credible finding is a valid result; say so
plainly instead of padding the batch with weak submissions.

## Stage 11 — Report writing

Human-like, short, direct, no hype, no filler. Triage teams pay for
reproducibility, not adjectives.

Style rules:

- Title: component + flaw + impact in one line.
- One finding per report unless the program or user orders a bundle.
  Split bundles under known character limits from the first draft;
  when a daily report limit exists, split across tickets deliberately
  to use the limit, and say which findings are in which ticket.
- Quote the flawed code, name the correct sibling pattern, explain
  why existing defenses do not stop it.
- Include the PoC itself: code or steps, plus captured output, plus
  the control result.
- Truthful method line. Disclose AI assistance if the program asks
  or its rules require it.
- Signature: handle, public profile link, exactly one chain-matched
  payout wallet per report (more only on explicit user order).
- Verify before sending: subject and body non-empty, no placeholders,
  attachments present and correct, recipient and program correct,
  version pinned, wallet chain matches the program.

### 11.1 Standard report template

```text
Title: [<Severity>] <bug class> in <component> allows <impact>

Summary
<2–3 sentences: what is wrong, who can exploit it, what they gain.>

Scope asset and version
<Repo/domain/contract, commit or release, deployed version if known.>

Location
<file:line> — <quoted flawed logic>
<Correct sibling handler, if one exists, with its file:line.>

Root cause
<The missing or wrong check, and why existing defenses do not stop it.>

Proof of concept
<Steps or code. Local/fork/testnet only.>
<Command used to run it.>

PoC output
<Verbatim captured output showing the vulnerable behavior.>

Control
<Same setup with trigger removed or check enabled: safe result.>

Impact
<Concrete worst case, affected users/data/funds, required privileges,
repeatability.>

Suggested fix
<The smallest change that closes it.>

Method
Local code review and local/fork PoC only; no live testing was
performed against production systems. (Only if true.)

Reporter: <handle>
Profile: <public profile link>
Payout: <one chain-matched wallet>
```

### 11.2 Email template

```text
Subject: [Security] <bug class> in <product> (<severity>)

Hi <team>,

<One-paragraph summary in plain words.>

<Standard report body as above, PoC inline. Plain text attachments
only when the program asks for files; name them clearly.>

Thanks for running a bounty program. Happy to provide anything else
that helps verify this.

<handle>
<profile link>
Payout (<chain>): <wallet>
```

Email rules: confirm the mailbox domain receives mail first; one
finding per email unless ordered otherwise; combined follow-ups in a
single reply when the team asks, split under any reply length limit;
read the full body once before sending; keep the sent message ID.

### 11.3 Bundle template (only when ordered or required)

```text
Title: Security hardening bundle (<N> findings)

Finding 1 — <title> (confidence X%)
<Location, root cause, PoC summary, output, fix. Keep each finding
self-contained and under the per-reply character limit.>

Finding 2 — <title> (confidence X%)
<...>
```

Number findings, state confidence per finding, and never let a strong
finding carry weak ones silently — triage notices, and goodwill
programs pay per unique accepted item.

### 11.4 Follow-up and reply templates

```text
Hi <name>, thanks for the reply.

<Answer the exact question asked, with evidence: rerun output, code
reference, or clarification of impact. No argument, no new claims
without proof.>

<If asked for files: attach PoC scripts/tests in the requested
format, with run instructions.>

<If asked for public credit: name and link, exactly as they should
appear.>

<If reward is unaddressed and appropriate: one polite line asking
whether the findings qualify under the program, with payout wallet.>
```

Keep details private when the team asks, until fixes are out.
Respect embargoes; public credit comes after disclosure, not before.

## Stage 12 — Platform notes

Platform rules override this skill where they conflict. Re-read the
specific program before submitting, every time.

### 12.1 HackerOne

- Large programs, heavy competition, strict duplicate rules; private
  invites beat public programs for odds.
- Identity verification may be required before submitting to bounty
  programs; complete it personally, through the logged-in clearance
  page. Verification links opened logged-out can 404 — use the
  account's own clearance URL.
- Signal and reputation matter: speculative reports lower future
  access. Trial-report flags can appear for low-signal accounts.
- Weakness and CVSS fields are scored by the form, sometimes with
  asset multipliers that inflate severity; keep the report text
  honest about your own severity assessment regardless of the form.
- Automation comments are not triage. Wait for a human state change.

### 12.2 Bugcrowd

- Priority tiers P1–P5 map to program reward tables; a duplicate of
  an accepted original may earn points only, no money.
- Private programs are invitation-based, selected on skill and
  history; invitations arrive shortly before launch and expire.
- Account access problems happen: a sign-in that fails without a
  stated reason gives no cause to report or save. Do not loop
  password resets; use the working account or support route.
- Duplicate closures name the original report date and title; record
  them in the error database to calibrate duplicate risk by program.

### 12.3 YesWeHack

- Credits gate submissions on many programs; credits are internal
  points, and balances are small. Recheck repeatedly before spending:
  scope, duplicates, eligibility, and proof, because a rejected
  report still burns the credit.
- KYC verification and strong customer authentication may be
  required; the user completes them personally.
- Many listed programs scope only web/API/app surfaces; public code
  or SDKs not named in scope are out, however interesting.
- Recognition-only VDPs fail the cash/token rule: skip them.

### 12.4 Immunefi

- Web3 programs with strict PoC and impact classification: the bug
  must match a listed impact to pay, at the listed severity.
- Submission economics matter: novice or new-account submission fees
  in credits can exceed Low rewards. Fee greater than realistic
  reward means skip, however valid the bug.
- KYC is commonly a payout gate, sometimes per program; complete it
  only when a report is accepted or the program requires it earlier.
- Verify deployed contracts match the reviewed code and commit
  before submitting; primacy-of-impact rules decide which asset to
  select when impact crosses assets.

### 12.5 Direct email

- Fastest route for indie programs; subject names class, product,
  and severity. Plain text, PoC inline, attachments only when asked
  or clearly helpful.
- No security mailbox: use the official published contact and ask
  for forwarding to the security team; say why the usual route is
  unavailable (for example, a platform closure).
- Bounces and dead domains are data: record them, prepare a private-
  channel request draft if a public issue tracker exists, and let
  the user choose post or skip. Never post vulnerability details
  publicly to get attention.

### 12.6 Other routes

- **Patchstack** — WordPress plugin/theme flaws; version-accurate
  reports with affected versions and patch suggestion; check whether
  the developer runs a paid bounty or only accepts disclosures, and
  read category exclusions before hunting.
- **HackenProof** — form-based; prepare evidence fields before
  opening the form; some programs are invite-only or fee-gated.
- **GitHub private vulnerability reporting** — for repos with it
  enabled; watch announced migrations after which email or GitHub
  reports stop being processed.
- **Support-ticket programs** — hardening and challenge programs run
  through ticket portals; respect per-wallet and per-IP daily limits,
  reply character limits, and bundle instructions exactly.
- **Discord/ticket programs** — testnet challenges and small bounties;
  keep evidence in files ready to paste, and confirm the reward is
  cash/token, not points alone.

## Stage 13 — Submission waves and tracking

Hunt in batches, send in waves, track everything.

1. **Queue** — candidates that passed the gate, ordered by
   confidence multiplied by realistic payout.
2. **Dedupe against your own log** — never send the same root cause
   twice; never re-hunt a reported target without a new angle or
   version.
3. **Pre-send check** — recipient, subject, full body read, no
   placeholders, PoC included, payout chain matches, limits fit.
4. **Send and log** — date, target, title, route, platform ID or
   message ID, link, confidence, expected tier, wallet used.
5. **Track states** — submitted, pending, duplicate, rejected,
   accepted, paid, held, failed-to-send. A workspace view with
   search and status filters beats memory; totals must reconcile:
   submitted equals successful plus duplicate plus pending plus
   rejected, with held items counted separately.
6. **Follow up** — polite nudge after the program's stated response
   window, commonly 7–14 days, once or twice. No threats, no
   disclosure ultimatums; follow the policy's disclosure terms.
7. **Watch replies** — email and platform inboxes checked on a
   rhythm; material replies reported immediately with substance,
   not just "they replied".

## Stage 14 — After submission

- **Triage questions**: answer with evidence — rerun output, code
  references, clarified impact — not argument. Short replies, split
  under character limits, one finding at a time when asked.
- **Duplicate closure**: record original date/title if given; appeal
  (request for review) only for a fundamentally distinct root cause
  or a genuine bypass of the original fix. Same issue, new wording
  is still a duplicate.
- **Not applicable / informative**: record the exact policy reason;
  it becomes a gate check for every future hunt on that platform.
- **Accepted**: complete KYC and payout steps promptly and personally;
  confirm wallet chain and address character for character before
  any send; never paste keys or codes into chat.
- **Paid**: verify balance movement on-chain or in account; record
  amount, transaction, and date. Paid means balance moved, nothing
  less.
- **Silence**: follow the program window, nudge politely, then let
  the tracking state say pending with last-contact date. Do not
  resend the same report to a second route unless the first route
  provably failed.
- **Fix verification**: when fixes ship, retest locally if invited;
  confirm which findings are fixed, which remain, and keep details
  private until the team publishes.
- **Credit**: provide public credit name and link when asked, after
  fixes are out, exactly as they should appear.

## Stage 15 — Writeup techniques checklist

From disclosed writeups, checked on every hunt where the stack fits.
Research only; prove locally; never copy a disclosed bug as new.

- Unauthenticated MCP/agent tool servers reachable without auth.
- SSRF in cloud apps reaching internal or metadata services.
- RAG poisoning chained into SSRF or tool calls.
- Broken auth found by simple fuzzing of auth endpoints.
- Event-driven DOM XSS through hash, message, and iframe triggers.
- Auth state and OTP lifecycle flaws: reuse, skip, race, non-expiry.
- Secrets shipped in mobile apps and client bundles.
- Guest-access gaps in enterprise GraphQL and file sharing.
- Document-driven cloud abuse through imports and templates.
- OAuth state unbound from session, in every login variant, not
  just the main one.
- Amount-conversion corruption at decimal and rounding edges.
- Queued state changes applying after locks, limits, or roles moved.
- Dev and tunnel servers binding all interfaces without auth.
- Archive extraction writing outside the destination directory.
- Signature verification missing chain, context, or freshness binding.

## Stage 16 — Error database

Check this list before similar work. Every correction becomes a rule;
every $0 result becomes a gate check.

- Valid bug, out-of-scope asset → $0. Scope asset list first, before
  recommending submission, not after.
- Generic CSP/header finding, confidence collapsed on recheck →
  generic findings start low; staged rollouts are by-design.
- Reply bundle over character limit → split per finding under the
  limit from the first draft.
- Technically valid, private duplicate → public checks cannot remove
  private-duplicate risk; price it into confidence, especially on
  large platforms and freshly active code areas.
- Scope temporarily suspended, category excluded → policy checks are
  part of validity, not paperwork after the hunt.
- Platform closed before submission → verify platform and program
  status at submit time, not hunt time.
- Research/duplicate check placed last → it belongs after recon,
  before vulnerability classes.
- Fee or credit cost above realistic reward → skip, however valid.
- Dead product, admin rescue path, uncontrollable precondition →
  confidence falls hard on recheck; report the fall.
- Severity inflated by form multipliers → report text stays honest.
- Verification link 404 logged-out → use the logged-in account page.
- Bounced security email, dead domain → record, draft a private-
  channel request, let the user choose; never disclose publicly.
- Weak hardening submitted as a bug → Medium–High gate exists for a
  reason; goodwill programs are the only exception, on user order.

## Stage 16B — Additions in v2.1.0 (eight companion skills)

Eight focused skills joined the local library (3,822 custom skills
total). Their methods, rewritten briefly, fold into the stages above:

### Scope analysis (extends Stage 3)
Turn the program page into a table before any recon: in-scope assets,
out-of-scope assets, excluded vulnerability classes, and special rules
(rate limits, test accounts, disclosure window). Every candidate asset
gets checked against that table first — an out-of-scope asset kills the
finding no matter how good the PoC is. Re-read the table when the
program updates its scope mid-hunt.

### Program selection (extends Stage 1–2)
Score a program before spending hours on it: payout history and
realistic ranges, median first-response and resolution time, scope
size versus hunter competition, and how much of the surface is fresh
(new features, recent launches). A small program that pays and replies
beats a famous one where every class is already picked clean. Walk
away early when the score says so; time is the real budget.

### Duplicate check before submit (extends Stage 5 and Stage 10)
Right before drafting the report, search public disclosures and
platform hacktivity for the same class on the same asset, plus your
own local findings log. Verdict in one line: likely unique, possible
duplicate, or high duplicate risk. High risk means strengthen the
impact angle or hold the report — a duplicate close costs reputation
and, on some platforms, a scarce submission credit.

### Origin IP discovery (extends Stage 4)
When a target sits behind a CDN or WAF, passive signals can reveal the
origin: favicon hashes, historical DNS records, certificate SAN
fields, analytics IDs shared across hosts. Use only passive sources,
and only test an origin address if the program scope covers it —
reaching around a WAF to an out-of-scope host is still out of scope.

### Mobile: SSL pinning and deep links (extends Stage 6)
For in-scope mobile apps: certificate pinning can be inspected in a
lab build you control, to see what traffic the app really sends and
what pinning does not protect (server-side flaws stay server-side).
Deep links, custom URL schemes, intents, and exported components are
an entry surface other apps and web pages can invoke — check what
actions they trigger without authentication, and whether parameters
are validated. Test on your own device and accounts only.

### Exploit chaining (extends Stage 6 and Stage 9)
A weak bug alone may sit below the severity gate; chained, it can
cross it. Look for pairs where one flaw supplies what the other lacks:
an open redirect feeding an OAuth flow, cache poisoning serving a
stored payload, a low-privilege IDOR reaching an admin action. Prove
the whole chain end to end in the PoC, not just the first link, and
report the final impact honestly — chaining raises impact, it does
not invent it.

## Stage 17 — Workflow summary

One target, start to finish:

1. Discover program → 2. Eligibility and cost gate →
3. Read scope/policy, pin version → 4. Recon →
5. HexBrain duplicate research → 6. Hunt by vulnerability class →
7. Candidate? Falsify it → 8. Build local/fork PoC plus control →
9. Intensive recheck, confidence %, realistic reward →
10. Recap; user picks → 11. Write report with PoC inside →
12. Pre-send check, send, log → 13. Follow up, answer triage →
14. Verify payout, record lesson, update tracking.

If any step answers "excluded, known, unprovable locally, or below
the severity gate", stop, record the verdict, and hunt the next
target. Volume of honest attempts beats depth on dead ends.

## Output discipline

- Results first, short, plain language, copyable text for anything
  the user must paste — one bug and one conclusion per block when
  asked, form fields as separate copyable blocks.
- Honest counts and honest states: submitted means an ID or link
  exists; pending means awaiting triage; paid means balance moved;
  saved is not posted, and drafted is not sent.
- No promised rewards, no promised validity, no false done claims.
  Unfinished work is reported unfinished, with the exact blocker.
- Separate what works now from what needs the user's device, account,
  KYC, signature, or decision — one clear line for their step.
- If there is no credible finding, say so plainly. "No bug" is a
  valid result; a weak submission is not.

---

*Author: ipongjkbase. Built from real hunts: free submission, cash or
token only, code evidence plus PoC both, intensive recheck, honest
recaps. Use it only on systems you are authorized to test.*
