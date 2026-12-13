---
name: pr
description: "Push the current branch and open or update its GitHub PR, with a description a reviewer can follow without reading the code. Use when the user asks to open, create or refresh a PR, or when finished work is ready for one. Defer to a PR skill that claims the repo by its owner or organisation."
argument-hint: "[hold: <reason>] [attach: <file>[#<alt>] …] [before: <file>[#<alt>] …]"
---

# pr

Pushes the current branch and opens or updates its GitHub PR.
Most reviewers read only the description, so the description is the main output.

## Arguments

One `key: <text>` per line, all optional:

| Argument | Meaning |
| -- | -- |
| `hold: <reason>` | open the PR as a draft, or keep it one |
| `attach: <file>[#<alt>]` | an image or video to show under `### Screenshots`; one per line |
| `before: <file>[#<alt>]` | the Before of the `attach:` file at the same position; one per line |

## Steps

### 1. Preflight

Every stop here names its reason, with nothing pushed.

- The branch is `git symbolic-ref --short HEAD`.
  A detached HEAD or the repo's default branch (`gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`) stops.
- `git status --porcelain --untracked-files=all` lists any path: stop and name every path.
  The working tree stays as it is; this skill never commits or stashes.
- Run `git fetch --prune origin`.
- **Base**: `git config agent-branch.<branch>.base` while that branch is on `origin`, else the default branch.
  A recorded base that exists only locally stops with `push <base> first`, since the PR cannot target it.
  On a re-run the open PR's current base wins.
- **Stacked**: the base is not the default branch and `gh pr list --head <base> --state open` finds a PR.
- **Behind**: `git rev-list --count HEAD..origin/<base>`.
  The branch is published as it is, without a rebase or merge, and the gate says so.
- **Open PR**: `gh pr list --head <branch> --state open --json number,url,isDraft,baseRefName,body`.
- **Push kind**: `new` (not on `origin`), `up-to-date`, `fast-forward` (`origin/<branch>` is an ancestor of HEAD) or `non-fast-forward`.
- More `before:` lines than `attach:` lines stops, naming the first unpaired file.

### 2. Verify

Find the repo's check command in this order: its AGENTS.md or CLAUDE.md, then its CI workflows, then `package.json` scripts, a `Makefile` or a `justfile`.
When it stays unclear, ask the user, offering the candidates and a skip.

Run it from the repo root on HEAD.
A failure does not stop the run: it decides draft or ready.
A failure only in test files the branch does not touch (`git diff --name-only origin/<base>...HEAD`) that pass when run on their own is a flake: run the command once more, and the second result counts.
Both runs go in `### Verification`.

### 3. Draft or ready

The first match wins:

1. An open PR that is already ready stays ready, whatever this run finds; a human may have marked it ready by hand.
   A failing verify goes in `### Verification` and the report.
2. `hold:` makes it a draft.
3. A skipped or failing verify makes it a draft.
4. Otherwise it is ready.

The user can flip the outcome at the gate.

### 4. Title and body

- **Title**: in the style of `git log --oneline -20`, Conventional Commits when the log shows no other style.
  The type is that of the main user-visible change: `feat` before `fix` before the rest.
  It carries no issue number.
- **Body**: write it (Body, below) into a temporary file from the whole branch against its base and the conversation.
  On a re-run, save the live body to a second file.
- Re-runs regenerate the title and the whole body and describe the PR as it stands, with no "Updated:" notes.
  Edits a human made to the body are overwritten, so the gate shows them first.

### 5. Gate

One prompt before anything is pushed, showing:

- the title and the body;
- draft or ready, with the reason;
- the base and where it came from (recorded, the open PR or the default branch), and the behind-base count when above 0;
- on a re-run, `diff -u <live file> <body file>`;
- for a `non-fast-forward` push: that the branch was rewritten since it was pushed, and a request to push with `--force-with-lease`.

The user publishes, asks for changes, or aborts.

### 6. Push and publish

1. Push by kind: `new` with `git push -u origin <branch>`, `fast-forward` with `git push`, `up-to-date` not at all, and `non-fast-forward` with `git push --force-with-lease origin <branch>` only once the user agreed.
   A lease that no longer holds is a stop.
   This skill never runs `--force`.
2. Run from the repo root, with one `--attach <file>[#<alt>]` per `before:` and `attach:` file:
   - No open PR: `gh pr create --base <base> --title <title> --body-file <body file> [--draft]`.
   - An open PR: `gh pr edit <number> --title <title> --body-file <body file>`, never a second PR.
     A draft that is now ready gets `gh pr ready <number>` after the edit.

## Body

In this order, with empty optional sections left out:

1. A `> [!CAUTION]` callout, only when stacked: ``Stacked on #N. Merge #N first, then change this PR's base to `<default branch>` before merging it.``
2. `## TL;DR`: the whole PR for a reader new to it.
   What changes for the reader, before and after with a concrete example, domain terms explained.
   No length cap.
3. `## Merge danger`: two verdicts, each label and each paragraph a block of its own, separated by blank lines:
   - `**Revert:** Clean`, `Partial` or `Irreversible`: whether a revert fully undoes the merge.
     `Clean` stands alone.
     `Partial` and `Irreversible` get one paragraph saying what stays behind: a migration, generated files, a removed or renamed API field, deleted or rewritten data, an external side effect (emails or webhooks sent, data synced to a third party).
     `Partial` is for what a follow-up can clean up, `Irreversible` for what nothing brings back.
   - `**Blast radius:** Contained`, `Moderate` or `Wide`: how much of the product a defect in the merge could reach.
     Always followed by a paragraph: what deploys; which pages, endpoints, jobs or modules it touches; what is explicitly unaffected.
4. `## Scope`: the intent in one or two sentences, from the issue or, without one, the PR's purpose.
   Then a `Not in this PR:` list of the non-goals a reviewer might otherwise flag as missing, each with its reason.
   Then one `Closes #N` line per issue in the same repo that the branch name, the commits or the conversation names and the PR completes.
5. `## Changes`: a changelog of what the product's reader notices; the repo decides who that reader is (app users or API consumers in an app, the caller or agent in tooling).
   One bullet per change, sorted by impact, led by a bold phrase, saying what behaviour changed from what to what.
   It names endpoints and screens, never functions or files, and has no bullets for tests or for refactors nobody can notice.
6. `## Design decisions` (optional): the decisions a reviewer would otherwise question, one bullet each with a one-line reason and the rejected alternative where there was one.
   A decision the agent took alone, with nothing in the issue or the conversation behind it, ends with `(made while implementing)`.
7. `## Heads-up` (optional): what someone pulling this must do or will notice.
8. `## Evidence`, always present:
   - A Before goes with a piece of evidence only when the change alters something a reviewer could already see before the PR, and the old state makes the difference clearer.
     With one, `**Before**` and `**After**` are paragraphs of their own, each above its evidence.
     Without one, the evidence stands alone with no label.
   - `### Verification`: each command and its result, then an explicit `Not run: …`.
     A fix's regression test with a Before: `**Before**` over a fenced block of only the failing lines from its red run, then `**After**` over the passing result.
     Nothing runs against the base to produce a Before.
   - `### Screenshots` (optional): only the files handed over as `before:` and `attach:`, referenced as `![<alt>](./<file>)` so `--attach` uploads them and rewrites the reference.
     One group per thing shown, under a short `####` caption: an `attach:` file with the `before:` file at its position as a Before and After pair, or on its own.
     This skill never captures screenshots or asks for them.
     On a re-run without new files, the live body's `### Screenshots` block carries over as it is.

A small PR comes down to TL;DR, Merge danger, Scope, Changes and Evidence.
The body leaves out the full spec, the issue's acceptance criteria and any attribution.

### Writing

Recommendations, not hard rules:

- English, plain words, written to "you", for a reader new to the area.
- STE-inspired (ASD-STE100): short sentences (aim for 20 words or fewer), active voice, one idea per sentence, one term per meaning, no idioms.
- Concrete before and after examples; identifiers in backticks; no hard wraps.
- When a change is about structure or flow, one small visual next to the text it supports: pseudocode, a call tree, a file or component tree, a Mermaid diagram, or a `diff` sketch of that shape.
  Only when it explains faster than prose; allowed in TL;DR and Changes.
- Scale with the PR.

[example-body.md](example-body.md) holds a full example body; read it for tone and detail.

## Report

The PR's URL, draft or ready with the reason, the verify result, and the behind-base count when above 0.
