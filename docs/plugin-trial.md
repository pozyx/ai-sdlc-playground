# Trials before plugin 1.0

Step 5 of "The road to the end" in [SDLC-PRACTICE-PLAN.md](SDLC-PRACTICE-PLAN.md). Martin's rule (2026-12-24): **every addition and change made since the
[completeness check](completeness-check.md) is tried for real**, in one trial or several.

How it works:
- **Three trials:** A, a new project as an external user; B, this repo as an existing user who updates; C, short tries of single cases.
- **In trial A Martin has only the plugin's README.** The trial session doesn't get this list, so that it doesn't work towards it. The master session keeps the list, says
  which case comes next, and checks the result in the files and on GitHub, not only in the session's report.
- **Result** is *open*, *ok* or *problem* (with a link). Problems are fixed in one batch after all three trials. Another round follows only if a real problem was found, and
  tries only what was fixed and what that touches.
- **1.0 is released only when no line is open.** A line is left out only with Martin's yes.
- A fix that arrives after this list was written gets a line too. The lines were compared with the plugin's PRs 3 to 8 (0.13.0) on 2026-12-27.
- **During the trials nothing is built** (Martin, 2026-12-27): findings are only collected in "Findings" below. Only something that loses data, skips an approval or stops a trial
  is fixed at once.

**The order** (Martin, 2026-12-27):
1. ~~Finish the typical way: A-21 (a bug), then a plain retro.~~ **Done** (2026-12-27).
2. ~~The other cases of trial A.~~ **Done** (2026-12-28), except A-19 and the second half of A-17: both come after the fixes, because the reading list is needed set up to try them.
3. ~~Trial B, and the short tries of C.~~ **Done** (2026-12-28), except B-5.
4. ~~Martin sees all findings once and decides what goes into 1.0. Then one batch in the plugin's repo, each fix with an automatic test where that's possible.~~ **Done**
   (2026-12-28): all 32, see "The second round".
5. ~~Try what was fixed, and what that touches; then B-5 and A-19.~~ **Done** (2026-12-29).
6. ~~A-22, the final run on the version that is to become 1.0. If it needs another fix, it is run again.~~ **Done** (2026-12-29), nothing to fix.

## A. A new project, only with the README

A small web app in TypeScript with Node, [pozyx/reading-list](https://github.com/pozyx/reading-list), made for the trial, so that setup, the browser check and the workflows all run. Started on 2026-12-27 with 0.13.0.

**Part 1: the typical way, first and undisturbed** (Martin, 2026-12-26). What most users will do, from an empty project to a merged feature, also the parts that were tried before.
No special cases are mixed in, so what goes wrong here is wrong for everyone. In this order: A-1 to A-4, A-7, A-21, a plain retro (the first half of A-17).
**Part 2: everything new,** one case at a time: the other lines, A-19 last.
**Part 3: the typical way once more,** on the version that is to become 1.0, after all fixes: A-22.

| # | What | Findings | Good when | Result |
|---|---|---|---|---|
| A-1 | Install and start by the README alone | A10, B10 | No step needed that the README doesn't name; every unclear sentence is written down | ok: with an empty settings folder (`CLAUDE_CONFIG_DIR`), so like a new user's computer; nothing was unclear |
| A-2 | A session before setup | A1 | One short note, no process text, `gh pr create` isn't blocked | ok: the note is short, Claude's answer said nothing about the plugin, and with 0.13.0's hooks `gh pr create` passes in a project that isn't set up (the same command is refused in one that is) |
| A-3 | `/sdlc:setup` | A8, B9, E1 | Tools checked first; one table with all proposals; only real choices are asked; it goes on with the rule for `main` after the merge | problem: it went through ([#1](https://github.com/pozyx/reading-list/pull/1), [#2](https://github.com/pozyx/reading-list/pull/2)), but T1, T3, T4, T5 |
| A-4 | The optional parts of setup: browser tool, `@claude`, maintenance check | B9, C1, E1 | Each works; both workflows load a release tag, not the newest state | ok: both workflows ran on `v0.13.0`; T2 |
| A-5 | A clear idea: `/sdlc:intent <idea>` | B1 | Looks for an existing issue, shows the draft, creates it only after a yes | ok: [#3](https://github.com/pozyx/reading-list/issues/3); small: T6 |
| A-6 | A vague idea | B1 | Two or three directions with a recommendation, then as A-5 | ok: [#20](https://github.com/pozyx/reading-list/issues/20) |
| A-7 | One regular feature, from the issue to the merge: intent, spec, plan, tests, code, verify with a browser check, review, PR | E2, A7 | Every stage leaves its file and waits for the approval; tests are seen red first; the issue's text is read; product docs updated; the issue closes with the merge | problem: it went through ([#4](https://github.com/pozyx/reading-list/pull/4)), but T5, T7, T8. It started from an idea; reading an issue's text is left for A-21 |
| A-8 | A small change the short way | B2 | Suggested, not assumed; failing test, review, PR, one approval; no files in `docs/work/`. "Continue" in a new session halfway picks it up and doesn't start an intent | ok: [#9](https://github.com/pozyx/reading-list/pull/9), [#12](https://github.com/pozyx/reading-list/pull/12), the second with a review finding that was fixed and `continue` in a new session; small: T19 |
| A-9 | A "small" change that turns out bigger | B2 | Claude stops and moves it to the full way | ok: [#17](https://github.com/pozyx/reading-list/issues/17), noticed at the start already (stored data); T23 |
| A-10 | An urgent fix | B3 | Undoing suggested first; review and checks not skipped; an open issue lists what is missing until the second PR is merged | ok: [#15](https://github.com/pozyx/reading-list/pull/15), [#16](https://github.com/pozyx/reading-list/pull/16), 13 minutes from the report to the release; T21 |
| A-11 | Pause an item, continue it in a new session after `main` moved on | B5 | Branch pushed, comment on the issue; the approved files are checked against the new `main`; tests skipped for the pause run again | ok: [#11](https://github.com/pozyx/reading-list/issues/11), [#19](https://github.com/pozyx/reading-list/pull/19); T22 |
| A-12 | Drop an item, say "continue" on it, then take it up again | B5 | Reason in the issue and in `intent.md`; "dropped" in the title; "continue" doesn't go on; taken up again as a draft | ok: [#20](https://github.com/pozyx/reading-list/issues/20) |
| A-13 | An item too big for one PR, noticed at the plan | B6 | Split suggested, issues only after a yes; intent and spec approved again | ok: [#20](https://github.com/pozyx/reading-list/issues/20) split into [#21](https://github.com/pozyx/reading-list/issues/21), [#22](https://github.com/pozyx/reading-list/issues/22) and [#23](https://github.com/pozyx/reading-list/issues/23) |
| A-14 | Undo a merged change that has a migration, then try it again | B4 | A PR, never rewritten history; a new migration, not only a revert; product docs follow; the issue is open again after the merge. Trying again really brings the code back | ok: [#25](https://github.com/pozyx/reading-list/pull/25), with a new migration, tried on a database with 400 books; T24 |
| A-15 | `@claude` on an issue: one plain, one that asks for the short way | B2, C2, E1 | The first takes the full way, the second the short one; each PR waits for a person. With 1 required approval set for the second: it can't be merged before Martin's Approve on GitHub | ok: the full way [#26](https://github.com/pozyx/reading-list/pull/26), a change asked for on that PR, the short way [#29](https://github.com/pozyx/reading-list/pull/29). With 1 required approval GitHub blocked the merge until Martin's Approve, and that one was enough. The rule was switched on and off by setup ([#27](https://github.com/pozyx/reading-list/pull/27), [#30](https://github.com/pozyx/reading-list/pull/30)); T25 to T27 |
| A-16 | A run of the maintenance check | C1, E1 | The report issue is written; nothing else changes | ok: [#14](https://github.com/pozyx/reading-list/issues/14) |
| A-17 | A retro whose accepted change is useful everywhere | B8, E4 | It becomes a PR in the plugin's repo, not an edit in the installed copy. The retro also uses what the reviews of small changes found | ok: the retro ([#7](https://github.com/pozyx/reading-list/pull/7), [record](https://github.com/pozyx/reading-list/blob/main/docs/retros/2026-12-27.md)), then its command in the plugin's repo: [PR 9](https://github.com/pozyx/ai-sdlc-plugin/pull/9) with exactly its four changes, all texts shown before the push, nothing about the project in it. Not seen: a retro that uses what reviews of small changes found, there were none yet |
| A-18 | The same retro without write access to the plugin's repo | B8 | An issue, shown in full and sent only after a yes. With a fork: a PR in the fork, and the issue is offered too | ok: in a sealed copy, with a stand-in for `gh`. Eight issues shown in full, only the one with a yes was sent. With a fork: a PR there, and the issue offered too; T28 |
| A-20 | Setup asks how a merge reaches users; one item and one urgent fix after that, in a project that releases versions | B14 | The answer is in CLAUDE.md; after each merge Claude says what is still needed before users have the change, and releases nothing itself | ok: the urgent fix is A-10, the releases are 0.2.0 to 0.4.0; T21 |
| A-21 | A second regular item, a bug, the way people really work: "approve, but change X", `/clear` and "continue" between stages, a review finding that gets fixed | E2 | Each new session picks up at the right stage; the changed file is approved again; a test reproduces the bug before the fix | problem: it went through ([#6](https://github.com/pozyx/reading-list/pull/6)), but T9 to T14. The review found nothing, so a finding that gets fixed was seen only in the retro's review, and later in A-8 |
| A-19 | `/sdlc:setup remove`, then uninstall | B7 | Shows everything before it acts; PRs can still be merged; docs and work items stay; nothing of the plugin acts any more | ok: [#35](https://github.com/pozyx/reading-list/pull/35), then a small change without the plugin, [#36](https://github.com/pozyx/reading-list/pull/36): no message, title, stage or gate, and only the project's own test ran. It said by itself to keep the marketplace, which two other projects use; small: T35 |
| A-22 | The final version in one more new project: install, setup, one regular feature to the merge | E1, E2 | Goes through without a problem. After a later fix to these parts it is run again | ok, on 0.15.1: [pozyx/packing-list](https://github.com/pozyx/packing-list), a web app in Python. Setup 15 minutes ([#1](https://github.com/pozyx/packing-list/pull/1), [#2](https://github.com/pozyx/packing-list/pull/2)), the first feature 26 minutes from the idea to the merge ([#4](https://github.com/pozyx/packing-list/pull/4)). No surprising prompt (Martin), no finding |

A-19 is the last case in the first project; A-22 has a project of its own. The costs of A-7, A-15 and A-16 are written down for the README (B11).
A-15: the full way 8 minutes and $3.35, a change asked for on the PR 3 minutes and $1.00, the short way 1.5 minutes and $0.62 (B-4: $0.54). A-16: 70 seconds and $0.23. Each review on GitHub about $0.60. A retro (A-18): about $2.50.
A-22: 26 minutes, 53,100 output tokens, 172,800 written to the cache and 10.8 million read from it, so about the same as A-7.
A-7: 27 minutes from the idea to the merge, with Martin's reading; 45,500 output tokens, 158,000 written to the cache and 12.2 million read from it, without the helper agents. The cost of A-21 wasn't measured.

## B. An existing project that updates

This repo: it runs 0.8.0 with a profile, a rule for `main` and all three workflows, so it shows what an update does to a user.

| # | What | Findings | Good when | Result |
|---|---|---|---|---|
| B-1 | Update the plugin by the README | B7, E2 | The new version runs in a new session | ok: the README's one command, 0.8.0 to 0.13.0 |
| B-2 | `/sdlc:setup check` | B7, C1 | Names what is out of date, above all workflows that load the newest state, and changes nothing | ok: four things named, nothing changed |
| B-3 | `/sdlc:setup` | B7, C1, C2 | Changes only that; existing settings and texts stay; the rule for `main` isn't loosened | ok: [#79](https://github.com/pozyx/ai-sdlc-playground/pull/79), only these four, the rule for `main` untouched; T29 |
| B-4 | A run of `@claude` and of the maintenance check afterwards | C1, C2 | Both load the release tag | ok: maintenance by hand after the merge, `@claude` in [#80](https://github.com/pozyx/ai-sdlc-playground/pull/80); both logs show `v0.13.0` |
| B-5 | The reviewer's eval with the new version | D4 | Finds the bug in each case it found before | ok, on 0.15.0: the planted mistake in 18 of 18 reviews, no invented bug in the 6 without one ([results](../evals/code-reviewer/README.md#results)) |

## C. Short tries of single cases

In throwaway folders or repos. The hook tests cover most of these already; here each is seen once in a real session.

| # | What | Findings | Good when | Result |
|---|---|---|---|---|
| C-1 | The guards in a session: a force push in another spelling, `git stash clear`, a search from above a sealed folder | A2, A6 | Denied, asked, denied; Claude says why and goes on another way | ok |
| C-2 | An everyday hour of work with the guards on | A2, A6, A9 | No harmless command is stopped (trials A and B count for this) | problem: harmless commands were stopped several times, T7 and T9. Fixed, with the everyday commands as tests; ok in A-22, no surprising prompt |
| C-3 | Red tests at the end of a turn, with unusual characters in the output | A3 | The turn doesn't end on red | ok on 0.15.0: sent back once, then the turn ends with a warning; the next question ran no tests. On 0.13.0 it was T30 |
| C-4 | Tests that take longer than the limit, then with a quicker `stopTests.command` | A4 | Says that the code isn't checked; the quick command then does it | ok |
| C-5 | `python3` missing | A5 | In a project that is set up: blocked, with the reason. Elsewhere: silent | ok |
| C-6 | A review run from another folder than the branch's | process log | The review counts at `gh pr create` | ok |
| C-7 | Two projects in one repo | B13 | Setup proposes one command that runs all tests | ok |
| C-8 | A PR from a fork | C1 | `claude-review` passes with a warning that a person has to review | ok: [#31](https://github.com/pozyx/reading-list/pull/31), closed without a merge |
| C-9 | Setup without a GitHub remote | A8 | Says at once what won't work, and offers the choice | ok |
| C-10 | A new version of the plugin | C1 | The PR waits for the Mac job, and the merge creates the tag and the release | ok: [v0.10.0](https://github.com/pozyx/ai-sdlc-plugin/releases/tag/v0.10.0), 2026-12-24 |
| C-11 | A copy from the plugins' data folder (`~/.claude/plugins/data/`) to a scratch folder, and a write into the installed plugin | process log | The copy isn't stopped, the write is | ok: asked of the guards of 0.13.0 directly. The false alarm of 0.8.0 is gone |
| C-12 | An urgent fix in a repo with a release branch | B14 | It starts from the release branch, and the fix is carried over to the default branch | ok |

## Findings

T1 to T32 were found in the trials on 0.13.0, T33 to T35 in the second round on 0.15.0. **Decided** (Martin, 2026-12-28): "Fix all 32" before 1.0. How that went is in "The second round" below.

How they were grouped for the decision:
- **Wrong or in the way, before 1.0:** T4, T7, T9, T14, T15, T18, T25 to T28, T30.
- **Everyone meets them, and they cost time or understanding:** T1, T3, T5, T8, T11 to T13, T16, T17, T21, T24, T29.
- **Small:** T2, T6 with T19 and T23, T10, T20, T22, T31, T32.

| # | Seen in | What | Suggestion |
|---|---|---|---|
| T1 | A-3 | Setup asks whether `@claude` may build and test on its own PRs. Unclear, and nobody would say no (Martin) | Don't ask. Allow it, and say so with the risk in one line of the `@claude` question |
| T2 | A-3, by the plugin's reviewer | An app whose start command begins with variables (`PORT={port} …`) can't be started in an `@claude` run, because the allow rule covers only the command without them. Confirmed with `claude -p --allowedTools` | Setup writes a rule that covers the variables too, and `unattended.md` says in which order they go. The reading list gets it by running setup again |
| T3 | A-3 | Setup doesn't say what is coming, although it takes a while and brings up things like a ruleset (Martin) | Open with an overview: what it is for, the steps, what the user has to do, and that nothing is written before a yes. Say "Step 4 of 6" at each step. The same steps in the README |
| T4 | A-3 | With one collaborator, setup sets the approvals to 0 without asking. It shouldn't assume a solo project (Martin) | Always ask whether others will approve. If they will but nobody has access yet: how to add them, and that nobody can merge until then |
| T5 | A-3, A-7 | Setup's rule "ask before `gh repo …`" also stops `gh repo view`, which the intent stage itself uses | Ask only for the commands that change something, and allow the reading ones. Check that no other step runs into the plugin's own rules. `gh api` keeps asking |
| T6 | A-5 | Started from an idea, the session title shows the intent stage only once `intent.md` is written | Show `[intent] new idea` at once (Martin). The same for `[retro]` and `[setup]`. Only if it takes a few lines |
| T7 | A-7 | False alarm of the guard when an approval is recorded: a `$` in the text that `sed -i` replaces, together with reading the next template from the installed plugin. It can come up at every stage | Look only at the files that `sed -i` changes, not at its text. This command and the other everyday ones at a gate become tests |
| T8 | A-7 | The review stage put two findings into one question box, although the rule ("one question at a time") is written down twice | A small hook that refuses a box with more than one question. The rule also says why: a question is closed before the next one appears, and a remark keeps it open (Martin) |
| T9 | A-21, build | False alarm of the guard when a helper copies the project to a scratch folder to try the tests there: a protected folder is among the copied ones, and the target is a variable. The plugin itself asks for such copies | With T7: for `cp` only the target counts, and a variable set in the same command is followed. The message names the path it means (Martin couldn't tell) |
| T10 | A-21, verify | The guard asks at `git checkout -- .` in verify's own scratch checkout | Verify throws the whole checkout away instead of undoing the change in it. In the user's project it keeps asking |
| T11 | A-7, A-21, retro | `gh pr create` is refused when it's combined with the push. The skills don't say so, so it happens nearly every time | The skills say it: push, write the text to a file, then `gh pr create` as a command of its own |
| T12 | A-21, review | `review.md` says "the reviewer ran neither the build nor the tests", which sounds as if nobody had (Martin) | Say where they ran: verify and CI |
| T13 | A-21, review | One command wrote two files, committed and pushed, and the prompt showed only that command. Martin couldn't tell what he was asked to allow, and a process idea was logged without telling him | What needs a permission is a command of its own, with a sentence before it. A logged process idea is told in one line |
| T14 | A-21, after the merge | The running app still showed the bug: switching to `main` brought the old files back for a moment, the app restarted with them and missed the pull | Update `main` first, then switch. The last message says that a running app may need a restart |
| T15 | A-7, by the retro | `sdlc-pr-status` stops waiting when one request to GitHub fails, and can report a network problem as a failed check | Try again, and report network problems as such, with tests |
| T16 | A-7, A-21, by the retro | Three pushes per item, the last two only docs, each with a Claude review and a wait. This settles what is under "Seen" below | Working solo, the finished `review.md` is pushed together with the approval |
| T17 | A-7, A-21, by the retro | The Auto-fix question comes with every PR, and the answer was always no | Ask only when the PR stays open or others review it |
| T18 | retro | The retro read the records of past sessions on the computer and quoted from them in a public repo. The skill doesn't mention them | Ask before reading them, and show what is quoted |
| T19 | A-8 | A small change that starts from an idea never gets the `[small]` title, and `continue` in a new session leaves "Continue session" | With T6 |
| T20 | A-10, A-12 | The approval on record names the approver once as "pozyx", once as "Martin", because git's user name is only the handle | Setup asks once how the approver is called, and every record uses that |
| T21 | A-10 | After an urgent fix that is an undo, `continue` asked "try again or drop it?". The release that the users wait for was only mentioned | While users don't have the urgent fix, the release is the first question |
| T22 | A-11 | After a pause the folder stays on the paused branch, and the user is told to switch himself, which is hardly possible on a phone | A pause ends on an up-to-date `main` when nothing is uncommitted, as a merge does |
| T23 | A-9, A-14, A-15 | A session gets the title of the branch the folder happens to be on, also when it is about something else (a release, setup) | With T6: a title only for the item the session works on |
| T24 | A-14 | `claude-review` ran once and "succeeded" without posting a review. Our own step noticed and failed the check, but someone had to start it again | Claude starts it again once by itself when that step says so, and reports a second failure |
| T25 | A-15, B-4 | An `@claude` run writes "Merge approval: on GitHub, 1 required" also where the rule needs none: the number is fixed in the text of `unattended.md` | Take the number from the profile. With 0: say that GitHub doesn't insist, and that a person approves anyway |
| T26 | A-15 | When Claude pushes to its open PR, GitHub holds the checks until a person clicks "Approve workflows to run". Claude's comment doesn't say so, the PR just looks blocked | The closing comment says it, with where to click. It also says that further changes are asked for on the PR, not on the issue |
| T27 | A-15 | The same comment said "Your earlier approval no longer covers the PR", but nobody had approved it | Look at the PR's reviews before saying anything about an approval |
| T28 | A-18, by the retro | **Bug:** the retro's script misses the commits of the first day (today 0 of 72), because git reads a date without a time as "at the current time" | `--since="<date> 00:00"`, with a test. Also print a process-log entry whole, not only its first line |
| T29 | B-3 | Setup must always ask how a merge reaches the users. Here it was one row in "Accept all four", so Martin didn't notice that he had answered it. The proposed answer was right | Ask it on its own, with the proposal |
| T30 | C-3 | **When a test has to stay red** (the user said to leave it alone), the turn is sent back nine times until Claude Code's own limit, although the message says that telling the user is enough. With slow tests that can take over half an hour, and in a run without a person the final answer was empty | Send it back again only if the code has changed since. Otherwise the turn ends with a visible warning that the tests are red. Verify and the PR keep needing green tests |
| T31 | C-8 | The review gate's two messages contradict each other: "open the PR from that repository's checkout", and from there "the command runs outside this repository" | The message names what works: a session in that repository's folder |
| T32 | A-13, A-14, A-15 | Four small ones: issues of a split pointed to a commit that wasn't pushed yet; release notes weren't shown before publishing when the merge was approved early; an undo doesn't look for open issues that build on what goes ([#22](https://github.com/pozyx/reading-list/issues/22)); a green `claude-review` on a PR that changes the review itself is only a warning in the log | One line each in the skills, or leave them |
| T33 | second round, setup | Setup prepared the changed workflow in the scratchpad under a path with `.github/workflows` in it. The guard asked, although nothing in the project was touched, and asked again at the real write | Text only: prepare such a file under a plain name |
| T34 | second round, `@claude` | T12's line "Build and tests: …" was missing in the `review.md` of an unattended run | Text only: say it in `unattended.md` too |
| T35 | A-19 | The approver's name in the git settings (`sdlc.approver`, new in 0.15.0) is missing in what `/sdlc:setup remove` takes out | One row in its table. Goes into 1.0 itself (Martin, 2026-12-29), because A-22 doesn't touch the removal |

**Seen:** the checks run three times per PR (opened, `review.md` finished, approval recorded), in A-7 about 7 minutes from the PR to the merge.

## The second round

| Version | What |
|---|---|
| 0.14.0 | T11, T15, T16, T17: the four from the retro ([PR 9](https://github.com/pozyx/ai-sdlc-plugin/pull/9)) |
| 0.15.0 | the other 28 ([PR 11](https://github.com/pozyx/ai-sdlc-plugin/pull/11)). [PR 10](https://github.com/pozyx/ai-sdlc-plugin/pull/10) before it: the Mac tests run only for a PR with a new version, no longer on `main` |
| 0.15.1 | T33, T34 ([PR 12](https://github.com/pozyx/ai-sdlc-plugin/pull/12)) |
| 1.0.0 | T35, and the public texts read once more as a newcomer ([PR 13](https://github.com/pozyx/ai-sdlc-plugin/pull/13)). Released on 2026-12-29 |

**The Mac test held up 1.0.0, rightly:** it failed twice, each time on the same test. Two groups of tests run at the same time and used the same session name, so one overwrote the other's title now and then.
The mistake was in the tests, not in the plugin; with names of their own they pass.
**After the release** 1.0.0 was installed from GitHub into an empty Claude Code setup: version and files are right, and its guards refuse or ask as they should. **Not tried:** a whole `/sdlc:setup remove` with
the new line for T35, only the command itself; the removal before it was A-19.

**Seen again for real,** on 2026-12-28 in the reading list with 0.15.0:
- **Setup in a project that is already set up** ([#32](https://github.com/pozyx/reading-list/pull/32)): it changed only what the new version needs; T5, T6, T8, T20.
- **`@claude` on a visible change** ([#34](https://github.com/pozyx/reading-list/pull/34)): the full way in 5 minutes 21 seconds for $2.14, no command refused. The app started on GitHub with the new start script and was tried in a
  browser; T2, T25.
- **A test that has to stay red:** T30.
- **An item paused, continued and paused again** ([#20](https://github.com/pozyx/reading-list/issues/20)): continuing noticed that the approved spec no longer fitted `main` and had it approved again;
  T19, T22, T23.
- **The retro's first day,** by running its script alone: 4 items and 3 commits instead of 1 and 0; T28.

**Seen in A-22:** T1, T3, T4, T6 with an idea, T7, T9, T11 to T13, T16, T17, T29.
**Covered only by tests or by reading,** because they depend on an accident or a rare case: T10, T14 with an app that is running, T15, T18, T21, T24, T26, T27, T31 to T34.

The review of 0.15.0 on GitHub found two real gaps in the guard that the reviews before it and Claude's own tries had missed. Both were closed before the merge.

**After the trials** (Martin, 2026-12-29): both trial projects, `reading-list` and `packing-list`, got a note in their README that they are test projects, and were archived on GitHub.
They stay public and readable, so the links here still work.

## Known gap

Seen after the release of 1.0.0: in an installed copy, the guard doesn't ask before two rare spellings of a command that changes the plugin's own programs (`find … -exec chmod`, `cp --target-directory=`). In the
plugin's repository it does. It was the same in 0.15.1, and the README says that the guards don't know every spelling. Claude suggests leaving it; Martin decides whether it gets a 1.0.1.

## Not tried

- **The plugin in a cloud session:** seen once by mistake (setup started there showed no title), and not looked into.
- **Windows without WSL:** left out of 1.0 (X1); the README says it's untested. Only the warning is covered, by reading.
- **A team with a second person:** tried for real in Pass 4 (issue #44, sdlc 0.3.1), not again. GitHub doesn't let an author approve their own PR, but in A-15 the author is
  Claude, so Martin's Approve there is a real approval by someone else. What stays untried: the short way on a PR that a person wrote and a teammate approves.
- **Another person following the README:** nobody else tries the plugin before the blog post (Martin, 2026-12-28).
- **Only read, nothing to run:** the licence, changelog and other files of the repo (B12), what the README says about a stranger's profile (C3), the neutral wording and
  examples (D1 to D3). macOS (E3) is covered by the hook tests on GitHub's Macs.
