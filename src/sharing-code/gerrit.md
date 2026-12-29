# Using `jj` with Gerrit

<div class="revision" role="group" aria-label="Revised passage">

Suppose the reviewer on our first PR wanted to approve the comment
today and discuss the goodbye tomorrow. With Gerrit that's a pretty
ordinary thing to do. Each commit can be reviewed as its own change,
often called a CL. The next version of that same change becomes a new
*patch set*.

This is an alternative for readers with a configured Gerrit project.
There's no Gerrit server in our local Git exercise.

## Two kinds of change ID

You already know one of them. `jj` gives our work a change ID.
Gerrit uses a `Change-Id` trailer in the commit message to associate
the upload with a review on the same project and target branch.

If that trailer is missing, `jj gerrit upload` can generate one from
the Jujutsu change ID. There's a wrinkle. It's added to the uploaded
copy. The commit that comes back when the change lands can have a
different hash from the one on your machine. Recognize that situation?
We'll [try out divergence](../fixing-problems/divergence.md) later.

## What would get uploaded?

In a Gerrit checkout with the intended remote configured, substitute
your target branch for `main`. Start by fetching from the server
and reviewing the stack. Here the remote is named `origin`.

```console
$ jj git fetch --remote origin
$ jj log -r 'main@origin..@'
$ jj gerrit upload -r @ --remote-branch main --dry-run
```

How many changes did the dry run propose? Even with `-r @`, ancestors
missing from the remote can go along too. Every revision to be uploaded
must be mutable. If you see an unexpected ancestor, check your base
and remote before doing anything else.

To upload an approved selection to your review server, repeat the
last command without `--dry-run`. Edit the original change for the
next patch set. Keep its existing Gerrit trailer if it has one.
Inspect the preview again.

If you usually target the same branch in this checkout, you can set
`jj config set --repo gerrit.default-remote-branch main`.
The [Gerrit guide](https://docs.jj-vcs.dev/latest/gerrit/) also
shows how to generate trailers locally. For the next section, we'll
go back to working entirely on our own machine.

</div>
