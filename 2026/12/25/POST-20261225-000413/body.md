Post ID: POST-20261225-000413

Rust 1.101.0 arrived on Christmas Eve, December 24, as the new stable release of the language. Phoronix covered the release the same day, highlighting per-function configurable optimizations. If you installed Rust with rustup, a simple rustup update stable brings you to 1.101.0. 🦀

The headline change is per-function control over the optimization strategy. A function can now carry the attribute #[optimize(size)], #[optimize(speed)] or #[optimize(none)]. These are hints to the compiler: they let you optimize a rarely called function for code size inside a program optimized for speed, speed up a very frequently called function in an otherwise size-constrained build, or keep one function mostly unoptimized to make it easier to debug without slowing down the rest of the program. They only affect optimized builds. 🦉

Cargo gets several changes too. A new build.profile setting chooses the default profile for most build commands, and install.profile does the same for cargo install. Nearly a decade after the first request, Cargo stabilizes trim-paths, which sanitizes absolute paths in build outputs. Those paths can leak details such as your username or home directory, and they get in the way of reproducible builds. Cargo also now uses the git CLI to fetch git dependencies when it is installed, so fetches respect more of your git setup, such as SSH configuration and authentication. The release also adds the SyncView wrapper, for types with interior mutability that are shared between threads. For Rust developers, 1.101.0 is a practical release: finer control over optimization, cleaner and more reproducible build outputs, and git fetches that behave like the rest of your tooling. 🚀

https://www.phoronix.com/news/Rust-1.101

Link: 1
0 = no link. /change_url DRAFT-20261225-000413 <0|1|2|3|4|5|url>
1. https://www.phoronix.com/news/Rust-1.101
2. https://www.michaellarabel.com
3. https://blog.rust-lang.org/2026/12/24/Rust-1.101.0
4. https://Rust-Lang.org
5. https://fosswire.org/news/rust-1101-ships-per-function-optimization-attributes-and-car

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:15845 out:239