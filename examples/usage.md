# Example sessions

Six concrete sessions showing what these skills do in practice. Each one
starts with a plain user request — the agent loads the matching skill itself.

---

## 1. Bug-hunter on a login route

**User:**

> Review this login route for security bugs.

```js
app.post("/login", async (req, res) => {
  const user = await db.users.findOne({ email: req.body.email });
  if (!user || user.password !== req.body.password) {
    return res.status(401).json({ error: "Invalid email or password" });
  }
  res.json({ token: jwt.sign({ id: user.id }, "secret123") });
});
```

**Agent (loads `bug-hunter`):**

| # | Finding | Severity | Proof | Fix |
|---|---------|----------|-------|-----|
| 1 | Plain-text password comparison — passwords stored/compared in clear text | **Critical** | `user.password !== req.body.password` compares raw strings; a DB leak exposes every password | Store bcrypt/argon2 hashes; compare with `bcrypt.compare()` |
| 2 | Hard-coded JWT secret `"secret123"` | **Critical** | Anyone reading the source can forge tokens for any user | Load the secret from an env var, min. 32 random bytes, rotate it |
| 3 | No rate limiting on `/login` | **High** | An attacker can brute-force passwords with unlimited attempts | Add rate limiting (e.g. 5 attempts / 15 min per IP + account lockout) |
| 4 | JWT has no expiry | **Medium** | A stolen token works forever | Set `expiresIn: "15m"` and use refresh tokens |
| 5 | No account-enumeration guard on timing | **Low** | `findOne` vs compare timing can leak whether an email exists | Always run the hash comparison, even when the user is missing |

Result: five findings, worst first, each with a concrete fix — not "this looks insecure".

---

## 2. iptv-stream-check on a playlist

**User:**

> Check whether these links are still live:
>
> - `https://example-cdn.com/live/bangla-vision.m3u8`
> - `https://old-host.net/sports.m3u8`
> - `https://cdn.example.com/mono.ts.m3u8`

**Agent (loads `iptv-stream-check`):**

```bash
./skills/iptv-stream-check/scripts/check-stream.sh \
  https://example-cdn.com/live/bangla-vision.m3u8
# LIVE — HTTP 200, content-type: application/vnd.apple.mpegurl, 1 redirect

./skills/iptv-stream-check/scripts/check-stream.sh \
  https://old-host.net/sports.m3u8
# DEAD — HTTP 404, no playlist body

./skills/iptv-stream-check/scripts/check-stream.sh \
  https://cdn.example.com/mono.ts.m3u8
# UNKNOWN — HTTP 403 in sandbox (curl blocked)
# → marked NEEDS-DEVICE-CHECK, not deleted: mono.ts links often
#   fail a sandbox curl check and still play on a real device.
```

**Report:**

| URL | Verdict | Evidence |
|-----|---------|----------|
| bangla-vision.m3u8 | LIVE | 200, mpegurl, 1 redirect |
| sports.m3u8 | DEAD | 404, confirmed twice |
| mono.ts.m3u8 | NEEDS-DEVICE-CHECK | 403 in sandbox only — keep, verify on device |

---

## 3. github-viral launch checklist

**User:**

> I just finished my repo. Help me launch it.

**Agent (loads `github-viral`):**

1. **README check** — hero line, install in under 60 seconds, demo GIF at the top, English-first. Missing demo → records a 30-second screen recording first.
2. **Topics** — adds up to 20 relevant topics (`claude-code`, `agent-skills`, `ai-agents`, …), removes the generic ones.
3. **Release** — tags `v1.0.0`, writes release notes in "what it does / how to try it in 2 minutes" form, attaches no binaries the user didn't build.
4. **Launch post** — drafts from the template:

> **12 skills your coding agent is missing**
>
> I kept writing the same instructions into every agent session — hunt bugs, write tests, audit security — so I packaged them as skills.
>
> `git clone … && ./install.sh` — 30 seconds, Claude Code / Codex / Cursor.
>
> Repo: https://github.com/tunnabri-ops/ai-agent-skills

5. **After launch** — answers the first issues the same day, stars don't come from the post, they come from the replies.

---

## 4. agent-memory across two sessions

**Session 1 — User:**

> Remember: mono.ts.m3u8 links fail my sandbox check but play on my device. Never delete them on sandbox failure alone.

**Agent (loads `agent-memory`):** writes to `MEMORY.md` under Lessons:

```markdown
- LESSON (standing): mono.ts.m3u8 links are NEVER to be checked, judged,
  or removed — sandbox failure means nothing for them. The user's device
  is the ground truth.
```

**Session 2, next day — User:**

> Clean up the dead channels in the playlist.

**Agent (loads `agent-memory` first):** reads `MEMORY.md`, finds the mono.ts lesson, and checks every link *except* mono.ts ones. The report marks the 5 mono.ts links `NEEDS-DEVICE-CHECK` and leaves them in place — the user never has to repeat the rule, and no working channel is deleted by mistake.

Result: memory survives the session, the standing rule is applied without being restated, and nothing secret (no keys, no tokens) was ever written to the memory file.

---

## 5. E-commerce API — research, stack choice, plan, build, quality gate

**User:**

> Build me an e-commerce API: products, cart, orders, payments.

**Agent — step 1 (loads `web-research`):** researches before writing any code — how Stripe/bKash-style payment flows verify orders server-side, what a minimal order state machine looks like (pending → paid → shipped → delivered), and which stacks teams actually run for small shops. Findings are cited with URLs, not guessed.

**Agent — step 2 (loads `stack-architect`):** asks four questions (team size: 1 developer; traffic: hundreds of orders/day, not millions; budget: free hosting; deadline: 2 weeks) and writes `STACK_DECISION.md`:

| Decision | Choice | Why |
|---|---|---|
| Stack | **PERN + Prisma** | Relational data (orders, stock) needs transactions; Prisma migrations are safe for one developer |
| Architecture | **Layered + repository** | Routes → services → repositories; easy to test, easy to swap the payment provider later |
| Auth | JWT access (15 min) + rotating refresh tokens | Same pattern as `pern-stack` |
| Payments | Provider checkout, verified by webhook | Never trust a success-page redirect — an order is Paid only on a verified webhook event |
| Rejected | Microservices | One developer, one deployable — microservices would triple the ops work for zero benefit |
| Rejected | MongoDB | Stock decrements and order totals need ACID transactions, not embedded documents |

**Agent — step 3 (loads `sdlc-planner`):** writes `PROJECT_PLAN.md` before coding — requirements (user stories + acceptance criteria), DB schema, API contract, milestones (auth → catalog → cart → orders → payments → deploy), test plan, deployment and rollback, risks (payment verification, stock races). The user reads the whole plan in one md file and approves it.

**Agent — step 4 (loads `pern-stack`):** builds it — Prisma schema, migrations, JWT auth, validation, pagination, order creation inside a `$transaction` (create order + decrement stock atomically), webhook handler that marks orders Paid only after signature verification.

**Agent — step 5 (loads `quality-gate`):** runs the gate — `code-reviewer` first for the review pass, `test-writer` first for the tests. Findings: one Critical (stock decrement outside the transaction — fixed, re-tested), two Medium (missing rate limit on login, no idempotency key on order creation — fixed). Tests: 42 unit + 11 integration + 6 e2e, all passing.

**`QUALITY_REPORT.md` verdict: PASS** — 0 open Critical/High findings, all tests green, smoke test (register → add to cart → checkout → webhook → order Paid) verified end to end. Only then is the API handed over.

---

## 6. Add a new skill to this repo

**User:**

> Add a skill that helps my agent write better commit messages.

**Agent — step 1 (loads `web-research`):** researches how teams actually write commits — Conventional Commits (`feat:`, `fix:`, `docs:`, …), the 50-character subject rule, why "fixed stuff" is useless in `git log` — and cites the sources instead of guessing.

**Agent — step 2 (loads `docs-writer`):** drafts `skills/commit-writer/SKILL.md` in the pack's shape — frontmatter with a `Use when…` description ("you want a commit message that explains the change"), workflow steps (read the diff, pick the type, write subject + body, never commit secrets), a checklist, three real before/after examples, and pitfalls (no "WIP", no pasted error dumps, no guessing the ticket number).

**Agent — step 3 (validates):** runs `./scripts/validate-skills.sh` — frontmatter parses, the new skill is in `skills.json`, no placeholders, no untranslated text. The validator passes on the first run.

**Agent — step 4 (loads `quality-gate`):** the gate checks the skill the same way it checks code — every example command in the SKILL.md is actually run against a scratch repo, and every claim ("the message fits in 72 columns") is measured, not assumed. One finding: an example message was 81 characters — fixed, re-checked.

**Agent — step 5 (sends the PR):** follows the pull-request template and [CONTRIBUTING.md](../CONTRIBUTING.md) — one logical change, a clear title (`feat: add commit-writer skill`), and a note that the validator passes. The skill ships as docs only: no agent code was changed, only a new playbook was added.
