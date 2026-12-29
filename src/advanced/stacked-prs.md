# Stacked PRs

Our little program has said hello to the entire world for quite some
time now. I'd like it to say hello to *me*. Start in `hello-world`
after [landing the first PR](../sharing-code/updating-trunk.md#landing-our-first-pr),
on a fresh change above `trunk`. Check the output before editing.

```console
$ cargo run --quiet -- Ada
Hello, world!
Goodbye, world!
```

Well, that was rude.

I have two changes in mind. First, pull the code that makes the greeting
out into a function. Then, get a name from the command line and pass
it to the function. The first change is a refactoring. The second one
changes what the program does.

I'd like to ask you two questions. "Did I break anything moving that
code around?" and "What do you think of the new feature?" It'd be nice
if you could answer them one at a time. Let's make two pull requests.

There's one little problem. How do I call a function you haven't
agreed to add yet?

## One branch on top of another

In [the last section](simultaneous-edits.md) we went to some trouble to
start each branch from `trunk`. This time, we'll only do that once.
We'll use our Rust project again. You can do all the local parts of
this section without a GitHub account.

```console
$ jj new trunk -m "Give the greeting a name"
```

Keep the documentation above `main`. Replace everything starting at
`fn main()` with the following. I've inlined our little `print` helper.
The goodbye still has a job. In a moment, compare **both** lines of
output with the ones at the top of the page.

```rust
fn main() {
    println!("{}", greeting("world"));
    println!("Goodbye, world!");
}

fn greeting(name: &str) -> String {
    format!("Hello, {name}!")
}
```

```console
$ cargo run --quiet
Hello, world!
Goodbye, world!
$ jj diff
$ jj bookmark create greeting -r @
$ jj new -m "Read the name from the command line"
```

Notice the missing `trunk` in that last command. We're going to need
that function we just wrote! Change only `main` this time.

```rust
# fn greeting(name: &str) -> String {
#     format!("Hello, {name}!")
# }
fn main() {
    let name = std::env::args().nth(1).unwrap_or_else(|| "world".into());
    println!("{}", greeting(&name));
    println!("Goodbye, world!");
}
```

```console
$ cargo run --quiet -- Ada
Hello, Ada!
Goodbye, world!
$ cargo run --quiet
Hello, world!
Goodbye, world!
$ jj bookmark create greet-by-name -r @
$ jj log -r 'trunk..greet-by-name'
@  zlkvuovm reader@example.com 2026-12-29 08:20:04 greet-by-name 1d3d1f79
│  Read the name from the command line
○  qmvxqsmy reader@example.com 2026-12-29 08:20:04 greeting 5d4b04d3
│  Give the greeting a name
~
```

That's the whole stack. Kind of anticlimactic, huh? We've been making
stacks of changes since [Hello, world!](../hello-world/creating-new-changes.md).
We've just given two of the changes names.

## Two pull requests

Let's do the review ourselves first. Run these one at a time.

```console
$ jj diff --from trunk --to greeting
$ jj diff --from greeting --to greet-by-name
```

Does the second diff include the definition of `greeting` as an
addition? It shouldn't. Both sides of that diff already have it!

You can push both bookmarks to the local practice remote, or to
your own example repository on GitHub. We're using two branches
in the **same** repository as `trunk`. Check the dry run first.

```console
$ jj git push --remote origin -b greeting -b greet-by-name --dry-run
$ jj git push --remote origin -b greeting -b greet-by-name
```

On GitHub, pay particular attention to the two menus above the diff.
With a local remote, review the corresponding pairs with `jj diff`
as we just did, adding `@origin` to each bookmark name.

| Pull request | base | compare |
| --- | --- | --- |
| #1, the refactoring | `trunk` | `greeting` |
| #2, the new feature | `greeting` | `greet-by-name` |

See how `greeting` appears twice? That's the trick. If you accept
the default base of `trunk` for #2, you'll be asking someone to review
the refactoring all over again. I like to put a link to #1 in the
description of #2, too, so whoever reviews it knows which to read first.

## "Could you add a test?"

Sure! Oh, wait. The reviewer left that comment on the *first* pull
request. We've already written the second one. Here's where things
get fun.

```console
$ jj edit greeting
```

Open `src/main.rs`. The command line argument is gone. Good. Add this
at the bottom of the file.

```rust
# fn greeting(name: &str) -> String {
#     format!("Hello, {name}!")
# }
#[test]
fn greets_people_by_name() {
    assert_eq!(greeting("Ferris"), "Hello, Ferris!");
}
```

```console
$ cargo test
$ jj st
Rebased 1 descendant commits onto updated working copy.
Working copy changes:
M src/main.rs
Working copy  (@) : qmvxqsmy 762309a7 greeting* | Give the greeting a name
Parent commit (@-): qnntuvyv 1143e727 trunk | (empty) Merge first PR
$ jj log -r 'trunk..greet-by-name'
○  zlkvuovm reader@example.com 2026-12-29 08:20:05 greet-by-name* 99312fcb
│  Read the name from the command line
@  qmvxqsmy reader@example.com 2026-12-29 08:20:05 greeting* 762309a7
│  Give the greeting a name
~
```

Both commit hashes changed. Both change IDs stayed put. If you pushed
earlier, both bookmarks have a `*`. We've edited one file in one
change, and we now have **two** branches to push.

Before we do, where do you think the new test will show up?

```console
$ jj edit greet-by-name
$ cargo test
$ jj diff --from greeting --to greet-by-name
```

The test runs here too, but the diff only shows our changes to `main`.
I think this is the nicest part of the whole thing. The second reviewer
gets the benefit of the test without having to review it.

If something conflicted, [fix that](../branching-merging-and-conflicts/conflicts.md)
and run the tests again. For our two open PRs, we can check the proposed
updates and send them together.

```console
$ jj git push --remote origin -b greeting -b greet-by-name --dry-run
$ jj git push --remote origin -b greeting -b greet-by-name
```

## Landing the stack

If you skipped pushing altogether, leave the stack as it is and
continue to [workspaces](workspaces.md).

With our local server, play the maintainer again in `maintainer`.
Fetch, check that the lower change contains just the refactoring
and its test, and merge it. If you'd like to practice the
squash case instead, use `jj new trunk -m "Squash greeting PR"`
and `jj restore --from greeting@origin src/main.rs` in place of
the `jj new trunk greeting@origin` line. This works here because
we've checked the diff, the PR changes one file, and there's no
other new work on trunk.

```console
$ jj git fetch --remote origin
$ jj diff --from trunk --to greeting@origin
$ jj new trunk greeting@origin -m "Merge greeting"
$ cargo test
$ jj bookmark advance trunk
$ jj git push --remote origin -b trunk --dry-run
$ jj git push --remote origin -b trunk
```

Return to `hello-world`.

On GitHub, merge #1 first. Keep its branch around until you've checked
the base of #2. [Change the base](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-base-branch-of-a-pull-request)
of #2 to `trunk` if necessary. In either case, let's see what
actually landed.

```console
$ jj git fetch --remote origin
$ jj log -r 'trunk@origin..greet-by-name'
```

If the merge kept the original commit, you'll see just the command line
change. Check `jj diff --from trunk@origin --to greet-by-name`.
Only argument handling should be left. On GitHub check “Files changed”
on #2 as well. We can leave that PR open for the next exercise.

If GitHub **squashed** or rebased #1, you might be looking at *both* changes.
Even a squash of one commit can give you a different commit! Check
that the refactoring and test really did land. In this example, the
only thing we have left to move is the one commit for #2. Verify
`jj log -r 'greet-by-name::'` shows just that commit, with no other
workspaces depending on it, before running the following commands.

```console
$ jj rebase -s greet-by-name -o trunk@origin
$ jj diff --from trunk@origin --to greet-by-name
$ cargo test
$ jj git push --remote origin -b greet-by-name --dry-run
```

You should see just the argument handling again. Once you've checked,
repeat the push without `--dry-run`. If you were about to rebase
`greeting` too, take another look at that picture of the stack. We'd
be asking for a second helping of the change we just merged.
