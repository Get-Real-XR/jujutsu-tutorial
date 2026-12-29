# Colocated repositories

Here's a small puzzle. I made a change with `jj`, gave it a description,
and looked at it with `jj log`. Then I ran `git log` in the very same
directory. My commit wasn't there.

So I made an *empty* change, and there it was.

Let's try it. Start in a fresh directory outside our other examples.
You need both `git` and `jj` installed for this one.

```console
$ jj git init --colocate together
$ cd together
$ echo 'Hello, world!' > greeting.txt
$ jj commit -m "Say hello"
$ jj git colocation status
```

`jj commit -m` here is shorthand for describing the current change
and making a new one on top of it. We have an empty `@` and a parent
that says hello.

`jj git colocation status` should tell you that the workspace is
colocated with Git. Look for a `.jj` directory and a `.git` directory.
The two tools share a working directory and Git's object database.
These days `jj git init` and `jj git clone` colocate by default. I
spelled it out in case you've changed the default.

## The missing commit

```console
$ echo 'Hello, Ada!' > greeting.txt
$ jj describe -m "Greet Ada"
$ jj log -n 2
@  vpxluosz reader@example.com 2026-12-29 08:18:51 fb2f7a3f
│  Greet Ada
○  snzzvkwk reader@example.com 2026-12-29 08:18:51 d25f8d73
│  Say hello
$ git log -1 --oneline
d25f8d7 Say hello
```

Okay, where's "Greet Ada"? Try asking Git about that commit by hash.
Use the hexadecimal ID at the right of *your* `@` line.

```console
$ git log -1 --oneline fb2f7a3f
fb2f7a3 Greet Ada
```

Git knows about the commit! So why didn't it show it to us?

`git log` starts at `HEAD`. In this simple, single-parent case, `jj`
puts Git's `HEAD` at `@-`. Take a second to think about what would
happen if it put `HEAD` at `@` instead. Every time `jj` took a snapshot,
the files on disk would agree with Git's current commit. What would
`git diff` show us then?

```console
$ git status --short --branch
## HEAD (no branch)
 M greeting.txt
$ git diff -- greeting.txt
$ jj diff --git greeting.txt
```

Both diffs show "world" turning into "Ada." Git sees an edit to a
tracked file since `HEAD`. Jujutsu sees the difference between `@-`
and `@`. Even the detached `HEAD` is intentional here. We can work on
an anonymous branch just fine.

Let's finish the trick.

```console
$ jj new
$ git log -1 --oneline
fb2f7a3 Greet Ada
$ git status --short --branch
## HEAD (no branch)
```

No files changed on disk. "Greet Ada" became the parent of our empty
working copy, so that's where Git's `HEAD` went.

## What about my existing Git checkout?

If you'd like to experiment, make a fresh Git clone of a project and
run `jj git init --colocate` at its root. Look at `jj log`, `jj bookmark
list --all-remotes` and `git status`. You can keep using tools that
expect to find a Git repository, like an editor's Git integration.

I find it easiest to pick one tool to do the writing for any particular
task. For instance, if you're halfway through an interactive Git rebase,
finish it before switching to `jj`. And if you're used to carefully
staging individual hunks with `git add -p`, remember that `jj` takes
snapshots of the working copy. A selection in Git's index doesn't
tell `jj` which edits you want in your change. Try `jj split` for that.

If you'd prefer to keep Git's working directory machinery out of the
picture, you can start a new project with `jj git init --no-colocate`.
It still uses Git for storage, and `jj git fetch` and `jj git push`
still work. The [Git compatibility guide](https://docs.jj-vcs.dev/latest/git-compatibility/)
has the details.

## What would a Git user see?

We're back in `together` with “Greet Ada” at `@-`. Git thinks our
working directory is clean. Will someone who clones this directory
have a branch pointing to Ada?

```console
$ git branch --contains HEAD
$ jj bookmark create welcome -r @-
$ git branch --contains HEAD
$ git log -1 --oneline welcome
$ git clone --branch welcome . ../git-reader
$ git -C ../git-reader show HEAD:greeting.txt
Hello, Ada!
```

The first list was empty for me. Creating the bookmark gave Git
a branch to follow. The fresh Git checkout has our greeting.
It doesn't have the local `jj` operation log. Before moving back to
Git, check every line of work you'd like to keep and hang onto the
original repository until you've verified your copies.

One more experiment before we get into fixing mistakes. Does our
program have to work in *every* commit?
