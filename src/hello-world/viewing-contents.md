# Viewing the contents of your repository with `jj log`

<div class="revision" role="group" aria-label="Revised passage">

Let's look at our chain of changes.

```console
$ jj log
@  ywnkulko reader@example.com 2026-12-29 08:00:03 46b50ed7
│  (empty) (no description set)
○  puomrwxl reader@example.com 2026-12-29 08:00:02 7a096b8a
│  it's important to comment our code
○  yyrsmnoo reader@example.com 2026-12-29 08:00:01 ac691d85
│  hello world
◆  zzzzzzzz root() 00000000
```

Start at `@` and follow the line down. There's our comment, our first
program, and the empty root. Each step takes us to a parent. Try
`jj log -r @-`. Which one did you get?

I first thought of `@` as Git's `HEAD`. Close! In Git, `HEAD` tells
you what's checked out. That might be a commit from ten years ago.
In `jj` the edits you've saved and snapshotted are *in* a commit.
That's `@`. In a simple [colocated checkout](../advanced/colocated-repositories.md)
Git's `HEAD` will usually be a step behind, at `@-`.

The default display gives us a few clues.

| Mark | What to look for |
| --- | --- |
| `@` | Our working copy |
| `○` | An ordinary mutable commit |
| `◆` | An immutable commit. Try making a child to do more work here. |
| `×` | A conflict to investigate |
| `~` | More history was left out here |

`jj log` chooses a useful selection. To see all visible commits try
`jj log -r '::'`. In a big project you might be very happy to have
that pager back.

## How much typing is this going to involve?

With color on, take a look at the highlighted part of each ID. In
my example two change IDs start with `y`. Which one would `y` mean?
Exactly. `yw` picks out the first one and `yy` the other. `p` already
identifies the comment all by itself.

```console
$ jj log -r @
$ jj log -r @--
```

Try replacing each expression with your own short change ID. Use your
own prefixes throughout the book. Even a prefix that works today can
become ambiguous as the repository grows.

Okay. We've managed to find the comment. What did it actually say?

</div>
