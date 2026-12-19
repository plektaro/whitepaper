---
title: plektaro
subtitle: "Where every work comes together"
version: 0.2
status: Draft
---

> [!NOTE]
> v0.2, 2026-12-19: every chapter drafted. The design follows RFC 0001 *Events and rules* (plektaro) and RFC 0013
> *Signed events, checkpoints and heads* (kernoid); nothing of it is built yet. Sources 3–10 were read on
> 2026-12-19. Notes like this one and the section "Open points" stay in the Markdown only – the PDF leaves them out.
> Statements that are not verified yet are marked **OPEN**.

## 1. Summary

plektaro is a forge – a place where people work on something together – written in Rust and free software. It keeps
the shared memory of a work: its states and history, its branches and merges, and the agreements made about it –
who may change what, who reviewed it, who approved a release.

Today those agreements live in the database of whatever forge hosts the work. They do not travel with it, nobody can
check them without trusting the forge, and the ones organisations need most – required reviewers before a
deployment, protected environments – are part of paid plans at the large forges and missing at the free ones
(section 2).

plektaro writes the agreements into the work itself, as signed events kept beside its Git history:

- **Rules** – protected branches and tags, required reviews, files that need particular reviewers, environments such
  as `production` with their approvers. A change of the rules needs the consent the old rules ask for.
- **Signed approvals** – a deployment gets its secrets only when enough of the right people approved exactly that
  commit for exactly that environment.
- **Verifiable by anyone** – after a `git clone`, offline, with `plk verify`, without trusting a server.

One program, `plektaro` (short `plk`), runs **self-hosted** as a server that enforces the rules, **federated** with
other servers, or **local-first** on a device, where copies sync through any Git remote or end-to-end encrypted
through a relay. Code is the first kind of work it serves; the same model fits text, designs, data or law.

plektaro is published by falkOSS under the AGPL-3.0-or-later, everything included, without telemetry. Its SDK, which
other forges and CI systems can embed to check the same rules, is under MIT.

## 2. The problem

### 2.1 Git remembers; it does not agree

Git keeps the history of a work and lets it branch and merge. It knows nothing about what the people working on it
agreed: who may push to the main branch, which reviews a merge needs, who decided that a release goes to production.
Forges keep this in their own databases, outside the repository. A work that moves to another forge leaves its
agreements behind, and a reader of the repository has to take the forge's word for them.

Git can sign commits and tags, but a signature only says who made a change – not whether the change was allowed, nor
who agreed to it.

### 2.2 The important agreements cost money

The agreements an organisation needs before something reaches production are, at the large forges, part of paid
plans:

- **GitHub:** environments – and with them required reviewers for a deployment – are available on the free plan for
  public repositories only; private repositories need GitHub Pro or GitHub Team [3].
- **GitLab:** protected environments and deployment approvals are in the Premium and Ultimate tiers [4][5].

The free forges mostly lack them:

- **Gitea** ignores `environment` in Actions workflows [6].
- **Forgejo** documents no environments with required reviewers; a proposal to add environments, with protection
  rules later, was still open on 2026-12-19 [7].

The reasons are understandable: these functions are dry, security-critical and needed mostly by organisations – a
natural thing to charge for, and not what volunteers build for themselves. The result is the same: a small
organisation that wants "nothing reaches production unless two people agreed" pays for it, or builds it from scripts,
or goes without.

### 2.3 Not only code

Branches, reviews and approvals are not specific to programs. A text is drafted, reviewed and released; a regulation
is amended and enacted; a set of bookings is prepared, checked and closed; a map or a data set is corrected and
published. Each of these needs the same three things: a history, the possibility to try something on the side and
bring it back, and a record of who agreed. Forges are built around source code and leave the others to tools that
have none of the three.

## 3. The idea

plektaro sees a work in three layers:

| Layer | What it holds | Who keeps it today |
|---|---|---|
| **memory** | the states of a work and its history | Git |
| **possibilities** | branches that part, merges that bring them together | Git |
| **agreement** | proposals, reviews, approvals – and the rules that say which a change needs | the forge's database |

Git has the first two; forges bolt the third on from outside. plektaro makes it part of the work: every agreement is
a signed event, kept with the history and checked the same way everywhere.

From that follow three properties:

1. **The work carries its agreements.** Cloned, mirrored or moved to another server, it keeps its rules, reviews and
   approvals.
2. **Anyone can check them.** The signatures and the rules are in the work; checking needs no account and no trust in
   the server.
3. **Where it runs is a choice.** The same events work on a server, between federated servers and on a laptop with no
   server at all. What changes is only who can *prevent* a broken rule (section 4.4).

## 4. How it works

### 4.1 Signed events

Every agreement is an **event**: an immutable fact – who did what, when – encoded as canonical JSON and identified by
the SHA-256 hash of that encoding. Events are never changed or removed; withdrawing an approval is a new event. Two
copies of the events merge by union, in any order, with the same result, and what contradicts is reported rather than
resolved silently.

The kinds of events cover persons and their keys, the work's founding, moves of branches and tags, proposals and
reviews, rule sets, and requests and approvals for deployments. A review holds for exactly one commit; when a proposal
moves on, earlier approvals no longer count unless the rules say otherwise.

The events are kept in two places, byte for byte the same:

- **in the work's Git repository**, under the ref `refs/plektaro/log` – one file per event, added and never changed.
  They come with every clone, and every Git remote can carry them;
- **in a kernoid space** – for the relay and end-to-end encryption (section 5.3).

The format is specified in RFC 0001 *Events and rules* in the main repository.

### 4.2 Rules

A work's rules are written down in a file, `.plektaro/rules.toml`, and become binding as a signed event:

```toml
rules   = { group = "maintainers", threshold = 2 }   # who changes the rules

[groups]
maintainers = ["ada", "lin"]
ops         = ["kim", "lin"]

[[protect]]
refs    = "refs/heads/main"
reviews = { group = "maintainers", threshold = 1, author_counts = false }
force   = false

[[environment]]
name      = "production"
commits   = "refs/tags/v*"
approvals = { group = "ops", threshold = 1, requester_counts = false }
valid_for = "PT1H"
```

Thresholds count distinct persons, not keys. A new rule set takes effect only with the approvals the rule set *in
force* asks for – nobody can weaken the rules on their own.

### 4.3 Approving a deployment

1. A CI job that wants to deploy writes a signed **deployment request**: this commit, this environment, this run.
2. The approvers see it – in the web app, the terminal, the apps – and sign an **approval** of exactly that request.
3. Before the job gets its secrets, the **verifier** checks: the commit is on a matching ref, put there by a valid
   move; enough distinct persons of the right group approved; none is the requester, none withdrew, none is too old,
   no key used is revoked.
4. Only then are the secrets handed out. The runner records the result.

The verifier is a small program that runs in any CI, not only plektaro's. How it hands out secrets – from plektaro's
server or from stores such as OpenBao or SOPS – is **OPEN**.

### 4.4 Who enforces what

| Mode | Enforces | Verifies |
|---|---|---|
| **self-hosted** | the server refuses pushes, merges and deployment secrets that break the rules, and every rewrite of the events | everyone, after a clone |
| **federated** | each server for the works it hosts | everyone |
| **local-first** | nothing – any copy can be changed by whoever holds it | everyone: a broken rule is visible and reported, and a deployment verifier refuses |

Signatures in a repository are not access control. A work that needs a push to be *impossible* needs a server; a work
that needs it to be *detected* does not. The documentation says so plainly, because confusing the two is the most
likely mistake.

### 4.5 Signatures for decades

Every event is signed twice: with **Ed25519**, small and reviewed for years, and with **ML-DSA-65** (FIPS 204),
which is designed to withstand quantum computers. A signature counts only when both hold. A work's record of who
approved what is meant to hold for as long as the work exists, and a signature made today should still prove
something when quantum computers can break the classical half. The price is size: a signed event is about 5 KB, most
of it the post-quantum signature.

The construction is kernoid's (section 5.3). It has not been reviewed by an independent cryptographer yet –
**OPEN**, and a condition before a work depends on it.

### 4.6 Large and long-lived works

A work with 100,000 events holds about 500 MB of them before Git compresses them. Two mechanisms, generalised in
kernoid for this purpose, keep that manageable and honest:

- **Checkpoints** – a signed Merkle root over all events up to a point. A new copy trusts what a checkpoint covers
  without checking every old signature.
- **Signed heads** – a device's or server's signed statement of what it has seen. A copy that withholds newer events
  is found out by anyone holding a newer head. Without one, a withheld copy cannot be detected – a limit shared by
  comparable designs such as gittuf [8].

## 5. Architecture

### 5.1 One program

plektaro is one program with one data model:

| Command | What it does |
|---|---|
| `plektaro serve` | a server: Git over SSH and HTTP, the web app, the API, enforcement of the rules |
| `plektaro relay` | a relay for local-first works (a kernoid relay for plektaro's spaces) |
| `plektaro` / `plk` | on a device: the terminal interface, `plk verify`, sync |

The core is written in Rust. Git repositories use the SHA-256 object format only; works in SHA-1 format are refused
for now. Whether Git's protocols are built on gitoxide or on code from Tangled (section 6) is **OPEN**.

### 5.2 Interfaces

- **Web app** – Vite, Svelte and TypeScript, embedded into the binary; its API types are generated from the OpenAPI
  description, which is itself generated from the code.
- **Terminal interface** – ratatui, with keyboard and mouse.
- **Apps** – Flutter, for the desktop and phones, in a repository of their own under MIT.
- **SDK** – the Rust crate `plektaro-sdk` with a C interface (`plektaro-ffi`) for Flutter and other hosts and a
  WebAssembly build (`plektaro-wasm`) for the web: signing, verifying and syncing events on a device. Under MIT, so
  that other forges and CI systems can check plektaro's rules too.

All interfaces work through one layer of the core; none has functions of its own. Colours, spacing and type of every
interface – this document included – come from one set of design tokens.

### 5.3 kernoid as the foundation

plektaro does not build what kernoid, another falkOSS project, already has:

- **Spaces and the relay** – end-to-end encrypted sharing of events between devices, through a relay that sees
  nothing (kernoid KPRs 0010 and 0012).
- **Hybrid keys and signed events** – the keys of a device, and events signed on their own, verifiable in plain text
  outside a space; plus checkpoints and signed heads (kernoid KPR-0013, accepted on 2026-12-19 for plektaro's needs
  and generic for other programs).
- **Logging in** – accounts through kernoid's OpenID Connect provider.

kernoid gains from this as well: what plektaro needed has become part of the foundation every program on kernoid can
use, without changing anything that exists.

## 6. Related work

| Project | What it is | What plektaro takes |
|---|---|---|
| GitHub, GitLab | hosted and self-hosted forges | environments and approvals as a model of what users expect [3][4][5] |
| Forgejo, Gitea | free self-hosted forges in Go | the behaviour and API of a familiar forge; code only from Gitea or Forgejo up to v8 (MIT) – Forgejo from v9 is under the GPL |
| Tangled | a federated forge on the AT Protocol, with self-hostable "knots" for repositories and "spindles" for CI [9] | parts of its code, with their origin noted – under MIT by our research of 2026-12-18, **OPEN**: to be confirmed |
| Radicle | a peer-to-peer forge built on Git, under MIT and Apache-2.0 [10] | the idea that collaboration data travels with the repository |
| gittuf | an OpenSSF project (beta, Apache-2.0): rules and a signed log of ref changes in the repository, verified on the client [8] | the log of ref moves, rule changes approved by the rules in force, thresholds of persons – in plektaro's own format |

plektaro does not use gittuf's format: it needs approvals for environments and enforcement on a server, which gittuf
does not cover; one event model with kernoid; post-quantum signatures, which Git's signature formats cannot carry;
and works that are not code [8].

## 7. Security

What plektaro protects against:

- **A forged or altered agreement** – every event is signed; a changed event has another identity.
- **A rewritten history of agreements** – events are only ever added; a server refuses a rewrite, a verifier reports
  one.
- **A server that lies** – anyone can check the rules after a clone, without trusting the server.
- **One person deploying alone** – thresholds of distinct persons, and the requester does not count.
- **Withheld events** – detectable with a newer signed head (section 4.6).

What it does not protect against:

- **A local-first copy changed by its holder** – detected, not prevented (section 4.4).
- **A stolen key**, until it is revoked – a revocation as compromised invalidates what the key signed after the loss.
- **A withheld copy when nobody holds a newer head.**
- **Flaws in plektaro itself** – a forge parses untrusted input (Git packs, protocols) and needs continuous security
  work: a reporting address and process, fuzzing of every parser, and an independent review of the cryptography
  (**OPEN**: who pays for it).

## 8. Licences and governance

| What | Licence |
|---|---|
| plektaro (server, web app, terminal interface) | AGPL-3.0-or-later |
| SDK (`plektaro-sdk`, `-ffi`, `-wasm`) and the apps | MIT |
| whitepaper, RFCs, documentation | CC BY 4.0 |
| brand artwork | CC BY-ND 4.0 |
| name and logo | trademark of falkOSS (**OPEN**: search and registration) |

plektaro is a project of falkOSS – Falcon Lake Open Source Software gUG (haftungsbeschränkt) i. G., a non-profit
from Falkensee, Germany. Two principles hold for every falkOSS project:

- **Everything included** – one edition, every feature free under the project's licence; no paid tiers, licence keys
  or unlocks. Money comes from services – running it, support, development on request – never from unlocking.
- **No telemetry** – only connections that are technically needed or that users start themselves.

Contributions come with a sign-off under the Developer Certificate of Origin; there is no contributor licence
agreement.

## 9. The name

```
plekti   (Esperanto: to braid)
   -aro  (Esperanto: a whole of many)
→ plektaro – a braid
```

*plektaro* is Esperanto: *plekti*, to braid [1] – to join several strands by crossing them again and again – and the suffix *-aro*, which makes one whole out of many, as *arbo* (tree) becomes *arbaro* (forest) [2]. Together they make a braid: the history of a work, where lines part and come back together. Said plek-TA-ro; on the command line the short alias is `plk`.

## 10. Roadmap

1. **Prototype** (goal: end of 2026): the signed events of RFC 0001 and the verifier `plk verify`, on kernoid's
   signed events.
2. **Using it ourselves** (goal: early 2027): Git over SSH and HTTP with SHA-256; organisations, repositories and
   teams; logging in through kernoid; in the web app code, commits, diffs, issues and proposals with reviews; CI runs;
   environments with required approvers and signed approvals from the first day; import from GitHub.
3. **Then:** the relay and peer-to-peer, the terminal interface and the apps, pages, packages, federation.

The dates are goals, not promises.

## Sources

1. Reta Vortaro, article *plekt/i* (plekti). <https://www.reta-vortaro.de/revo/art/plekt.html>, retrieved 2026-12-18.
2. Reta Vortaro, article *-ar* (the suffix -aro). <https://www.reta-vortaro.de/revo/art/ar.html> – OPEN: check the link (the dictionary was unavailable on 2026-12-19).
3. GitHub Docs, *Managing environments for deployment*. <https://docs.github.com/en/actions/deployment/targeting-different-environments/managing-environments-for-deployment>, retrieved 2026-12-19.
4. GitLab Docs, *Deployment approvals*. <https://docs.gitlab.com/ci/environments/deployment_approvals/>, retrieved 2026-12-19.
5. GitLab Docs, *Protected environments*. <https://docs.gitlab.com/ci/environments/protected_environments/>, retrieved 2026-12-19.
6. Gitea Docs, *Compared to GitHub Actions*. <https://docs.gitea.com/usage/actions/comparison>, retrieved 2026-12-19 (the documentation of the version in development).
7. Forgejo, *Forgejo Actions reference* <https://forgejo.org/docs/latest/user/actions/> and discussion 440, *Gauging interest for a Forgejo Actions "Environments" feature* <https://codeberg.org/forgejo/discussions/issues/440>, both retrieved 2026-12-19.
8. gittuf. <https://gittuf.dev>, <https://github.com/gittuf/gittuf> (v0.18.0, design document), retrieved 2026-12-19.
9. Tangled. <https://tangled.org>, retrieved 2026-12-19.
10. Radicle. <https://radicle.dev>, retrieved 2026-12-19.

---

## Open points

- OPEN: the compound *plektaro* is not a headword – to be confirmed by someone who speaks Esperanto; source 2.
- OPEN: the licence of Tangled's code (MIT by the research of 2026-12-18; its homepage names none) – read
  <https://tangled.org/@tangled.org/core>.
- OPEN: Forgejo's reference page was read only in part; whether environments have shipped since.
- OPEN: gitoxide or Tangled's code for Git's protocols; the runner for CI (Forgejo's protocol or our own); delivery
  of secrets.
- OPEN: an independent review of the hybrid signatures; who pays for security work.
- OPEN: trademark search, domains (plektaro.org, .dev, .app, .eu), the shareholders' resolution.
