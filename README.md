<!-- lang -->

[<img src="assets/badge-lang.svg" alt="English selected, switch to Türkçe" width="124" height="44">](README.tr.md)

![A five stage pipeline running left to right, Scan then Analyse then Propose then Fix then Ask, where the arrow entering Ask stops and no arrow leaves it, because destructive changes wait for the operator.](assets/flow.svg)

# RepoWarden

Repository audit for GitHub accounts.

## What Is It

RepoWarden reads every repository in a GitHub account through `gh api` and tells you what is broken in the publishing layer. Not the code, the layer around it: releases, README, licence, topics, branch names, the files GitHub expects to find and does not.

It groups the findings by severity and writes a report you can read before anything moves. Then it applies the fixes you approve. Anything destructive stops and waits for a sentence from you.

The first run found two repositories whose one-line installer had been returning 404 for months, in public, with nobody noticing. One of them was mine.

## Doesn't `gh` Already Do This?

`gh` gives you the data. It will list your releases, print your topics, show your branch protection, and it does all of that better than any wrapper would.

What it will not do is look at fourteen releases, notice every single one is a draft, connect that to the `releases/latest` URL in your install script, and tell you your users cannot install your software.

- **Cross-checks facts that live in different places.** The version in `package.json`, the version in the README, the newest tag, the newest release. Four numbers that should agree and usually do not.
- **Reads your documents as documents.** A relative link that works in your editor and 404s on GitHub. A clone URL pointing at someone else's fork. A personal filesystem path left in a public file.
- **Looks at the account, not just the repository.** No `.github` repository means no sponsor button and no security policy anywhere you own.
- **Ends in commands, not a score.** Every finding arrives with the `gh` line that fixes it.

## Features

- **Full-account scan.** One pass over every repository, public and private, with the raw `gh api` output kept as evidence under `kanit/`.
- **Findings by severity.** Critical means users are affected right now, today, without knowing it.
- **A prompt per repository.** Copy-paste text listing the finding, the command and the constraint. Hand it to an agent or run it yourself.
- **An audit note left behind.** Each repository gets `docs/github-audit-<date>.md`: what changed, what is still open.
- **Destructive actions queued, never taken.** Deleting a release, deleting a remote tag, renaming a repository, moving a default branch. See *How It Works*.
- **A tray app that watches for issues.** On Windows, `RepoWarden.exe` sits in the notification area, checks on a schedule you set, and puts the open-issue count on its icon. Notifications are opt-in.
- **Both languages.** Repository documents come out English. The working report can be either.

## What It Does Not Do

- It does not read your source code. No linting, no dependency audit, no vulnerability scan.
- It never runs a destructive command. Findings become issues, not deletions.
- It does not audit private repositories unless `rules.json` says so.
- It cannot tell you whether your project is any good. It only checks that what you published matches what you claimed.

## Install

**Recommended: Teknesyum Base (Windows).**

1. Download [`Teknesyum-Base.exe`](https://github.com/Teknesyum/Teknesyum-Base/releases/latest/download/Teknesyum-Base.exe) ([`.sha256`](https://github.com/Teknesyum/Teknesyum-Base/releases/latest/download/Teknesyum-Base.exe.sha256)) and run it. No admin rights are needed.
2. Find **RepoWarden** in the list and install it. Base also updates and removes it later.

Base is not code-signed yet, so Windows SmartScreen may warn on first launch: choose *More info*, then *Run anyway*. More: [Teknesyum Base](https://github.com/Teknesyum/Teknesyum-Base).

**Or run it from source (needs the GitHub CLI and Node.js, see below).**

## Requirements

```bash
gh auth status
```

GitHub CLI, authenticated, and Node.js 18 or newer. Read access is enough to scan. Write access is needed to open issues.

## Run It

```bash
node bin/repowarden.mjs
```

A dry run: it prints the report and writes it to `reports/audit-<date>.md`. Add `--issues` to open one issue per repository, labelled `repowarden`. The next run edits that issue, and closes it once nothing is left. `--repo <name>` audits one repository. The checks live in `rules.json`.

### Tray App (Windows)

![RepoWarden tray menu listing open issues](assets/tray-menu.png)

`RepoWarden.exe` is what Teknesyum Base starts. It lives in the notification area (the icons next to the clock) and needs only the GitHub CLI, not Node.js.

- Every hour by default it asks GitHub for the open issues across the account `gh` is signed in to: one request, about a second.
- The shield is always there; with open issues it carries a count badge: `+` means more than nine, `!` means GitHub could not be reached.
- Click the icon for the list. An entry opens that issue in the browser. *Check now* skips the wait.
- The bar under *Check every* sets how often: 5, 10, 15 or 30 minutes, 1, 2, 4 or 8 hours.
- *Review issues with Claude* runs Claude Code once for every issue it has not reviewed yet, inside your local clone of that repository and with read-only tools. Claude decides whether the issue needs you; if it does, a line with a one-sentence note goes into that repository's `.claude/acik.md` ledger and the issue is closed with the note as the comment; if it does not, RepoWarden closes it as not planned (a closed issue can be reopened). The entry is the first in the menu, an issue already reviewed but still open is closed too when its ledger line exists, and the menu also counts the ledger lines still unticked, per clone folder; each pending issue there (and each issue in the menu) offers open, details (a card appears on hover) and *Solve with RepoWarden*. An issue titled `Project: …` is reviewed in the clone named after that prefix, so one shared inbox repository can feed every project. It uses the Claude Code installed and signed in on this machine, never an API key, warns if `claude` is missing, shows each step live in a window (the issue, the files Claude opens, the verdict), and asks once for the folder that holds your clones.
- *Notify on new issues* is off by default. Turned on, only issues it has not seen before raise a notification.
- *Hide the icon when there are no open issues* is off by default. Turned on, the icon shows for three minutes after the app starts, then stays hidden while the count is zero. Start `RepoWarden.exe` again for another three minutes.
- *Start with Windows* is switched on at first launch and can be unticked. `--owner <name>` watches another account or organisation.

#### Scheduled Tasks

*Scheduled tasks* watches anything you list in `%LOCALAPPDATA%\RepoWarden\tasks.json` (the menu's *Open the task file* starts one from `tasks.example.json`). It uses no tokens: each task runs on its own interval (`everyMinutes`, default 360, changeable from the task's *Run every* submenu, from 1 hour to 1 week; the same submenu has *Run now* and the last and next run) and every check is plain infrastructure.

- `url`: the HTTP status code of a page, or with `match` the first regex match in its body.
- `gh`: the output of a `gh` command, such as a commit SHA or a comment count.
- `run`: the output of a `cmd.exe` command.

The first run only records the values. Later, a value that differs from the last run, and matches the optional `positive` regex, is a positive change: a notification appears, and a green dot lights the top-left corner of the icon until you open it from the menu. A task with a `claude` prompt hands only those changes to the local Claude Code (read-only tools, Sonnet) and attaches its answer.

Claude Code in a terminal can light the same dot: `RepoWarden.exe --notify "title" "body" [link]`, or a `.json` (`title`, `body`, `link`) or `.txt` (first line is the title) file dropped into `%LOCALAPPDATA%\RepoWarden\inbox`.

Build it from source with `powershell -File build.ps1`; the result is `dist/RepoWarden.exe`.

The same zip carries `repowarden.cmd` for the full audit, which needs Node.js on the PATH. In a terminal, severities are coloured from the Teknesyum theme tokens; set `NO_COLOR` or pipe the output for plain text.

## How It Works

Five steps. Each one leaves a file behind, so you can stop after any of them and still have something.

1. **Scan** — every repository's metadata dumped raw into `kanit/`.
2. **Analyse** — findings grouped by severity, one section per repository.
3. **Propose** — a copy-paste prompt per repository, with the exact commands.
4. **Fix** — non-destructive changes applied and pushed, audit note written.
5. **Ask** — destructive changes listed, explained, and left alone.

Step 5 is the whole point. A tool that deletes thirteen draft releases without asking is not an auditor, it is an accident with good intentions.

| First run, 2026-09-08 | |
|---|---|
| Repositories scanned | 15 |
| Repositories changed and pushed | 13 |
| Repositories created | 1 |
| Critical findings | 2 |
| Destructive actions queued for approval | 7 |

These numbers come from one run against one account. They record what happened; they are not a benchmark, and nothing here has been measured against any other tool.

## What It Looks Like In Use

```
| Repo        | Status   | Main problem                                               |
|-------------|----------|------------------------------------------------------------|
| Ghostlist   | CRITICAL | all 4 releases are drafts -> releases/latest 404           |
| ProcWitness | CRITICAL | all 14 releases are drafts -> installers 404 on 3 platforms|
| CodeXRay    | HIGH     | README clones srknzl/CodeXRay, a fork of this repo         |
| Runly       | LOW      | unreleased fixes in CHANGELOG; screenshot two versions old |
```

## Contributing

Open an issue before a pull request, so neither of us writes the same thing twice. Keep the pull request to one subject.

The repository language is English: code, commit messages, documents. Contributions are accepted under the project's own licence, inbound equals outbound. No CLA, no sign-off to remember.

If this saved you an afternoon, [sponsorship](https://github.com/sponsors/Teknesyum) keeps it maintained.

## License

AGPL-3.0-or-later — see [LICENSE](LICENSE).

<!-- signature -->
<div align="center">

<a href="https://github.com/sponsors/Teknesyum"><img src="assets/badge-sponsor.svg" alt="Support Teknesyum" height="38"></a>
&nbsp;
<a href="LICENSE"><img src="assets/badge-license.svg" alt="License AGPL-3.0" height="38"></a>

</div>
