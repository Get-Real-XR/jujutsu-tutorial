# Configuring `jj`

I tend to discover configuration options in one of two ways. Either
I'm annoyed enough about something to go look it up, or somebody
shows me their terminal and I say "How'd you get it to do *that*?"

Let's do one of each.

## Where did that setting come from?

If your log is long enough, `jj` can open a pager so you can scroll
through it. Maybe that makes you very happy. Maybe you keep typing
`q` at a shell prompt because you've forgotten whether you're in the
pager. Let's find out what `jj` thinks about all this.

I'm starting with the default setting here. If you turned off the
pager back when we [first tried `jj st`](../hello-world/viewing-the-current-status.md),
you'll see `never` where I see `auto`.

```console
$ jj config get ui.paginate
auto
$ jj --config 'ui.paginate="never"' log
$ jj config get ui.paginate
auto
```

`--config` tried the setting for just that one command. With our tiny
log you might not see any difference at all. Try replacing `log` with
`config get ui.paginate` in the middle command to catch it in the act.

For something more permanent, we have a choice to make.

| Where should it take effect? | Flag |
| --- | --- |
| Everywhere I use `jj` as this user | `--user` |
| In my local copy of this repository, including its other workspaces | `--repo` |
| Just in this workspace | `--workspace` |

Let's experiment in our little `recovery` repo. If you've already set
this key there, leave it alone and just follow along. Otherwise try
this.

```console
$ jj config set --repo ui.paginate never
$ jj config get ui.paginate
never
$ jj config list --include-defaults --include-overridden ui.paginate -T builtin_config_list_detailed
```

On my machine the last command shows the default value, commented
out, then `never` along with the file it came from. If you had a
user setting too, you'd see it there. A workspace override could
even explain why you're still getting a pager.

```console
$ jj config path --repo
$ jj config unset --repo ui.paginate
$ jj config get ui.paginate
```

Why `unset` instead of setting it back to `auto`? Suppose I change
my user setting tomorrow. I'd like this repository to pick up that
change too. Leaving a more specific setting in place would hide it.

`jj config path` is worth remembering. The file you get from `--repo`
is local to you. Committing your project doesn't inflict your paging
preferences on everyone you work with.

## Teaching `jj` a new word

In the [revsets section](../branching-merging-and-conflicts/revsets.md)
we promised we'd eventually get around to naming our own revsets.
Well, here we are!

```console
$ jj log -r 'ancestors(@, 3)'
```

In our little straight line of history, that shows `@`, its parent,
and its grandparent. The `3` counts generations, including the one we
start on. If we were on a merge we could see more than three commits.
Imagine a merge, its two parents, and their common parent. That's
three generations and four commits.

Let's give that expression a name. I'll use `nearby()`. Pick a
different name if you've already got one of those.

```console
$ jj config set --repo 'revset-aliases."nearby()"' 'ancestors(@, 3)'
$ jj log -r 'nearby()'
$ jj diff -r 'nearby()' --summary
M goodbye.txt
A shopping.txt
```

That last command is my favorite part. We've taught *every* command
that takes a revset what `nearby()` means. The `@` gets evaluated each
time we use it, so the set of changes follows us around as we work.

If you're wondering about all those quotation marks, try
`jj config edit --repo`. The file is written in [TOML](https://toml.io/).
The setting we just added is equivalent to this.

```toml
[revset-aliases]
"nearby()" = "ancestors(@, 3)"
```

The double quotes around `nearby()` are for TOML, because of the
parentheses. The single quotes in the command are for the shell, so
the double quotes make it all the way through to `jj`.

## Teaching `jj` a new command

I said we'd be able to type `jj nearby`. We still have an awful lot
of punctuation to get rid of.

```console
$ jj config set --repo aliases.nearby '["log", "-r", "nearby()"]'
$ jj nearby
$ jj nearby --summary
```

A command alias is a list of arguments. When we type `jj nearby`,
`jj` substitutes `log`, `-r`, and `nearby()` for `nearby`. Anything
extra we type goes on the end. You can see why we needed both names.
One is a command. The other is an expression we can pass to a command.

You can see the two settings with `jj config list --repo`. If you
want to use these aliases in other projects, you can define them at
the user level instead. The [configuration guide](https://docs.jj-vcs.dev/latest/config/)
has plenty more things to try.

## Where did you find all that?

Try these when an example looks different on your machine.

```console
$ jj help -k revsets
$ jj help -k filesets
$ jj help -k templates
$ jj config list --include-defaults ui.paginate
```

The first three give you the manuals that came with your version.
The last one shows you a particular setting. Leave off `ui.paginate`
to browse the rest.

We've got the right changes, but the output still takes up half my
terminal. Let's do something about those timestamps.
