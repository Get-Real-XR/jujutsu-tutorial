# Customizing your experience

I've got a confession to make. I like `jj log` a lot more in a wide
terminal than I do in a narrow one.

What I'd really like when I'm working on our example project is a
little log I can leave open next to my editor. Something like this.

```console
$ jj nearby
@  yqwsrlmt (no description)
○  xrqonkvu Remember the milk
○  tsuvmsor Try a different goodbye
│
~
```

Before you try that, `jj nearby` doesn't exist. Yet.

Let's stay in [our recovery repository](../fixing-problems/obslog.md)
for a little longer. After rescuing our earlier draft, we have two
files in the same change. I'd like to put them in separate commits.
Remember way back when we talked about [the index](../hello-world/viewing-the-current-status.md)?
Here's one way to do the "only commit this file" trick.

```console
$ jj diff --summary
M goodbye.txt
A shopping.txt
$ jj commit -m "Try a different goodbye" goodbye.txt
$ jj diff --summary
A shopping.txt
$ jj commit -m "Remember the milk"
```

The filename on the first `jj commit` let us choose which part of
our work was finished. Everything else came along into the next change.
For a finer selection, try `jj commit -i` sometime.

Run `jj log`. The three changes we're interested in should be right
there at the top. If you skipped the last chapter, any repository with
a few changes will do. Just skip the bit about committing groceries.

We'll build `jj nearby` in two steps.

1. [Configure jj](configuring-jj.md) to remember which changes to show.
2. [Write a template](templates.md) to decide what to print for each
   one.

We'll keep `jj log` around as it is. Sometimes I *do* want to know
what time I remembered the milk.
