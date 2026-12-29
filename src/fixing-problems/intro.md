# Fixing problems

I've decided that "Hello, world!" was a mistake.

How do I undo it?

Well, did I accidentally squash two changes together a second ago?
Did somebody ship a release with that greeting in it six months ago?
Or did I have a much better greeting five minutes ago, and now I can't
remember what it was?

These all sound like "undo" to me. I want three very different things
to happen to my repository, though.

Let's make a tiny repository we can afford to mess up. Start outside
any of the projects we've been working on. Use a fresh directory and
keep this one to yourself, with just the one workspace. We'll use it
for the rest of this chapter.

```console
$ jj git init recovery
$ cd recovery
$ echo 'Hello, world!' > hello.txt
$ jj commit -m "Say hello"
$ echo 'Goodbye, world!' > goodbye.txt
$ jj commit -m "Say goodbye"
$ jj log
@  tsuvmsor reader@example.com 2026-12-29 08:18:33 27525367
│  (empty) (no description set)
○  lorlmysw reader@example.com 2026-12-29 08:18:33 f7d5f928
│  Say goodbye
○  tnmzosqr reader@example.com 2026-12-29 08:18:33 0a00fe9d
│  Say hello
◆  zzzzzzzz root() 00000000
```

Each `jj commit` described our work and made a new, empty change.
So `@` is empty, `@-` says goodbye, and `@--` says hello. The IDs
in your log will be different. That's fine. We'll use the `@`s and
`-`s as long as we can.

Here's a little cheat sheet in case you're reading this chapter because
you've *already* made a mistake.

| What would you like back? | Where I'd start |
| --- | --- |
| The way things were just before that squash | [Undoing mistakes](undoing-mistakes.md) |
| A version of the program without a change that shipped | [Reverting changes](reverting-changes.md) |
| A bookmark that moved several commands ago | [The operation log](operation-log.md) |
| One file from an earlier draft of the same change | [The evolution log](obslog.md) |
| A single change with two visible versions | [Divergence](divergence.md) |

A word of warning before we start. For `jj` to get your work back, it
has to have seen it at some point. Save your files and run `jj st`.
An unsaved editor buffer, an ignored file, and edits you type and erase
between snapshots are all excellent ways to keep secrets from `jj`.
