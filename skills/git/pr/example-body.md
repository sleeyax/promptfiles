# Example body

Title: `feat(tasks): repeat tasks on a schedule`

The change and identifiers are invented.
It is a stacked PR that closes two issues and leaves one non-goal out, so every conditional part appears.

````markdown
> [!CAUTION]
> Stacked on #412. Merge #412 first, then change this PR's base to `main` before merging it.

## TL;DR

You can now make a task repeat.
In the task editor, a new **Repeat** field takes daily, weekly or monthly.

Before, people re-created the same task by hand every week.
They often forgot, and the old task kept its comments while the new one started empty.
Now, when you complete a repeating task, the app creates the next one for you.

The next task keeps the title, the labels and the checklist, with every checklist item unticked.
Its due date moves forward by one period:

```text
complete "Water the plants" (due Mon 3 Mar, repeats weekly)
  → mark it done
  → create a copy due Mon 10 Mar
      same title, labels and checklist
      checklist items unticked, no comments
```

## Merge danger

**Revert:** Partial

The migration adds a `repeat_rule` column to `tasks`. A revert leaves the column in place, and tasks created by a repeat stay as normal tasks.

**Blast radius:** Moderate

The task editor, `PATCH /tasks/:id` and the task-completion path change. Completing any task now runs the repeat check, so a defect there could block completion for every user. Lists, search and notifications do not change.

## Scope

Users can set a task to repeat daily, weekly or monthly, and completing it creates the next one.

Not in this PR:
- Custom rules such as "every second Tuesday". The issue keeps this as a later step.
- Repeating tasks in shared projects. Permissions for the copy are still undecided.

Closes #398
Closes #405

## Changes

- **Repeat field in the task editor:** a new dropdown under the due date sets the task to repeat daily, weekly or monthly. It is disabled when the task has no due date.
- **Completing a repeating task creates the next one:** the copy appears in the same list, due one period later.
- **`PATCH /tasks/:id` accepts `repeat`:** the value is `daily`, `weekly`, `monthly` or `null`. Other values return `422`.

## Design decisions

- **The next task is created on completion, not on a timer.** A timer would create tasks for people who stopped using the app. Agreed in the #398 thread.
- **A task due on the 31st repeats on the last day of shorter months.** The alternative, skipping those months, surprised every tester. *(made while implementing)*
- **Comments stay on the completed task.** The copy starts empty so old discussion does not look current. *(made while implementing)*

## Heads-up

- Run `pnpm db:migrate` after you pull. The task editor fails to load without the new column.

## Evidence

### Verification

- `pnpm verify` passes (lint, types, unit tests).
- New tests cover a weekly repeat, a monthly repeat from the 31st, and a task without a due date.
- Not run: the end-to-end suite. It needs the staging database, which is down.

### Screenshots

#### Task editor

**Before**

![Task editor with only a due date field](./before-editor.png)

**After**

![Task editor with a Repeat dropdown under the due date](./after-editor.png)

#### Next task after completion

![Task list showing the completed task and its new copy due one week later](./next-task.png)
````

- Without a stacked base, the callout is left out.
- A small PR has only TL;DR, Merge danger, Scope, Changes and Evidence.
- `### Screenshots` appears only when files were handed over.
