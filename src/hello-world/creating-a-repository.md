# Creating a repository with `jj git init`

Let's make a new repository! First, we need a project to track. I am going
to use a Rust project in this example, since it is my favorite language, but
you can use whatever you'd like: we won't be writing complex code here, just
giving ourselves something to work with.

We can use `cargo new` to make a new Rust project, and we'll tell it not to
create any version control repository for us, so we can do it ourselves.

```console
$ cargo new hello-world --vcs=none
    Creating binary (application) `hello-world` package
$ cd hello-world
```

In Cargo projects, the main source file is stored in `src/main.rs`, whose
contents look like this:

```rust
fn main() {
    println!("Hello, world!");
}
```

Perfect. Now, this is kind of funny, but `jj` doesn't have an equivalent of
`.gitignore`, and instead, just supports `.gitignore`. So let's put this in
a `.gitignore` file:

```text
/target/
```

If you're using another language, you may want to add something like
`node_modules` if you're in JavaScript, or the equivalent of whatever language
you're using.

<div class="revision" role="group" aria-label="Revised passage">

Let's run the program once. That gives us a `Cargo.lock` file to
commit, and a `target` directory full of things we just agreed to ignore.

```console
$ cargo run --quiet
Hello, world!
$ jj git init
$ jj git colocation status
```

Why `jj git init`? We want Git to store the commits. The stock
`jj` 0.48 command line doesn't have a separate `jj init` command.
By default this also gives us a *colocated* repository. Git and
`jj` share the files in this directory. `jj git init --no-colocate`
would still use Git for storage, without a Git checkout alongside
our `jj` files.

Already have a Git checkout? You can run `jj git init --colocate` at
the root of a clean practice clone. We'll [try that route](../sharing-code/joining.md)
later. For now, stay in `hello-world` and let's see what `jj` found.

</div>
