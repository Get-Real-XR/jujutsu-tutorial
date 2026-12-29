# Working with remotes, e.g., GitHub

<div class="revision" role="group" aria-label="Revised passage">

Our project needs a home. How about the directory next door?

## Our own little Git server

Start in `hello-world`. Choose **one** of these routes.

* For the local exercises, use the two commands below. A bare Git
  repository stores the history without checking out the files.
* For GitHub, create an **empty repository of your own**. Leave out
  the initial README and license. Skip the two commands below and
  use `jj git remote add origin URL` with your repository's clone
  URL in place of `URL`. Check that `trunk` is the default branch
  on the site after the first push.

```console
$ git init --bare --initial-branch=trunk ../hello-remote.git
$ jj git remote add origin ../hello-remote.git
```

That's it for the server. I promised you we'd be working with Git
users. I didn't say they had to live very far away.

```console
$ jj git remote list
$ jj bookmark list --all-remotes
$ jj log -r trunk
$ jj git push --remote origin --bookmark trunk --dry-run
```

Check the destination and look for one addition, `trunk`. The dry
run hasn't sent it. A plain `jj git push` in our fresh repo would
warn that it was refusing to create a new remote bookmark. Naming
the bookmark explicitly lets us say which branch to create.

```console
$ jj git push --remote origin --bookmark trunk
$ jj bookmark list --all-remotes trunk
$ jj log -n 2
```

Our Git repository has a branch called `trunk`. `trunk@origin` is
our local record of where that branch was when we last heard from
`origin`. We're *tracking* it. If you see `@git` in the list too,
that's the colocated Git checkout.

Did `jj` make a new empty change for you? On my machine, publishing
`trunk` made it **immutable**. By default `jj` protects the shared
history behind `trunk()` from accidental rewrites. Try
`jj log -r 'trunk & immutable()'`. We can still build on it.

## Opening a pull request

Let's do something about the documentation in `src/main.rs`.
Make a change on top of `trunk` and add a line immediately before
`fn main()`. Leave the rest of the file alone.

```console
$ jj new trunk -m "add a comment to main"
```

```text
/// add documentation for main
fn main() {
```

```console
$ jj diff
$ jj bookmark create topic
$ jj git push --remote origin -b topic --dry-run
$ jj git push --remote origin -b topic
```

`-b` is short for `--bookmark`. Check each dry run before typing
the command below it. On GitHub open a pull request with base
`trunk` and compare `topic`. You can see [Steve's original pull
request](https://github.com/steveklabnik/jj-hello-world/pull/1)
for an example. Keep yours open. If you're using the local remote,
we'll do the review ourselves in another checkout.

I thought I said we could get away without naming our branches?
For a future change, try `jj git push --remote origin -c @ --dry-run`
*instead of* making a bookmark yourself. With the default template,
`jj` proposes a name like `push-psnurtxqqlpq` from a prefix of
the change ID. The real push creates and tracks the bookmark.
It's a regular bookmark. You can move it later. We'll stick with
`topic` for the rest of the example.

## Who else gets a copy?

Without a selection, a push can include tracked bookmarks **and tags**
in the configured range, by default `remote_bookmarks(remote=…)..@`.
That's a good reason to name both the remote and the bookmark. If
someone else has moved the remote branch since we fetched, our
push can be refused. We'll [make that happen](bookmark-conflicts.md).

In a fork, I like to be able to point at these two arrows.

```text
project (upstream)  -- fetch -->  my checkout  -- push -->  my fork (origin)
```

Remote names are local conventions. Check `jj git remote list`.
Tracking a bookmark doesn't decide where a push goes. For a
repository-specific default, `jj config path --repo` shows the
file and `jj config edit --repo` opens it. For instance, in a fork
with **both** remotes you could use this.

```toml
[git]
fetch = ["origin", "upstream"]
push = "origin"
```

Our practice project only needs `origin`. Let's go see what it
looks like to somebody arriving for the first time.

</div>
