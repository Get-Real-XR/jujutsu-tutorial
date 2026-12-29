# What anonymous branches are, and how to use them

When I first heard of "anonymous branches," I got very confused. Git models
branches as a pointer to a commit, and that pointer needs a name, so that's a
branch.

<div class="revision" role="group" aria-label="Revised passage">

Turns out I was thinking about two things at once. There's the
shape of our history and there's the name we give to part of it.
Let's draw the first one without bothering with the second.

</div>

## What is a branch, conceptually?

When two changes share the same parent change, we say that they are "branching,"
because the graph of commits would look like this:

```text

                     ┌───┐ ┌───┐
                 ┌───┤ F ◄─┤ G │
                 │   └───┘ └───┘
                 │
 ┌───┐  ┌───┐  ┌─▼─┐ ┌───┐ ┌───┐
 │ A ◄──┤ B ◄──┤ C ◄─┤ D ◄─┤ E │
 └───┘  └───┘  └───┘ └───┘ └───┘

```

<div class="revision" role="group" aria-label="Revised passage">

Both D and F have C as their parent. In Git you can make a commit
with a detached `HEAD`. A branch is one way to keep it reachable.
Tags and other refs can do that too, and a reflog can help you find
a commit you left behind. Unreachable objects may eventually be
garbage collected.

</div>

`jj` does not think about the world this way. Consider the diagram above: we
didn't name any of these branches, yet the diagram still made sense. There's not
really an inherent need to name our branches, just like there isn't an inherent
need to describe our changes. That said, it would be nice to know how to refer
to different branches, even if they're not named.

Let's see how this works.

## Creating two branches from the same commit

<div class="revision" role="group" aria-label="Revised passage">

Back in `hello-world`, check that `jj st` puts you at “only print
hello world.” Let's do two different things on top of it.

```console
$ jj new -m "add better documentation"
$ echo 'Run with cargo run.' > README.md
$ jj st
$ jj new @- -m "create hello and goodbye functions"
```

Where did the README go? We asked for a new change based on the
*parent* of the documentation change. Open the directory. No README.
Run `jj log` and find the change ID of the documentation. Try
`jj file show -r ID README.md` with that ID. There it is!

Let's edit `src/main.rs` to try out the functions:

</div>

```rust
/// A "Hello, world!" program.
///
/// This is the best implementation of this program to ever exist.

fn main() {
    print_hello();
    print_goodbye();
}

fn print_hello() {
    println!("Hello, world!");
}

fn print_goodbye() {
    println!("Goodbye, world!");
}
```

This is pretty silly, but we'll use it further along in the tutorial.

<div class="revision" role="group" aria-label="Revised passage">

```console
$ jj log -n 3
@  rxzunpos reader@example.com 2026-12-29 09:30:22 7adbfc76
│  create hello and goodbye functions
│ ○  tkummlkx reader@example.com 2026-12-29 09:30:21 ba4a23b8
├─╯  add better documentation
○  uzkqrtsm reader@example.com 2026-12-29 09:30:21 d1f23eb0
   only print hello world
~
```

</div>

We've got our two changes, and there's a fork in the road.

So if these branches don't have names, how do we tell them apart? Well, the
descriptions of their commits are right there. We can look at them and easily
tell which of the two we care about, and then use their change IDs to
distinguish between the two. Coming up with an extra name isn't inherently
helpful here. Of course, *sometimes* it can be, and that's why eventually we'll
talk about named branches. But the important thing to realize here is that you
only have to name branches where adding a name adds some sort of value.

## Getting a list of branches

Okay, but what if we had tons of branches? How would we be able to see them?
In this view, with only two, it makes sense, but what if we had way more?

<div class="revision" role="group" aria-label="Revised passage">

```console
$ jj log -r 'heads(all())'
```

Both changes show up. A head here is a visible commit with no visible
descendants other than itself. This includes named heads, too. We
haven't needed to name any yet.

But what is that `heads(all())` stuff? It's a *revset*, and it's
what we're going to talk about next.

</div>
