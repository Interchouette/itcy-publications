Post ID: POST-20261225-000411

The team behind Expo has introduced Exact, an agent-native framework with a Rust-based runtime for building native cross-platform apps from a single source. @infoq covered it on December 23. Exact targets iOS, Android, Linux, the web, macOS and other platforms. 🦀

Exact uses a single retained scene across all platforms. Developers declare UI, schemas, queries and synced writes in Contract, an indentation-based, strongly typed language compiled to a plan for the Rust runtime, with CSS layout and styling solved in Rust. Contract is deliberately constrained, with no recursive loops and no hidden effect chains, so the compiler knows every dependency at build time and updates only what changed. Application logic can be written in Rust or TypeScript, or developers can ship a pure-Rust binary. 📱

Exact aims to be as native as possible on each platform: DOM and CSS on the web with a runtime of about 20 KB, UIKit on iOS, AppKit on macOS, and native controls on Android. It calls itself agent native because Contract is designed to be written and debugged by agents, and because built-in tools let agents inspect the UI tree, layout geometry and screenshots. Exact is still in preview. According to InfoQ, iOS, macOS and the web are the most mature, while Linux is still in progress. 🦉 /

https://www.infoq.com/news/2026/12/exact-cross-platform-apps

Link: 1
0 = no link. /change_url DRAFT-20261225-000411 <0|1|2|3|4|5|url>
1. https://www.infoq.com/news/2026/12/exact-cross-platform-apps
2. https://events.infoq.com
3. https://certification.qconferences.com/ai-engineering
4. https://aicoder.com/news/news-20261109-expo-exact-agent-native-rust-app-framework-preview-web-ios-macos-linux
5. https://blog.bokvi.com/blog/expo-exact-agent-native-runtime

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:8302 out:231