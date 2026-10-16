These are the notes taken whilst learning Rust. They are rough, and not intended to be used as a guide.

This looks useful:

- https://doc.rust-lang.org/stable/book/title-page.html

---

## Look into More

- ` ! ` means it is a macro. So ` println! ` is a macro. What does that mean?

---

## Installing Rust

- On Fedora Linux

- ` sudo dnf install gcc `
- ` curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh `
     - Startard installation
- ` source "$HOME/.cargo/env" `

- ` rustc --version `
     - rustc 1.99.0 (b940084d7 2026-09-28)
- ` cargo --version `
     - cargo 1.99.0 (5f94df478 2026-08-27)

---

## Hello World

- Main the first document and function
- ` rustc hello-world.rs ` to compile it into a file called "hello-world".
     - So it creates an executable. You don't need Rust to run a Rust program because it's already compiled into an executable.
- ` ./hello-world `

---

## Using Cargo

- ` mkdir cargo `
- ` cd cargo `
- ` cargo new hello-world `
- Created a *Cargo.toml* file that looks a lot like *pyproject.toml*
- Creates a *main.rs* that has Hello world in it
- ` cd hello-world `
- ` cargo build `
- Run it with ` ./target/debug/hello-world `
- Or use ` cargo run ` to both build it and run it in one command
- ` cargo check ` to lint the code
- Also use ` cargo build --release ` to create a Production executable

---

## Continuing Learning

- Just need some more tutorials to experience
- Going through the rest of https://doc.rust-lang.org/stable/book/ch02-00-guessing-game-tutorial.html

- Uses *cargo.lock* the same as other projects I've worked on. Locks the version of dependencies until you specifically upgrade.
- You can update with ` cargo update `
- Added the lang.rust to my LazyVim. Should help with the function name and import suggestions.
- ` mut ` is for reassigning. ` let `, however, also allows changing type and using operations (like multiplication). If you ` mut ` and change the type, it will error.

---

