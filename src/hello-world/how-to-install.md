# How to install `jj`

<div class="revision" role="group" aria-label="Revised passage">

I'm going to do something slightly ridiculous. The first program I'd
like you to check for in this tutorial about switching from Git is Git.

```console
$ git --version
```

We'll use Git 2.42 or newer. We'll also need [Rust and Cargo](https://rustup.rs/)
to build our little program. If you'd just like to read along, feel
free to skip that part.

This edition uses [Jujutsu 0.48.0](https://github.com/jj-vcs/jj/releases/tag/v0.48.0).
Pick a package or binary from the [installation guide](https://docs.jj-vcs.dev/latest/install-and-setup/).
If you already have a recent Rust toolchain and would like to build
that particular version yourself, here's the Cargo route.

```console
$ cargo install jj-cli@0.48.0 --locked
```

Whichever way you installed it, check what you'll actually be running.

```console
$ jj --version
$ cargo --version
```

If you've used `jj` before, check `jj config get user.name` and
`jj config get user.email`. If they're already right, you're done!
Otherwise, substitute the name and email you want on your commits
before running these two commands. They set your defaults across
repositories.

```console
$ jj config set --user user.name "Example Reader"
$ jj config set --user user.email "reader@example.com"
```

Why do this so early? We haven't even made a commit yet!

Well, we're about to. A little earlier than you might expect.

</div>
