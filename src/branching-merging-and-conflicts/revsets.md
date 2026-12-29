# Figuring out where our changes are with revsets

We have learned about two kinds of identifiers in `jj`: change IDs and commit
IDs. But what if we want to talk about, for example, a range of commits?

`jj` has a concept called a "revset," short for "revision set." Sometimes
people say "revision" instead of "commit," and "revset" is just nicer to say
than "comset", so it stuck.

<div class="revision" role="group" aria-label="Revised passage">

We've already used a few. `jj log -r @-` asks for the parents of
our working copy. `jj new @-` takes the same expression as a
positional argument. Check the command's help for its default.
For example, `jj log` without `-r` shows quite a bit more than `@`.

</div>

## Symbols

`@` is actually our first example of the revset language. This is called a
"symbol". Symbols are a means of specifying a single commit. `@` refers to
the change containing the current working copy, but a change ID or commit ID
are other examples of symbols.

## Operators

<div class="revision" role="group" aria-label="Revised passage">

With one parent, `jj squash` moves the contents of `@` into `@-`.
Here's some more punctuation to play with.

| Expression | Commits selected |
| --- | --- |
| `x & y` | In both sets |
| `x \| y` | In either set |
| `::x` | x and all its ancestors |
| `x::` | x and all its descendants |
| `x::y` | Descendants of x that are also ancestors of y, including the endpoints when connected |
| `x..y` | Ancestors of y, including y, minus x and all its ancestors |

Try `jj log -r '@-::@'` and `jj log -r '@-..@'`. Here we have
one parent. Which command included it? Now try swapping the ends
of the second one. An empty set is a perfectly good answer.

</div>

## Functions

Functions allow for even more complex selection of a series of changes. The
simplest functions are:

* `root()`: a function that returns the root change
* `all()`: this function returns all visible changes
* `mine()`: this function returns all changes authored by the current user

More complex functions can take arguments:

* `parents(x)`: the parent changes of `x`
* `ancestors(x)`: the same as `::x`, but see the next example
* `ancestors(x, depth)`: limits the results to a certain depth, which you can't do with the `::x` syntax
* `heads(x)`: commits in `x` that are not ancestors of other commits in `x`
* `description(substring:x)`: commits that have a substring `x` in their description

## Putting it all together

Now we can understand `heads(all())` from before: these are two functions, where
we're asking for the head commits of every commit in the repository.

<div class="revision" role="group" aria-label="Revised passage">

Revsets are very powerful, and very convenient. Would you like to find every
commit you wrote containing the word "print" in the description? Try this:

```console
$ jj log -r 'mine() & description(substring:print)'
```

</div>

Another really useful revset function is `trunk()`:

```console
$ jj log -r 'trunk()'
◆  zzzzzzzz root() 00000000
```

<div class="revision" role="group" aria-label="Revised passage">

That's the empty root in our new repository. `trunk()` is a
configurable alias for the shared line of development. The default
looks for common names like `main`, `master` and `trunk` on `origin`
or `upstream`. Cloning a project can set it to a particular remote
bookmark. `trunk` without parentheses is a literal name. We'll give
it a job in a few pages.

One last question. Which branch has a README?

```console
$ jj log -r 'heads(all()) & files("README.md")'
```

`files` tests the paths *changed* by a commit. Here the documentation
change added the file. In a longer history, a head could contain a
README that it inherited without ever touching it.

`jj help -k revsets` has the whole language. Later we'll [give our
own expressions names](../customization/configuring-jj.md).
For now let's merge our branches.

</div>
