# One change became three

I've fixed a typo, written a test for it, and happened to notice
some terrible formatting in the README. And I've done all three
things in the same change. How much of my afternoon have I ruined?

Let's find out. We'll use a separate little repository. Start in
the directory containing `hello-world`, one level above it.

```console
$ jj git init proofreading
$ cd proofreading
$ echo Helo > message.txt
$ echo '#Greeting' > README.md
$ jj commit -m "Write a greeting"
$ echo Hello > message.txt
$ echo Hello > expected.txt
$ echo '# Greeting' > README.md
$ jj describe -m "Tidy the readme"
$ jj diff --summary
M README.md
A expected.txt
M message.txt
$ diff expected.txt message.txt
```

Did you catch `jj commit` in there? We described the greeting and
started a new empty change in one step. For that whole-change commit
we could have used `jj describe -m "Write a greeting"` and `jj new`.

And there at the end we have a very small test! `diff` will complain if the greeting doesn't
match. Let's give the fix its own commit.

```console
$ jj split -m "Fix the typo" message.txt
$ jj log -n 2 --summary
```

The selected file stayed in the original change. The remaining
edits got a *new* change on top of it. That's where `@` is. I gave
the first part a description with `-m`. The remaining part kept
“Tidy the readme.” It's getting more accurate by the minute.

```console
$ jj split -m "Check the greeting" expected.txt
$ jj log -n 3 --summary
```

Read the log from the bottom up.

```text
Fix the typo         M message.txt
Check the greeting   A expected.txt
Tidy the readme      M README.md       @
```

What if both edits are in the *same* file? Try adding a heading and
a paragraph to the README in a fresh `jj new -m "Add a paragraph"`.
Use `jj split -i -m "Add a heading"` and select just the heading.
Compare `jj diff -r @-` and `jj diff`. `jj diffedit -r @-` lets you
revisit the patch in the earlier change. Check the child afterwards,
since editing a parent can rebase it.

## Does the README depend on the test?

I can't think of any reason it should. Let's try the other shape,
starting from the original misspelling. This works whether or not
you tried the extra paragraph.

```console
$ jj new 'description(substring:"Write a greeting")' -m "Tidy separately"
$ echo Hello > message.txt
$ echo '# Greeting' > README.md
$ jj split --parallel -m "Fix separately" message.txt
$ jj log -r '@-+'
```

That's a funny looking argument. Start at `@`, go down to its parent
with `-` and ask for *all* the children with `+`. You'll see the
first fix from our original experiment too. Look at the parents of
“Fix separately” and “Tidy separately.” They're siblings.

```text
ordinary split                 parallel split

base -- fix -- tidy            base -- fix
                                   `-- tidy
```

## What if I've already made the commits?

Find “Check the greeting” and “Tidy the readme” in the first stack.
The test needs the fix. The README doesn't need the test. Pick
the change IDs for the test and the README, in that order, and
substitute them for `TEST` and `TIDY` in `jj log -r 'TEST::TIDY'`.
You should get exactly those two changes.

If you'd like them to be siblings, inspect `jj log -r 'TEST::'`
first. In this private exercise, try `jj parallelize 'TEST::TIDY'`
and look at `jj log` again. The two changes now share the typo fix
as their parent. If you did the optional paragraph exercise, look
at its parents too. It still depends on *both* changes.

For a more hands-on way to rearrange a stack, try `jj arrange`
with the revisions you want to work on in a practice repo. Check
the resulting graph and diffs. A passing test at the tip tells you
surprisingly little about the middle. We'll [test the whole stack](../advanced/testing.md) later.

```console
$ cd ../hello-world
$ jj st
```

You should still be editing “only print hello world.” We've managed
to make two branches without naming either of them. Let's do that
on purpose.
