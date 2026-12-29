# Dealing with conflicts

When you're merging or rebasing, if your changes are incompatible with each
other, you may introduce a conflict. Conflicts are often regarded as painful
by users of version control systems. `jj` can't make that pain go away entirely,
but it can help a lot.

Let's deliberately introduce a conflict. First, we make a new change:

```console
$ jj new -m "remove goodbye message"
```

Replace `src/main.rs` with this.

```rust
/// A "Hello, world!" program.
///
/// This is the best implementation of this program to ever exist.

fn main() {
    print_hello();
}

fn print_hello() {
    println!("Hello, world!");
}
```

<div class="revision" role="group" aria-label="Revised passage">

Now let's work on a different idea based on the very same starting
point. I think we've written one too many printing functions.

```console
$ jj new @- -m "refactor printing"
```

Both calls have come back. Replace the file again.

</div>

```rust
/// A "Hello, world!" program.
///
/// This is the best implementation of this program to ever exist.

fn main() {
    print("Hello, world!");
    print("Goodbye, world!");
}

fn print(m: &str) {
    println!("{m}")
}
```

<div class="revision" role="group" aria-label="Revised passage">

What happens if we move the removal on top of the refactoring?

```console
$ jj log -n 3
$ jj rebase -r 'description(substring:"remove goodbye")' -o @
$ jj log -r 'conflicts()'
$ cargo run --quiet
Hello, world!
Goodbye, world!
```

We have a conflict. And the program runs! We're still editing
“refactor printing.” The conflict lives in its child. To really
drive this home, add a line just above `fn print` in the parent.

```text
// a function that prints a message
```

```console
$ jj st
$ jj log -n 3
```

Our child was rebased again. Still conflicted. Let's visit it.

## Reading both sides

```console
$ jj edit @+
$ jj resolve --list
src/main.rs    2-sided conflict
$ jj new --no-edit -m "Check this later"
$ jj log -r 'conflicts()'
```

A little mischief here. `--no-edit` made a new child without moving
us. The child inherited the conflict. How many times are we going to
have to fix this?

Open `src/main.rs`. Here's part of my file, with the labels shortened
and some of the function bodies left out.

```text
<<<<<<< conflict 1 of 1
+++++++ "refactor printing" (rebase destination)
    print("Hello, world!");
    print("Goodbye, world!");
    …
%%%%%%% diff from: "add better documentation" (parents of rebased revision)
\\\\\\\        to: "remove goodbye message" (rebased revision)
     print_hello();
-    print_goodbye();
    …
>>>>>>> conflict 1 of 1 ends
```

The plus signs introduce a snapshot. The percent signs and backslashes
introduce the old and new ends of a patch. Read the minus line. We
wanted to remove a call to a function that no longer exists! What
would that instruction mean with our new printing function?

## Resolving the conflict

Edit the file directly, or use `jj resolve --tool :editor src/main.rs`
to open it in your configured editor. Keep the new helper and its
comment. Remove the goodbye and all the markers. Here's my entire file.

</div>

```rust
/// A "Hello, world!" program.
///
/// This is the best implementation of this program to ever exist.

fn main() {
    print("Hello, world!");
}

// a function that prints a message
fn print(m: &str) {
    println!("{m}")
}
```

<div class="revision" role="group" aria-label="Revised passage">

```console
$ jj st
$ jj diff
$ jj log -r 'conflicts()'
$ cargo run --quiet
Hello, world!
```

The diff against the refactoring should remove just one call. Both
conflicts are gone. Fixing the parent automatically rebased the child.
That's one of my favorite answers to “how many times?”

For a complicated resolution I like the other route suggested by
`jj`. Start a new child on the conflicted commit, fix the file there,
inspect `jj diff`, then `jj squash` the resolution into the parent.
We've already resolved ours, so there's no need to do it again.

Check that our one child is still the empty “Check this later”
experiment and nobody depends on it. Let's leave ourselves right on
“remove goodbye message.”

```console
$ jj log -r '@+::'
$ jj abandon @+
$ jj log -n 2
```

Next we're going to share this work with somebody who uses Git.
We're finally going to have to come up with a name.

</div>
