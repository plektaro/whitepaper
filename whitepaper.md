---
title: plektaro
subtitle: "Where every work comes together"
version: 0.4.1
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.2) is in this repository's history; what it said about the design, the
> architecture and the plan is in the main repository (rfcs/, docs/design.md, docs/roadmap.md). Notes like this one and the
> section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that are not verified yet are
> marked **OPEN**.

*This paper says why plektaro exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/plektaro/plektaro).*

## 1. The problem

Three people look after a program that thousands use. They have an agreement: nothing is released unless two of them have
looked at it. One evening a new version appears. Did two people agree to it?

Whoever wants to know looks at a web page. It shows two green ticks, two names and a time. The page belongs to the
company or the club that runs the server, and the ticks are entries in its database. Whoever administers that database
could have set them, and so could whoever broke into it. The program itself, copied to one's own computer with its
complete history, contains nothing about the agreement that could be checked. At best somebody has typed two names
into it.

This would be a detail if only programmers were concerned. But software today is put together from the work of strangers. The
program that opens a hospital's files, moves a payment or controls a heating system contains hundreds of parts, each made
somewhere else, each with agreements of its own about who may change it. Those agreements are what everybody downstream
relies on. Hardly anybody can check them.

Two cases show what that means:

- **A label that was moved.** In March 2025, attackers took a building block that more than 23,000 projects used in their
  automated work. They did not publish a new version. They changed the labels of old ones, so that they pointed to
  malicious code [1]. Whoever relied on a version number that had been good for years got something else under the same name.
  Access keys and private keys were exposed [2].
- **A parcel that did not match.** In 2024 a backdoor was found in XZ Utils, a small compression program that is part of many
  Linux systems. Someone had worked on the maintainer's trust for well over a year, until they could publish releases
  themselves. The script that armed the backdoor was in the published package and not in the public source code [3].

No tool replaces careful people, and in the second case the attacker *was* one of the trusted people. But both attacks
used the same gap: between what was agreed and what was delivered. Nothing said, in a form a computer can check, what
should have arrived.

### Agreements that stay behind

There is a second, quieter side to it. A project that moves to another home takes its files and their history along. Its
discussions, reviews and settings are another matter: GitHub's own guide to moving calls them metadata and says that taking
them along needs special tools, which do not exist for every path [4]. The most valuable part, *why* something is as it is
and who agreed, is the part most closely tied to the place.

### Agreements that cost extra

The most important agreements are often for sale. "Nothing goes live until someone else has approved it" is a rule any two
people can have. At GitHub, required reviewers for such a step are available on the Free, Pro and Team plans for public
projects only [5]. At GitLab, approvals for deployments belong to the paid tiers Premium and Ultimate [6]. A small clinic, a
town or an association that wants two pairs of eyes on its own private system pays for it, builds something itself, or goes
without.

## 2. How it came to this

For its first decade, the Linux kernel was put together from patches and archive files that people sent to each other. From
2002 on, the project used a commercial tool whose maker let it be used free of charge. In 2005 that permission was
withdrawn, and the community built its own replacement: Git [7]. One of its aims was to be fully distributed. Every copy is
complete. No copy needs the permission of another, and no company can take the history away.

Git solved the problem that had hurt: it keeps the *memory* of a work and lets people try things on the side and bring them
back together. It left out what did not hurt at the time, namely how people agree. For that they had mailing lists.

Then came the forges, web sites on which people work on a project together. SourceForge had begun in 1999, before Git
existed [8]; Google Code followed in 2006, GitHub in 2008 [9, 10]. They made working together so easy that millions of
people who would never have written to a mailing list took part. It was a real gift. Around the distributed memory
they placed what Git lacked – proposals, reviews, permissions, approvals – and kept it where web sites keep things, in
their own database.

So a system that had been built to need no centre got one again. What this means shows when something happens to the centre:

- **It closes.** Google Code shut down in January 2016. Google announced it ten months ahead and offered tools for moving,
  mostly to GitHub [9].
- **It changes hands.** Microsoft bought GitHub in 2018 [10]. For most projects little changed. None of them was asked.
- **It has to obey.** In July 2019, GitHub restricted accounts in Iran, Syria and Crimea because of American
  sanctions. The people there lost access to their private projects [11]. For Iran this ended in January 2021, when
  GitHub had obtained a licence from the American government [12]. Both times, the decision was made far away from
  those it concerned.

None of these cases needed bad will. It is simply what happens when the shared memory of the world's software has a
landlord.

## 3. What there is today

**GitHub and GitLab** have shown what working together can feel like, and much of what people expect of a forge was worked
out there. They also have good answers for organisations: protected branches, required reviews, environments with approvers.
GitHub can attach signed statements to finished programs that say from which source and by which process they were built [13].
What stays is the question of trust. The rules are settings of the platform, and by default GitHub lets administrators
bypass the protection of an environment [5]. That can be switched off, but someone outside does not see it in the work.

**Forgejo and Gitea** are free software that anybody can run. Whoever wants to be independent of a large platform is well
served by them, and Forgejo can require approvals before something is merged [14]. An approval before something goes live is
missing: Gitea ignores the setting [15], and in Forgejo the design was still being discussed in the autumn of 2026 [16]. And one's own server
has the same construction as the large one. The agreements are in its database, only the landlord is somebody else.

**Fossil** took another way. It builds bug tracking, a wiki and a forum into the version control system itself, all
in one small program [17]. It is a world of its own beside Git, where most projects are today.

**Radicle** does without a central server. Issues, discussions and reviews are signed and kept in Git itself, and
copied from one participant to the next [18]. A project can also lay down how many of its maintainers have to sign
before its main line changes [18]. That is close to plektaro in spirit. Its subject is collaboration without a centre;
an organisation that wants a server to *refuse* what breaks its rules is looking for something else.

**Haxy**, a young project, keeps issues, patches and discussions in the repository, too, in a branch of their own.
They can be read and changed offline, and they move to another server together with the project. It is a single
program, used in the terminal as well as in the browser [19]. Who may do what is kept by the server and, for now,
stays behind when a project moves [19]. How an organisation agrees on rules, and proves that they were kept, is not
its subject so far.

**Tangled** connects many servers with one identity. Its issues and proposals are records signed by their authors, and
projects can live on one's own machine [20]. It shows how lively a network of forges can be.

**gittuf** is the closest relative, and it has shown that the central idea works. It keeps the rules, a signed log of
all changes and signed approvals in the repository. A rule can ask for several of them, anybody can check whether it
was kept, and all of it moves along when the project does [21]. plektaro takes several ideas from it. gittuf is made
to be added to an existing forge. The place where people read, discuss and decide is outside it, and we have found no
approval for putting something into operation.

Each of them holds a piece of the answer. What is missing is a place to work together that is as pleasant as the large
platforms and whose agreements belong to the work and can be checked by everyone.

## 4. The idea

**The agreement belongs to the work, not to the server.**

A work that several people create has three layers. The first is its *memory*: what it was, step by step. The second is its
*possibilities*: the attempts made on the side, and the points where they come together again. The third is the *agreement*:
what was proposed, who looked at it, who said yes, and which rules said whose yes was needed. Git carries the first two.
plektaro adds the third and treats it in the same way.

Every agreement becomes a small signed note: *I, this person, approve exactly this state for exactly this purpose.* The notes
are kept beside the history. They are only ever added, never changed; whoever changes their mind writes a new one. When the
work is copied, they are copied with it.

From this follow six principles:

- **Everybody can check.** Whoever has a copy can verify that the rules were kept, offline, without an account, and without
  trusting the server it came from. The server becomes a helper; it stops being a witness that has to be believed.
- **An approval means one thing exactly.** It names one state of the work, down to the last character. If anything
  changes afterwards, the approval no longer fits, and it shows. Where the rules allow an exception, the exception is
  written in the rules, for everybody to read.
- **The rules protect themselves.** Who may change what is written down in the work and signed as well. A new rule takes effect
  only if those agree whose consent the old rules ask for. Nobody can quietly lower the bar, administrators included.
- **People count, not accounts.** "Two people" means two different persons, however many devices or keys they have.
- **The place is a choice.** The same work can live on one's own server, on several that know each other, or on a laptop
  without any.
- **Made to last.** Agreements have to be verifiable for as long as the work exists. They are therefore signed with a proven
  method and additionally with one designed to withstand future quantum computers.

plektaro does not invent its own cryptography. Keys, signatures and the signed log come from
[kernoid](https://kernoid.org), the common foundation of the falkOSS projects. What is examined and repaired there
helps all of them.

### Preventing and noticing

A signature is not a lock. Whoever holds a copy can change that copy; that is what freedom means. What they cannot do is
make others believe that the change was agreed.

A server can do more. It can refuse a change that breaks the rules, and it can hand out the keys to a running system only
after enough of the right people have approved. A work for which a mistake must be *impossible* needs such a server. A work for
which it has to be *noticed* does not. plektaro is meant to offer both and to say each time which one people are looking at.
Confusing the two would be the most dangerous misunderstanding.

Some things no forge can take away from people. A stolen key signs like a real one until its loss is noticed. A
trusted person can abuse trust. Two people can both overlook the same thing. And a copy in which the newest notes are
missing gives itself away only if somebody has seen a newer state. Whoever fetches a work for the first time has to
know from somewhere else that it is the right one, because a forged work can be consistent in itself. And whoever
approves on a web page trusts the server that delivers the page; an app of one's own does not need that.

What plektaro can do is leave a trail that nobody can wipe away unnoticed, and make sure that one person alone is not
enough where two were agreed.

### What should not last

Keeping everything has a price. Notes and discussions name people, and sometimes they say more about somebody than
they should. European law gives people the right, in certain cases, to have data about them erased [22]. plektaro
wants to make that possible without breaking the proof: what a note says can be taken away, while it stays visible
that there was one and that it was removed on purpose. And an approval should carry no more about a person than the
check needs.

No server can call back the copies that others already have. That is the other side of a memory that belongs to
everyone, and people have to be told before they write, not afterwards.

## 5. The vision

You download a program on which your work depends. Before it starts for the first time, your computer checks: it was
built from the state that was released, three people agreed to that state, and the rules of the project ask for two.
No company vouches for that. You can read it in the work itself.

A small team wants to put something into operation on a Friday afternoon. The request appears on a colleague's phone, with
exactly what will change. They read it, find a mistake, and say no. On Monday the corrected version goes live with two
signatures. This costs nothing extra, because caution should not be a premium feature.

A project moves. The old server is switched off, the new one starts, and nothing is missing: not the discussion of five years
ago in which someone explained why it must not be done differently, not the approval of the first release. Moving house has
become something one does in an afternoon.

Whoever comes from another platform brings the old discussions along, too. They are marked as what they are: carried
over, not signed. Trust cannot be added afterwards, but it can begin on any day.

On a train without a connection, two people compare their work directly, laptop to laptop. Later it reaches the others,
through whichever server happens to be there, and one that only passes it on does not need to be able to read it.

And the word *work* gets its full meaning back. An association drafts its statutes, tries a different wording on the side, and
the assembly's decision is attached to exactly the text it decided on. A town council can show what was amended between two
versions and who voted for it. A group translates a book, a treasurer closes the books of a year, volunteers correct a map.
They all need what programmers have had for twenty years, a memory and the freedom to try things, and in addition what
programmers are still missing: a record of the agreement that belongs to them.

That is the aim: **a place where every work comes together, and where what was agreed can neither be bought, nor lost, nor
secretly changed.**

## 6. Why free and open

A forge that says "you do not have to trust us" has to be open, or the sentence is worthless. Everyone must be able to read how
an approval is checked, and to write a program of their own that checks it. The description of the notes and rules is
therefore public, and other forges and tools are welcome to use the same ones.

plektaro has a format of its own, although gittuf already had one. It needs approvals for putting something into
operation, works that are not code, and signatures meant to withstand quantum computers. The reasons are written down
in public, so that anybody can object to them.

plektaro is published by [falkOSS](https://falkoss.org), which is being founded to work for the common good and
measures itself against its [manifesto](https://github.com/falkoss/manifesto). The server is under AGPL-3.0-or-later,
so that improvements stay free even when someone offers it as a service. What other programs build in to sign and to
verify is under MIT, because a check is worth more the more places perform it.

There is one edition with everything in it. The protection that organisations need most is exactly what usually ends up
in the expensive tier; here a school gets the same as a corporation. There is no telemetry. And whoever wants to leave can
take everything along, agreements included. That follows from the idea itself: what belongs to the work leaves with the work.

A forge is itself a target, since so much depends on it. Openness does not make it secure. It allows others to look, and what
they find to be repaired in public. Its cryptography in particular has to be examined by independent experts before anybody
stakes something important on it.

## 7. The name

```
plekti   (Esperanto: to braid)
   -aro  (Esperanto: a whole of many)
→ plektaro – many strands, one braid
```

*plektaro* is Esperanto: *plekti*, to braid – to join several strands by crossing them again and again [23] – and the
suffix *-aro*, which makes one whole out of many, as *arbo* (tree) becomes *arbaro* (forest) [23]. Together they make
a braid: the history of a work, where lines part and come back together. The word is our own. For a braided thing the
dictionary has *plektaĵo* [23]; *plektaro* puts the weight on the many that become one whole. Said plek-TA-ro; on the
command line the short alias is `plk`.

The mark shows it: many fibres branch towards both edges, the possibilities of a work. In the middle they meet, and a
bright clamp holds them together. That is the state people have agreed on.

## Sources

Web pages retrieved on 2026-12-30.

[1] GitHub Advisory Database, GHSA-mrrh-fwg8-r2c3 (tj-actions/changed-files).
<https://github.com/advisories/GHSA-mrrh-fwg8-r2c3>

[2] CISA, alert on tj-actions/changed-files, 18 March 2025.
<https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction>

[3] Russ Cox, *Timeline of the xz open source attack*, 2024. <https://research.swtch.com/xz-timeline>

[4] GitHub Docs, *Planning your migration to GitHub*.
<https://docs.github.com/en/migrations/overview/planning-your-migration-to-github>

[5] GitHub Docs, *Deployments and environments*.
<https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments>

[6] GitLab Docs, *Deployment approvals*. <https://docs.gitlab.com/ci/environments/deployment_approvals/>

[7] Scott Chacon and Ben Straub, *Pro Git*, "A Short History of Git".
<https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git>

[8] Wikipedia, *SourceForge*. <https://en.wikipedia.org/wiki/SourceForge>

[9] Google Open Source Blog, *Bidding farewell to Google Code*, March 2015.
<https://opensource.googleblog.com/2015/03/farewell-to-google-code.html>

[10] Wikipedia, *GitHub*. <https://en.wikipedia.org/wiki/GitHub>

[11] TechCrunch on GitHub's restrictions, 29 July 2019.
<https://techcrunch.com/2019/07/29/github-ban-sanctioned-countries/>

[12] GitHub Blog, *Advancing developer freedom: GitHub is fully available in Iran*, 5 January 2021.
<https://github.blog/news-insights/policy-news-and-insights/advancing-developer-freedom-github-is-fully-available-in-iran/>

[13] GitHub Docs, *Artifact attestations*.
<https://docs.github.com/en/actions/concepts/security/artifact-attestations>

[14] Forgejo documentation, branch and tag protection. <https://forgejo.org/docs/latest/user/protection/>

[15] Gitea documentation, *Compared to GitHub Actions*. <https://docs.gitea.com/usage/actions/comparison>

[16] Forgejo, discussion 440 on environments.
<https://codeberg.org/forgejo/discussions/issues/440>

[17] Fossil, documentation, start page. <https://fossil-scm.org/home/doc/trunk/www/index.wiki>

[18] Radicle, <https://radicle.dev>, and its protocol guide, <https://radicle.dev/guides/protocol>

[19] Haxy, README and documentation of its events. <https://github.com/xit-vcs/haxy>,
<https://github.com/xit-vcs/haxy/blob/HEAD/docs/event.md>

[20] Tangled. <https://tangled.org>

[21] gittuf, <https://gittuf.dev>, and its design document,
<https://github.com/gittuf/gittuf/blob/main/docs/design-document.md>

[22] Regulation (EU) 2016/679 (General Data Protection Regulation), Article 17.
<https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng>

[23] Reta Vortaro, articles *plekt/i*, <https://www.reta-vortaro.de/revo/art/plekt.html>, and *-ar*, <https://www.reta-vortaro.de/revo/art/ar.html>

---

## Open points

- OPEN: the compound *plektaro* is not a headword – to be confirmed by someone who speaks Esperanto.
- OPEN: that Forgejo has no approval before a deployment rests on its documentation and discussion 440, not on its source code.
- OPEN: how the content of a signed note is erased while the log stays verifiable; the RFC on events and rules does
  not say it yet.
- OPEN: that Tangled's issues and proposals are records signed by their authors rests on how its network works in
  general; its own documentation was not found to say it.
- OPEN: how a finished program is tied to the state it was built from, for example by builds that anybody can repeat
  with the same result; the RFCs do not say it yet.
- OPEN: an independent review of the hybrid signatures, and who pays for it; the vision depends on it.
- OPEN: trademark search and registration.
