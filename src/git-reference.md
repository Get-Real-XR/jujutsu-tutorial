# A Git user’s quick reference

If you've ever typed `git status` in the middle of this tutorial,
this page is for you.

`@` is your working-copy commit. `@-` means its parents. `@+` means
its children. Replace `REV`, `NAME`, `PATH`, `BASE` and `HASH` with
values from your own project. The examples use a shell that accepts
single quotes and a remote called `origin`.

## Starting and looking around

| What I'd do with Git | Where I'd start in `jj` |
| --- | --- |
| `git clone URL` | [`jj git clone URL`](sharing-code/joining.md) |
| Use an existing Git checkout | `jj git init --colocate` at its root |
| `git status` | `jj st` snapshots saved edits. `jj --ignore-working-copy log` reads the recorded history. |
| `git switch -c topic` | `jj new 'trunk()'` to start work. Give it a bookmark when you need a name. |
| `git diff` or `git diff --cached` | `jj diff` shows what `@` introduces. `jj diff -r REV` examines another patch. |
| `git show` | `jj show REV` |
| `git log --graph` | `jj log` or `jj log -r '::'` for all visible history |
| `git blame PATH` | `jj file annotate PATH` |
| `git log -p -- PATH` | `jj log -p PATH` |
| `git grep` | `jj file search -p PATTERN` |

## Putting commits together

| What I want | What I'd try |
| --- | --- |
| Finish this commit and start another | `jj commit -m "Describe the work"` or `jj describe` followed by `jj new` |
| Set aside unfinished work | Note the change ID, `jj new BASE`, then `jj edit REV` to return to the mutable change |
| Pick hunks like `git add -p` | [`jj split -i`](real-world-workflows/splitting.md) or `jj commit -i`. In a scratch child use [`jj squash -i`](real-world-workflows/the-squash-workflow.md). |
| Amend the current commit | Save your edits and run `jj st`. Use `jj describe` for the message. |
| Fix an earlier commit | `jj edit REV` or `jj squash --into REV` from a scratch change |
| Redistribute several edits | [`jj absorb`](advanced/simultaneous-edits.md), then `jj diff` to see what's left |
| Cherry-pick onto a different base | `jj duplicate REV -o BASE`. Find the new change in the log. |
| Move just one commit | [`jj rebase -r REV -o BASE`](branching-merging-and-conflicts/merging.md) |
| Move a change with its descendants | `jj rebase -s REV -o BASE`. Inspect `jj log -r 'REV::'` first. |
| Merge two lines of work | `jj new LEFT RIGHT -m "Merge the changes"` |
| See unresolved conflicts | `jj log -r 'conflicts()'` across history, `jj resolve --list` at `@` |

## Sharing and reviewing

| What I want | What I'd try |
| --- | --- |
| Update my view of a remote | `jj git fetch --remote origin` followed by `jj bookmark list --all-remotes` |
| Update my stack | [Inspect both ranges and rebase](sharing-code/updating-trunk.md) |
| Name work for the first push | `jj bookmark create NAME -r REV` |
| Bring a bookmark forward | `jj bookmark advance NAME --to REV` |
| Preview one branch update | `jj git push --remote origin -b NAME --dry-run`. Check the proposed movement before removing `--dry-run`. |
| Review an entire stack | `jj diff --from BASE --to NAME` with the actual starting revision |
| Review a rewritten patch | `jj interdiff --from NAME@origin --to NAME` |
| Hand a reviewer an exact version | [Snapshot and share a commit hash](advanced/handoffs.md), then `jj --ignore-working-copy show HASH` |
| Remove just a local name | `jj bookmark forget NAME`. [A deletion can propagate](sharing-code/bookmark-conflicts.md). |
| Test each change | [`jj run --ignore-changes -r 'trunk()..@' -- cargo test`](advanced/testing.md) in a trusted Rust project |

## Getting something back

| What went wrong? | Where to look |
| --- | --- |
| A file needs a few lines back | Inspect `jj diff PATH`, then `jj restore -i PATH` |
| I want a file from a particular commit | Read `jj file show -r HASH PATH` before `jj restore --from HASH PATH` |
| The last local operation was a mistake | [`jj undo` and `jj redo`](fixing-problems/undoing-mistakes.md) in a private repo after checking the operation log |
| Someone else is working in the repo too | `jj --ignore-working-copy op log` and [`jj op show ID`](fixing-problems/operation-log.md) before considering `jj op revert ID` |
| The mistake already shipped | [`jj revert -r REV -B @`](fixing-problems/reverting-changes.md) to insert an inverse before a new empty working copy |
| I need an older draft | [`jj evolog -p`](fixing-problems/obslog.md) |
| Two visible versions have the same ID | [Inspect the divergent change](fixing-problems/divergence.md) |

## A few more places to look

* Working in a very large checkout? Check `jj sparse list` and
  `jj sparse set --help`. Sparse patterns limit the paths present on
  disk in a workspace. `jj sparse reset` brings the full tree back.
* Looking for a release? Try `jj tag list`. Preview a single tag with
  `jj git push --remote origin --tag NAME --dry-run`.
* Working on a project that signs commits? Read its signing instructions
  and `jj sign --help` before publishing. Signing an existing commit
  changes its hash, so allow for that when handing out review hashes.

When in doubt, ask the version you installed. `jj help -k glossary`
is a good place to start. For a particular command, try
`jj rebase --help` or `jj bookmark --help`. And if you've already
forgotten whether it was `log`, `op log` or `evolog` you needed,
welcome to the club.
