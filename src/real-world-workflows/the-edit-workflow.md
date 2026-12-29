# The Edit Workflow

While I like the previous workflow, some people just don't. They use a workflow
that adds a different command, `jj edit`, along with a second new command,
`jj next`, as well as a new flag to `jj new`. Lots to learn!

The workflow goes like this:

1. We create a new change to work on our feature.
2. If we end up doing exactly what we wanted to do, we're done.
3. If we realize we want to break this up into smaller changes, we do it by
   making a new change before the current one, swapping to it, and making that
   change.
4. We then go back to the main change.

Let's see how to use `jj` this way.

## Create a new change to work on our feature.

<div class="revision" role="group" aria-label="Revised passage">

Our squash left us with an empty `@`. If we'd finished the previous
feature right in `@`, we'd use `jj new -m "only print hello world"`
to start the next one. Since our new change is already here, let's
just give it a description.

```console
$ jj describe -m "only print hello world"
Working copy  (@) now at: ootnlvpt bb06f041 (empty) only print hello world
Parent commit (@-)      : ywnkulko ed71bb54 print goodbye as well as hello
```

</div>

We are now ready to do some work.

Let's change our file to:

```rust
/// A "Hello, world!" program.

fn main() {
    println!("Hello, world!");
}
```

<div class="revision" role="group" aria-label="Revised passage">

Cool. We're done. In the best case, we're happy with this change, and we're done.
When we begin more work we start it with `jj new` and get to work.

Well, almost. The people who are going to miss that goodbye would
appreciate some better documentation. I'd like to add it in a separate
change, one they could keep even if they reject my brilliant feature.

</div>

What we want to do is make a new change before this one. So let's do that.

## Make a new change and edit it

Let's try this:

```console
$ jj new -B @ -m "add more comments"
Rebased 1 descendant commits.
Working copy  (@) now at: nmptruqn 30a1f33b (empty) add more comments
Parent commit (@-)      : ywnkulko ed71bb54 print goodbye as well as hello
Added 0 files, modified 1 files, removed 0 files
```

We have a new flag to `jj new`, `-B`. This says to create the new change
*before* the current one. That's exactly what we asked!

<div class="revision" role="group" aria-label="Revised passage">

The original change has a different parent now. That's a *rebase*.
Even if the edits overlap, `jj` can record a conflict in the child
and let us continue. We'll try that in the next chapter.

</div>

In the meantime, let's examine our log:

```console
$ jj log
○  ootnlvpt reader@example.com 2026-12-29 08:00:06 be40656e
│  only print hello world
@  nmptruqn reader@example.com 2026-12-29 08:00:06 30a1f33b
│  (empty) add more comments
○  ywnkulko reader@example.com 2026-12-29 08:00:04 ed71bb54
│  print goodbye as well as hello
○  puomrwxl reader@example.com 2026-12-29 08:00:02 7a096b8a
│  it's important to comment our code
○  yyrsmnoo reader@example.com 2026-12-29 08:00:01 ac691d85
│  hello world
◆  zzzzzzzz root() 00000000
```

Our new empty change is `@`. See our original change, `ootnlvpt`,
one step above it? Even though we rebased it on top of our current change, `nmptruqn`, the change ID
is the same. The commit changed from `bb06f041` to `be40656e`, though. The
change ID is stable, but we can keep track of how the commit changes over time.
Neat.

Anyway, now we can edit `@`. Let's change `src/main.rs`. When you first open
up the file, you'll see this:

```rust
/// A "Hello, world!" program.

fn main() {
    println!("Hello, world!");
    println!("Goodbye, world!");
}
```

Remember, this change is before the one where we removed the goodbye message,
so that has returned. Here's what we want to end up with:

```rust
/// A "Hello, world!" program.
///
/// This is the best implementation of this program to ever exist.

fn main() {
    println!("Hello, world!");
    println!("Goodbye, world!");
}
```

This is very silly. Regardless, we have finished. Let's see our current status:

```console
$ jj st
Rebased 1 descendant commits onto updated working copy.
Working copy changes:
M src/main.rs
Working copy  (@) : nmptruqn 90a2e97f add more comments
Parent commit (@-): ywnkulko ed71bb54 print goodbye as well as hello
```

<div class="revision" role="group" aria-label="Revised passage">

Another rebase. The comment is now part of the history of our
“only print hello world” change too. Let's check.

</div>

## Return to our main change

Now that we're done, we're going to go back to editing our original commit. To
do that, we could use `jj edit`, which is where this workflow gets its name from.
`jj edit` sets the working copy to the contents of a change, and now changes
you make will update that change.

<div class="revision" role="group" aria-label="Revised passage">

I could use `jj edit ootnlvpt` with the ID from *my* log. Here we
have exactly one child, so we can do this instead.

```console
$ jj next --edit
$ jj log -n 2
$ cargo run --quiet
Hello, world!
```

The comment is still there. The goodbye is gone. `jj prev --edit`
would go back to editing the parent. With more than one child I'd
look at `jj log` and pass the change ID I wanted to `jj edit`.

## Why the flag?

Let's try the other workflow for a moment. Note the ID of “only print
hello world” first.

```console
$ jj new
$ jj prev
$ cargo run --quiet
Hello, world!
Goodbye, world!
$ jj next
$ cargo run --quiet
Hello, world!
```

Draw an empty circle just above the change you want to look at.
That's our scratch change. With the default settings, plain `prev`
and `next` navigate relative to its *parent* and give us an empty
change on the result. In particular, `jj next` from the middle of
a stack may fail to find a suitable sibling. `jj next --edit` there
would edit a child directly.

Let's leave the scratch change and get back to the feature.

```console
$ jj edit @-
$ jj st
```

Check the change ID against the one you wrote down. We're back!
Next let's take apart a change that got a little bigger than we meant
it to.

</div>
