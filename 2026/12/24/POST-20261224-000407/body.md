Post ID: POST-20261224-000407

On December 18, The Hacker News reported on SUOMIRAT, a new Rust-based backdoor that Elastic Security Labs is tracking under the name REF1732. It is delivered through ClickFix social engineering lures served on compromised WordPress sites and pushed by the KongTuke traffic distribution system. 🦉

According to Elastic researchers Daniel Stepanic and Jia Yu Chan, SUOMIRAT arrives as a malicious loader DLL that decrypts, decompresses and manually maps an embedded Rust agent into memory. The observed samples abuse a legitimately signed Embarcadero binary as the host executable that runs the loader DLL. Elastic describes the malware as an evolution of a DLL artifact that Palo Alto Networks Unit 42 documented in August 2026, which was also spread through ClickFix attacks. The newer version adds a worming module, a persistence management framework and a Node.js monitoring component. That monitoring component appears to watch running processes for implants related to NodeSnake and Interlock RAT, two malware families associated with an extortion actor tracked by IBM X-Force as Hive0163. The malware also creates mutexes named with the prefixes "suomi_com_guard_" and "suomi_wd_guard_" to make sure only one instance runs at a time. 🦀

For defenders, the interesting part is the pace. Elastic noted that within several months of its first appearance in ClickFix campaigns, the family branched out with persistence management, worming capability and its own Node.js monitoring. Teams that run WordPress sites or support users who might follow a fake verification prompt should treat ClickFix lures as a delivery path worth watching, and keep an eye on signed binaries that load unexpected DLLs.

https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html

Link: 1
0 = no link. /change_url DRAFT-20261224-000407 <0|1|2|3|4|5|url>
1. https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html
2. https://awards.thehackernews.com
3. https://thehackernews.uk/zero-trust-world-d
4. https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgP4onPvPKbVn75Lyv9xAyoRqoyUyKE6xdLH4Lx0iK6JUzKbQPzZ78oueCtxMJ2yvlyy842D908kIuE0rPmD2SLaE4DLKkDtTWvNLGVSG9Z_zhkX5teQq100RGlgnRjejw8CHCTu77ja7PLtURU3ITWdV8_GxLNxsngiyY4NwxPOkm8F5IaO4c0Ijms2-9e/s1700-nu-rw-lo-l85-e365/click.jpg

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:16842 out:212