# The obslog

If you're wondering what an "obslog" is, there's a small historical
wrinkle here. The command used to be called `jj obslog`. These days
it's `jj evolog`, short for "evolution log." What exactly is evolving?

Let's watch it happen. We're still in `recovery`, with an empty `@`
above the revert and one file, `goodbye.txt`.

```console
$ echo 'See you later!' > goodbye.txt
$ jj st
Working copy changes:
M goodbye.txt
Working copy  (@) : tsuvmsor fdb59c4a (no description set)
Parent commit (@-): nxwytvyt 336affab Revert "Say hello"
```

Hmm. A bit wordy.

```console
$ echo 'Bye!' > goodbye.txt
$ echo 'milk' > shopping.txt
$ jj st
Working copy changes:
M goodbye.txt
A shopping.txt
Working copy  (@) : tsuvmsor 6f0b9705 (no description set)
Parent commit (@-): nxwytvyt 336affab Revert "Say hello"
```

Look at those two `@` lines. Same change ID, different commit hashes.
There's the answer to our question. We've made two different versions
of *one change*. And now I want my first draft back. I do still need
the milk, though.

## Which version?

Try `jj log -r @`. How many commits did you get? Now try this.

```console
$ jj evolog -r @ -n 3
```

Here's mine with the dates and operation details left out.

```text
@  tsuvmsor    6f0b9705
│  (no description set)
○  tsuvmsor/1  fdb59c4a (hidden)
│  (no description set)
○  tsuvmsor/2  7bece7df (hidden)
   (empty) (no description set)
```

Read from the bottom up. The empty change became a change to our
goodbye, then we changed it again and added a shopping list. You
can check my story by putting `-p` on the command.

```console
$ jj evolog -r @ -n 3 -p
```

`jj diff -r @` compares our current files with the parent change.
The patch at the top of `jj evolog -p` compares the current version
with the previous version of *this* change. In the first diff we
replaced "Goodbye, world!" In the second we replaced "See you later!"

That `jj st` after the first edit was doing some real work for us.
Without a snapshot between edits, there might be no "See you later!"
for `jj` to find.

## Just the one file, please

Use the **commit hash** from the version you want. The change ID would
take us right back to the newest one. My earlier draft was `fdb59c4a`.
Let's read it before we replace anything.

```console
$ jj file show -r fdb59c4a goodbye.txt
See you later!
$ jj restore --from fdb59c4a goodbye.txt
$ jj file show goodbye.txt
See you later!
$ jj file show shopping.txt
milk
```

Don't miss that filename on `jj restore`. Leaving it off would restore
the whole tree from a time before we remembered to buy milk.

One last experiment. Run `jj evolog` again. Did we wind the change back
to `fdb59c4a`? We didn't! We made a fourth version with the goodbye from
one draft and the shopping list from another.

So now we have three logs. `jj log` shows us how changes build on each
other. `jj op log` shows us what happened to our repository. `jj evolog`
shows us the drafts of a particular change. Hidden versions can
eventually be garbage collected, so if there's work you want to keep,
recover it while you have it and give it a home in your project.

That's a whole lot of log output for two very small files. I wonder
if we can do something about that.
