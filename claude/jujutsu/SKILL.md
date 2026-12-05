---
name: jujutsu
description: Use for any version-control work in a repo that uses Jujutsu (jj): starting work, committing with jj commit, splitting, conflicts, bookmarks, pushing, PRs. Never use git.
---

# Jujutsu (jj)

Standard jj semantics are assumed knowledge. This skill covers what an agent cannot work out from the tool itself: the permissions, the conventions, and the **commit workflow** this user works in.

A repository uses jj if `jj root` succeeds (there is a `.jj/` directory). If it does, never use `git` directly, even if a `.git/` directory is also present.

**Before you edit any code**, check the state of the working copy (see "1. Starting Work"). Do not start editing and sort the changes out afterwards.

---

## Command Constraints

`.claude/settings.json` denies these outright. Never plan a workflow around them. If one is truly needed, describe the command and let the user run it.

| Denied        | Why                                                                                 |
| ------------- | ----------------------------------------------------------------------------------- |
| `git` (all)   | Risks corrupting the jj state. `jj git ...` and `gh` are still allowed.             |
| `jj resolve`  | Opens the interactive merge editor. Resolve conflicts by editing the files instead. |
| `jj diffedit` | Opens the interactive diff editor.                                                  |
| `jj arrange`  | Opens an interactive TUI.                                                           |

### Never open an editor

Agents cannot drive interactive editors, so every command must be fully specified on the command line:

- `jj commit`, `jj split` and `jj squash`: never pass `-i` or `--tool`. Name paths (filesets) to select files. Hunk-level selection needs the diff editor, so hand that to the user.
- `jj commit`, `jj describe` and `jj split`: always pass `-m`.
- `jj squash`: if **both** the source and the destination have descriptions, jj opens an editor to merge them. Pass `-u` (`--use-destination-message`) to keep the destination's description, or `-m` to set one explicitly.

### Commands that prompt

These ask for confirmation every time, so save them for the end of a task rather than firing them mid-flow: `jj git push`, `jj bookmark delete`, `jj bookmark forget`, `jj bookmark track`, `jj bookmark untrack`.

---

## What jj Changes About the Workflow

- **No staging, no stash, no "unsaved changes".** Saving a file puts it in the working-copy commit (`@`) immediately. Never ask the user whether a change should be included; it already is. `jj commit` is how the work in `@` gets a description and is set aside, with a fresh empty `@` on top.
- **Bookmarks are not branches, do not follow `@`, and do not need to.** Leave them where they are while you work. Move one only when it is about to be used (see "5. Positioning a Bookmark").
- **Automatic formatting (`jj fix`).** If the project runs `jj fix` as a Stop hook, it reformats code across the mutable changes when a task finishes. If `jj diff` later shows formatting changes you did not make, accept them as long as they follow the project's rules.
- **Mistakes are recoverable.** `jj op log` lists every operation, and `jj undo` reverts the last one. Use these instead of trying to rebuild state by hand.

## Reading Output

- **Diffs:** always pass `--git` to `jj diff`, `jj show`, and `jj log -p`. Without it the output cannot accurately show file additions, deletions, renames, and permission changes, and your reading of the diff will suffer.
- **Suppressing snapshots:** every jj command snapshots the working copy, which can cause an operation-log conflict when another process is working in the same repository. Add `--ignore-working-copy` to purely read-only inspection: `jj log`, `jj diff`, `jj show`, `jj bookmark list`, `jj evolog`, and `jj op log`.
  - **Never add it right after creating, editing, or deleting a file.** That is exactly when the snapshot has to be recorded. Use `jj util snapshot` if you want a snapshot without running anything else.
- **Log format:** read `jj log`'s graph as-is for ordinary state checks. To extract values programmatically, add `--no-graph` and `-T`:

```bash
jj log --ignore-working-copy --no-graph -T 'change_id.short() ++ " " ++ description.first_line() ++ "\n"'
```

---

## The Commit Workflow

Edit files in `@`, then run `jj commit -m "<message>"`. That gives the work in `@` its description and starts a new empty `@` on top, ready for the next piece of work. To group related files, commit them by path in several commits instead of all at once.

### 1. Starting Work

1. Run `jj status` **without** `--ignore-working-copy`. This is the one exception to the snapshot rule: the user may have edited files since the last jj command, and skipping the snapshot would hide those edits.
2. Pick the case that matches:
   - **`@` is empty with no description:** work in it. Run nothing.
   - **`@` has a description but no diff:** someone has already named it, and `jj commit -m` would overwrite that name. Run `jj new` and work in the new `@`.
   - **`@` has a diff:** someone has uncommitted work in progress. Tell the user before you start editing. When you commit, name only your own files so their work stays in `@`. Ask if your files and theirs overlap.

### 2. Committing

Commit when a logical unit of work is complete and checked (it builds, tests pass). Read `jj diff --git` first so you know what you are committing.

```bash
jj commit -m "<message>"            # commit everything in @
jj commit -m "<message>" <path>...  # commit only the named files; the rest stays in the new @
```

- **Group by path.** When `@` holds more than one logical change, run several path-limited commits in sequence, one per group, so each commit holds related files. Commit the group that the others depend on first.
- If one file holds edits that belong in different commits, the split needs hunk selection. Commit it with the group it fits best, or hand that split to the user.
- Write messages in English, in Conventional Commits format.
- After committing, run `jj log --ignore-working-copy` to confirm the result, and `jj status` if you named paths, to see what is still in `@`.
- Before finishing a task, commit everything that belongs to it. Do not leave finished work uncommitted in `@`.

### 3. Fixing an Earlier Commit

- **Wrong message:** `jj describe -r <rev> -m "<new message>"`.
- **Forgot a file or need a follow-up fix:** make the edit in `@`, then move it into the commit it belongs to: `jj squash --into <rev> <path>...`
- To discard edits in `@`, use `jj restore <path>...` for specific files. Use `jj abandon` only on work that is yours and disposable, and tell the user what you discarded.

### 4. Splitting a Commit

If a commit has grown to cover two things, split it by file:

```bash
jj split -r <rev> -m "<message for the extracted part>" <path>...
```

Filesets keep it out of the diff editor, and `-m` keeps it out of the description editor. Hunk-level splits need the editor, so hand those to the user.

### 5. Positioning a Bookmark

Move a bookmark only when asked to push, or asked to open a PR with the push step left implicit. Otherwise leave bookmarks alone; a commit does not need one.

Never point a bookmark at `@`. After `jj commit` it is empty and has no description, and `jj git push` refuses a commit with an empty description. Target the newest ancestor of `@` that has both a diff and a description, and read it back before moving the bookmark:

```bash
jj log --ignore-working-copy --no-graph -r 'heads(::@ & ~empty() & ~description(exact:""))' -T 'change_id.short() ++ " " ++ description.first_line() ++ "\n"'
```

```bash
jj bookmark create <name> -r 'heads(::@ & ~empty() & ~description(exact:""))'   # the first time
jj bookmark move <name> --to 'heads(::@ & ~empty() & ~description(exact:""))'   # afterwards
```

**Do not use `jj bookmark advance`.** It takes its target from `revsets.bookmark-advance-to`, so the repository configuration decides where it lands, not the command you wrote. Spell the target out at the call site.

### 6. Resolving Conflicts

Edit the files with conflict markers directly, then confirm with `jj status` that the conflict is gone. Saving the file _is_ the resolution; there is no `git add` equivalent to run afterwards.

jj's conflict markers differ from git's: the `%%%%%%%` block is a diff against the base, written as `-`/`+` lines, while the `+++++++` block is the other side's content verbatim.

### 7. Syncing with the Remote

```bash
jj git fetch                    # fetch the latest state
jj git push -b <bookmark-name>  # publish the bookmark
```

---

## PR Creation Workflow

- The base is always `main` unless instructed otherwise. No confirmation needed.
- **Never squash commits together for a PR.** Each commit stays as-is so the history remains traceable.
- Make sure `@` holds nothing that belongs in the PR. Commit it first.
- Pass the title explicitly with `--title` in Conventional Commits format, taken from the description of the bookmark's lead commit. Do not rely on the title `gh` derives.

```bash
jj git fetch
jj log --ignore-working-copy
jj bookmark list --all --ignore-working-copy     # then position it (see above)
jj bookmark track <bookmark-name>@origin         # only if untracked
jj git push -b <bookmark-name>                   # skip if local and remote already match
gh pr create --base main --head <bookmark-name> --title "<type>: <summary>" --body "<body>"
```

---

## Troubleshooting

- **"The working copy is stale"**: a person and an agent worked in the repository at the same time, or an external tool changed files. Run `jj workspace update-stale`, then confirm with `jj status`.
- **Something went wrong:** check `jj op log --ignore-working-copy`, then `jj undo` (repeatable) to step back. Tell the user what you undid.
