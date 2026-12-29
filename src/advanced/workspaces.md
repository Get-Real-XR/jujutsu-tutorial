# Workspaces

Let's do a little experiment. Open a second terminal, change to the
directory with our `hello-world` project in it, and run `jj st` in
both terminals.

Same working copy, right? So if I run `jj edit` in the second terminal,
I've also changed the files that my editor has open in the first one.
This is a particularly exciting thing to discover halfway through
running a very long test suite.

I'd like two copies of the files. I'd also like to be able to `jj diff`
the work going on in the other copy. We can have both!

## A second working copy

In the first terminal, let's start writing down what our program prints
when we don't pass it any arguments. We'll leave it half done.

```console
$ jj new trunk -m "Write some documentation"
$ echo 'Hello, world!' > example.txt
$ jj st
Working copy changes:
A example.txt
Working copy  (@) : zwqkmmzt 5ba5e054 Write some documentation
Parent commit (@-): vknkkmxy 1f0a1d55 trunk | (empty) Merge greeting
```

Now let's check something on `trunk`. Pick a new directory *next to*
your project.

```console
$ jj workspace add --name check -r trunk ../hello-check
$ jj workspace list
check: ../hello-check znqwrlrs f460175a (empty) (no description set)
default (current): . zwqkmmzt 5ba5e054 Write some documentation
```

The name `check` is for `jj`. The directory `../hello-check` is for
us. When you tell `jj workspace add` to use `-r trunk`, it does the
equivalent of a `jj new trunk` over in the new directory.

What if we leave off `-r`? In 0.48 the default is the closest
immutable ancestors of our working copy, `heads(::@ & immutable())`.
That keeps workspaces from sharing unfinished history by accident.
You can configure it with `revsets.workspace-add`. To start from
your current parents explicitly, use `-r @-`. Here I want `trunk`
regardless of what else I'm editing.

In your **second** terminal, move over there.

```console
$ cd ../hello-check
$ jj st
The working copy has no changes.
$ cargo run --quiet
Hello, world!
Goodbye, world!
```

No `example.txt`! Let's give the second working copy something of its own.

```console
$ echo 'Goodbye, world!' > farewell.txt
$ jj describe -m "Say goodbye"
$ jj st
```

Now for the fun part. Back in your **first** terminal, without changing
directories, try this.

```console
$ jj diff --summary
A example.txt
$ jj diff -r check@ --summary
A farewell.txt
$ jj file show -r check@ farewell.txt
Goodbye, world!
```

We just read a file that doesn't exist in this directory. We didn't
have to commit and push it somewhere, or even fetch anything. Both
workspaces use the same repository.

```console
$ jj log -r 'default@ | check@ | trunk'
```

`@` means "the working-copy commit in *this* workspace." The longer
names, `default@` and `check@`, mean the same thing whichever directory
you're in. Try that log command in both places and watch the `@` in
the graph move.

One subtlety here. How did the first terminal know what was in the
second directory? `jj st` in the second terminal had already taken a
snapshot. Asking about `check@` from here doesn't go looking through
the other directory for more edits.

## Sharing a repository

If we create a bookmark in one workspace, we'll see it in the other.
The same goes for rewrites. Suppose I had started `check` on top of
my half-written documentation. Editing the documentation could rebase
the commit that `check@` points to. The tests over there would still
be running against the old files on disk!

Here's a handy question to ask before rewriting something. Substitute
the change you're about to edit for `default@`.

```console
$ jj --ignore-working-copy log -r 'default@:: & working_copies()'
```

Read that as "which working copies are on this change or any of its
descendants?" In our example only `default@` shows up. The two changes
are siblings. If someone else is working on a descendant, I'd make
a new child change for my fix and coordinate with them before rewriting
their history.

When a change in one workspace leaves another workspace's files behind,
`jj` calls the second workspace *stale*. If it's yours, stop anything
using those files, go to that directory and run `jj workspace update-stale`
when prompted. Check `jj st` and `jj log` afterwards. Edits you made
before the update may need reconciling. There's more in the
[working copy documentation](https://docs.jj-vcs.dev/latest/working-copy/#stale-working-copy).

## One working copy will do, thanks

We're done with our little experiment. In the **second** terminal,
run `jj st` one last time to pick up any last-minute edits. Check for
anything you want to keep that `jj` ignores, and leave that directory.
Close any editors or other programs using it too.

In the **first** terminal, let's give the goodbye change a name so
it's easy to find after `check@` goes away.

```console
$ jj bookmark create farewell -r check@
$ jj workspace forget check
$ jj workspace list
$ jj file show -r farewell farewell.txt
Goodbye, world!
```

The workspace is gone from the list. The directory is still sitting
there on disk. Once you've checked its contents, you can move
`hello-check` to the trash. Keep the original project directory around!
That's where the repository that our workspaces share lives.

That went pretty smoothly. What happens when somebody else is
working in the second directory while we edit the first one?
