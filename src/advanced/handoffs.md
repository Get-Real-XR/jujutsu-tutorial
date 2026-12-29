# Working with a coding agent

“I reviewed it.”

“Great! I just changed it.”

Which version did I review?

Let's try this ourselves. You'll play both parts. No agent software
is required. We'll give the second writer their own directory,
review a particular version of their work, and then deliberately get
one of our working copies out of date.

## A job small enough to explain

Our program needs a file documenting its output. Start in a fresh
directory outside the other exercises.

```console
$ jj git init handoff
$ cd handoff
$ echo Hello > greeting.txt
$ jj commit -m "Say hello"
$ jj workspace add --name docs -r @- ../handoff-docs
$ jj workspace list
```

The two empty changes are siblings. We chose the base explicitly.
In a team repository we could have used a freshly fetched
`main@origin` or a particular commit we agreed on.

Here's the entire assignment I'd give the other writer.

> Work in `handoff-docs`. Put the contents of `greeting.txt` in
> `example.txt`. Check that the two files match. Tell me which
> commit you checked. Leave the shared bookmarks alone.

In the **second terminal**, starting in `handoff`, play the agent.

```console
$ cd ../handoff-docs
$ jj describe -m "Document the greeting"
$ echo Hello > example.txt
$ diff greeting.txt example.txt
$ jj status
$ jj log --no-graph -r @ -T 'commit_id ++ "\n"'
```

Copy the long hexadecimal hash. Use it in place of `HASH` below.
Save and snapshot in the directory where the work happened. My
terminal can't snapshot your editor for you.

## Which one did I review?

Back in **handoff** try these without picking up any incidental
edits in your own directory.

```console
$ jj --ignore-working-copy show HASH
$ jj --ignore-working-copy diff -r docs@
$ jj --ignore-working-copy file show -r HASH example.txt
Hello
```

`docs@` told us where to look. The commit hash tells us precisely
what we read. The change ID is handy for following later drafts.
For a bigger stack, record the base hash too and compare the whole
range with `jj diff --from BASE --to HASH`.

Keep the reviewed commit available while the review is in progress.
In **handoff-docs** make the next edit in a child.

```console
$ jj new -m "Explain the example"
$ echo 'See example.txt' > README.md
$ jj status
```

Back in **handoff**, compare the lists.

```console
$ jj --ignore-working-copy file list -r HASH
$ jj --ignore-working-copy file list -r docs@
```

Only the second list has the README. That's the answer to our
opening question. If I need to approve the README too, I need
another look.

## Let's make a stale workspace

In **handoff** take a look at the descendants of the change we'd
like to edit.

```console
$ jj --ignore-working-copy log -r '@-:: & working_copies()'
```

Both workspaces! In a real project I'd stop here and talk to the
other writer, or put my fix in a new child. The check tells us
who depends on this change right now. It doesn't lock the repository.

In this experiment both terminals are ours. Save and run `jj st` in
**handoff-docs** and stop any programs using those files. Leave that
terminal idle. In **handoff** let's deliberately change the shared
parent by squashing a correction into it.

```console
$ echo 'Hello again' > greeting.txt
$ jj diff
$ jj --ignore-working-copy log -r '(@ | @-):: & working_copies()'
$ jj squash
$ jj file show -r docs@ greeting.txt
Hello again
```

In **handoff-docs**, read the actual file before doing anything else.

```console
$ cat greeting.txt
Hello
$ jj status
```

I got a stale working copy error. In the repository the correction
has already reached the docs branch. On disk we're still saying
“Hello.” In the stale workspace, after checking for any unsaved
edits, follow the hint.

```console
$ jj workspace update-stale
$ jj status
$ jj log -r 'conflicts() | divergent()'
$ cat greeting.txt
Hello again
$ diff greeting.txt example.txt
```

That last check *should* fail. We fixed the stale files. We still
have a documentation bug! In **handoff-docs** run `jj new -m "Update the example"`,
copy the new greeting into `example.txt`, and repeat the test and
snapshot. Give the reviewer the new hash. If you find unexpected
versions, inspect [divergence](../fixing-problems/divergence.md)
before combining anything.

## Whose undo would that be?

From either directory look at `jj --ignore-working-copy op log -n 8`.
Can you find operations from both? That's why I'd avoid `jj undo`
here. Inspect a particular operation with `jj op show ID`. When you
need to reverse it, check with anyone affected and use
[`jj op revert ID`](../fixing-problems/operation-log.md) for that
operation. It can still affect more than one workspace.

When the writer has finished and left the directory, you can keep
the reviewed work with `jj bookmark create docs-example -r docs@`
in **handoff** and follow the [workspace cleanup](workspaces.md#one-working-copy-will-do-thanks)
from the last section. Only retire a workspace you own, and check
for ignored files before moving its directory to the trash.
