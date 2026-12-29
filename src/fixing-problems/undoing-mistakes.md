# Undoing mistakes

I think two commits for two lines of text is a bit much. Let's put
them together. We're in the [little repository we just made](intro.md).

```console
$ jj squash -r @- -m "Say hello and goodbye"
$ jj log
@  tsuvmsor reader@example.com 2026-12-29 08:18:33 1336d690
│  (empty) (no description set)
○  tnmzosqr reader@example.com 2026-12-29 08:18:33 444f8d76
│  Say hello and goodbye
◆  zzzzzzzz root() 00000000
```

Why `-r @-`? Our working copy was empty. Squashing *that* into
"Say goodbye" wouldn't have accomplished a whole lot. We wanted to
squash "Say goodbye" into "Say hello."

Wait a minute. Our plan was to ship "Say hello" on its own. Now I'll
have to split these up again, remember which file went in which change,
type both descriptions back in...

```console
$ jj undo
$ jj log
@  tsuvmsor reader@example.com 2026-12-29 08:18:33 27525367
│  (empty) (no description set)
○  lorlmysw reader@example.com 2026-12-29 08:18:33 f7d5f928
│  Say goodbye
○  tnmzosqr reader@example.com 2026-12-29 08:18:33 0a00fe9d
│  Say hello
◆  zzzzzzzz root() 00000000
```

Or I could do that.

Take a look at the commit hashes. Compare them with the ones you got
at the start of the chapter. We got the very same commits back, right
down to our empty working copy.

## Wait, didn't we just run `jj log`?

Yes! And if `jj undo` undid the last *command* we typed, it would
have to somehow unprint a bunch of text from my terminal.

What we undid was the last *operation*. The squash changed the state
of our repository. Looking at the log right afterwards didn't. If we'd
edited a file in between, though, `jj log` could have taken a new
snapshot. That's a change to the repository too. When in doubt, check
`jj --ignore-working-copy op log -n 5` before deciding what to undo.

In this little repository, try changing your mind twice more.

```console
$ jj redo
$ jj log
$ jj undo
$ jj log
```

One change, then two again. Leave them separate for the next section.

You can keep going backwards with `jj undo` and forwards with `jj redo`.
Try the redo before doing more work. And remember how
[workspaces](../advanced/workspaces.md) share a repository? If other
people or processes are working in it, skip the trip backwards. Find
your particular operation in [the operation log](operation-log.md)
and check what it touched first.

One last wrinkle. Suppose I'd already pushed "Say hello" and somebody
else had fetched it. Undoing something on my laptop can't reach over
to their laptop and take the commit back. What should we do then?
