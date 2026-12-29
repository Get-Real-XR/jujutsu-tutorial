# Working on all of your branches simultaneously

I think this is one of the first things I saw about `jj` that made me go "wait,
WHAT?!?" I was asking questions on the `jj` Discord, and one of the developers,
[Austin](https://github.com/thoughtpolice), mentioned that

> Also. I can rebase all my branches simultaneously too.

<div class="revision" role="group" aria-label="Revised passage">

Let's try that. We'll do it with two branches. I have enough trouble
remembering what I'm doing on one.

## Two independent changes

Make a new practice repository outside `hello-world`. We'll play the
role of upstream ourselves, so no network or open PRs are needed.

```console
$ jj git init cards
$ cd cards
$ echo 'Postcards' > README.md
$ jj describe -m "Start a collection"
$ jj bookmark create trunk
$ jj new trunk -m "Greetings"
$ echo Hello > greeting.txt
$ jj bookmark create greetings
$ jj new trunk -m "Departures"
$ echo Bye > goodbye.txt
$ jj bookmark create departures
$ jj file list
```

Where's `greeting.txt`? Of course. It's on the other branch. I'd
like to work with the pair of them.

```console
$ jj new greetings departures -m "Try both"
$ jj bookmark create trial
$ jj file list
$ jj new
```

That last `jj new` gives us a scratch change above the merge, just
like in the squash workflow. `trial` is for us. If these were two
PRs we'd only send `greetings` and `departures` for review.

## Who gets which edit?

```console
$ echo Hi > greeting.txt
$ echo Goodbye > goodbye.txt
$ echo 'Hi, Ada!' > example.txt
$ jj diff --summary
$ jj --ignore-working-copy log -r '(greetings | departures):: & working_copies()'
```

Only our own working copy should turn up. Now, if I asked *you*
which branch the word “Hi” belongs to, how would you decide?

```console
$ jj absorb
$ jj op show -p
$ jj diff --summary
A example.txt
```

`jj absorb` looks for the closest mutable ancestor responsible for
each edited line. We changed two lines, one from each branch. Both
changes went home. The new file didn't have a previous author, so
it stayed here. An ambiguous edit can stay behind too.

The operation already happened when we ran `absorb`. `jj op show -p`
lets us review it afterwards. For a more selective pass you could
use `jj absorb -i` or `jj absorb greeting.txt`. If you want to spell
out the defaults, quote the revset in `jj absorb -f @ -t 'mutable()'`.

I'm pretty sure that example goes with the greeting. Let's put it
there.

```console
$ jj diff
$ jj squash --into greetings example.txt
$ jj diff -r greetings --summary
A example.txt
A greeting.txt
$ jj diff -r departures --summary
A goodbye.txt
$ jj log -r 'trunk..trial'
```

When we rewrote the two parents, the merge was rebased too. You
can see both results in the working directory. We haven't put a
copy of the greeting on the departures branch.

## Meanwhile, upstream

Let's give `trunk` a new file. Remember, this particular `trunk`
is just a local bookmark in our little practice repo.

```console
$ jj new trunk -m "Add a guide"
$ echo 'Use a stamp.' > guide.txt
$ jj bookmark advance trunk
$ jj edit trial
$ jj log -r 'roots(trunk..@)'
```

We have a fork and a merge. The arrows in this drawing point from
older work toward newer work.

```text
         greetings -----.
        /                \
start -+-- departures ---- trial (@)
        \
         guide (trunk)
```

`trunk..@` asks for everything leading to our trial that isn't
already on trunk. `roots` picks the changes with no ancestors
*in that set*. A root doesn't need children. A one-commit branch
all by itself would be both a root and a head.

Our two roots should be “Greetings” and “Departures.” We're going to
move both, along with everything that depends on either of them.
Have a good look at what's included.

```console
$ jj log -r 'roots(trunk..@)::'
$ jj --ignore-working-copy log -r 'roots(trunk..@):: & working_copies()'
```

We should have exactly three changes to move and one working copy,
ours. If you see someone else's work, stop and coordinate with them.

```console
$ jj rebase -s 'roots(trunk..@)' -o trunk
Rebased 3 commits to destination.
$ jj log -r 'trunk::'
$ jj file show guide.txt
Use a stamp.
```

```text
                    greetings -----.
                   /                \
start -- guide ---+-- departures ---- trial (@)
         trunk
```

One command. Two branches. One merge. We still have two independent
changes to review. This is the bit that made me go “wait, WHAT?!?”

`-s` accepts multiple roots. Older tutorials may show the removed
`all:` prefix. Leave it off. If you'd like the command to fail unless
there are exactly two roots, put `exactly(roots(trunk..@), 2)` in
the quotes instead. Check the descendants either way.

## What do we do with the merge?

We can keep `trial` and use it again tomorrow. Check `jj diff -r trial`
for any work that exists only in the merge before deciding to discard
anything. If you just want to stop calling it `trial`, use
`jj bookmark forget trial`. That leaves the history alone.

When one of the real PRs lands, [inspect what merged](../sharing-code/updating-trunk.md#landing-our-first-pr)
before moving the others. A divergent change deserves a comparison,
even if it's an inconvenient color in your log.

We've been going to quite a bit of trouble to keep the branches
independent. Next we're going to make one that absolutely needs
the other. Return to `hello-world`.

</div>
