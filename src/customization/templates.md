# Customizing the output of various `jj` commands with templates

Just like revsets are a functional language that allow you to describe a set of
commits, templates are a typed functional language that allows you to customize
the output of commands in `jj`.

<div class="revision" role="group" aria-label="Revised passage">

A bunch of commands support `-T` or `--template` to allow you to customize their
output. For example, right now `@` is on an empty commit, so let's refresh
ourselves on what the default log looks like for its parent. Here's an example
from our recovery repository.

```text
$ jj log -r @-
○  xrqonkvu reader@example.com 2026-12-29 08:20:00 f80a73c1
│  Remember the milk
~
```

</div>

Let's give it a template instead:

```console
$ jj log -r @- -T 'separate(" ", change_id, description.first_line())'
○  xrqonkvussotyxmlnqqmyznsrkqxoknu Remember the milk
│
~
```

That's quite different! We've got a few things going on here:

* `separate()` is a function that takes a separator, a bunch of other templates,
  and produces the contents of those templates separated by the separator.
* `change_id` and `description` are keywords that resolve to what you'd expect.
* `first_line()` is a method on strings that returns the first line.

What if we wanted a nicer change ID? We can do that:

```console
$ jj log -r @- -T 'separate(" ", change_id.shortest(8), description.first_line())'
○  xrqonkvu Remember the milk
│
~
```

The `shortest` method returns the shortest prefix of an ID, and the `8` we pass
to it says "show at least eight letters even if the shortest is shorter."

Templates are powerful, and let you do a lot of interesting things. I would
suggest reading [the documentation on templates][templates] to learn all of the
details.

[templates]: https://docs.jj-vcs.dev/latest/templates/

<div class="revision" role="group" aria-label="Revised passage">

## Putting it all together

Let's take that last template back to our [little log](configuring-jj.md).
Remember, `jj nearby` is an alias for `jj log -r 'nearby()'`, so we
can pass it a template just like we did with `jj log`.

```console
$ jj nearby -T 'separate(" ", change_id.shortest(8), description.first_line())'
@  yqwsrlmt
○  xrqonkvu Remember the milk
○  tsuvmsor Try a different goodbye
│
~
```

We're almost there. What's missing from the first line?

It's tempting to print "(empty)" there. But a change can have quite
a bit of work in it before we get around to describing it! All we
know is that there's no description. Let's say so.

```console
$ jj log -r @ -T 'coalesce(description.first_line(), "(no description)")'
@  (no description)
```

`coalesce` gives us the first of its arguments that produces any
output. That lets us keep the description when we have one, and
give it a fallback when we don't.

Open `jj config edit --repo` and add this at the end of the file.
If you already have a `[template-aliases]` table, put the definition
in that table instead of adding the heading a second time.

```toml
[template-aliases]
"brief()" = '''
separate(" ",
    change_id.shortest(8),
    coalesce(description.first_line(), "(no description)")
)
'''
```

Those three single quotes on either side let a TOML string span
several lines. Save the file and close the editor.

```console
$ jj nearby -T 'brief()'
@  yqwsrlmt (no description)
○  xrqonkvu Remember the milk
○  tsuvmsor Try a different goodbye
│
~
```

I like that. Let's keep it.

```console
$ jj config set --repo aliases.nearby '["log", "-r", "nearby()", "-T", "brief()"]'
$ jj nearby
```

That's the command we wished we had at the start of the chapter.
For one last experiment, run `jj new -m "Buy some eggs"` and try
`jj nearby` again. Which line fell off the bottom? Did the new,
empty change get a description?

You can change how far back we look by editing `nearby()`. You can
change how each line looks by editing `brief()`. And if tomorrow
you decide you'd like a very wide terminal full of dates, email
addresses, and commit hashes after all, you already know the command.

```console
$ jj log
```

</div>
