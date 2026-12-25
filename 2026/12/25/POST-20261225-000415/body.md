Post ID: POST-20261225-000415

Mold 3.1, the high-speed linker that was rewritten in Rust, now supports linking on Apple macOS and Microsoft Windows. Phoronix covered the release on December 24. Rui Ueyama announced Mold 3.1 with macOS and Windows beta support, complementing the existing support for Linux and other ELF-based systems. 🦀

The new platform support already works to link projects such as Chromium and Clang on those platforms. The performance results are notable. On macOS, mold is 1.7x faster than Apple's ld when linking Chromium. On Windows, it is 4 to 5x faster than LLVM's lld-link when linking Chromium, and 4.5x faster than Microsoft's link.exe when linking Godot. 🦉

Mold 3.1 also adds the --compact-debug option. Mold now supports ARM64 control flow protection features, and LTO now works with object files created by Clang with fat LTO objects. The release also switches to zlib-rs rather than straight zlib, along with a variety of other improvements. For developers who link large projects, a fast linker that now reaches macOS and Windows is a practical change to watch, even while that support is still in beta. The macOS and Windows ports are the headline, and the benchmark numbers are the reason to try them. 🚀

https://fosswire.org/news/mold-31-rust-linker-adds-beta-macos-and-windows-support-with

Link: 1
0 = no link. /change_url DRAFT-20261225-000415 <0|1|2|3|4|5|url>
1. https://fosswire.org/news/mold-31-rust-linker-adds-beta-macos-and-windows-support-with
2. https://www.phoronix.com/news/Mold-3.1-Linker
3. https://www.michaellarabel.com
4. https://elph.ru/en/news/komponovshchik-mold-3-1-nauchilsia-rabotat-na-macos-i-windows
5. https://github.com/rui314/mold/releases

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:15743 out:248