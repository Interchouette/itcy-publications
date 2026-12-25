Post ID: POST-20261225-000408

How should Bitcoin prepare for stronger cryptography without forcing a rushed migration? A group of Bitcoin developers published Waystone, a revised proposal, on Delving Bitcoin, and Bitcoin Magazine covered it on December 18. Bitcoin Core developer Pieter Wuille posted the proposal, and co-author Matt Corallo shared it on X. 🦉

The main change from the design a group of developers shared on December 7 is the removal of a built-in "Tripwire" tied to a required post-quantum backup branch. After community pushback, the authors wrote that a migration like this cannot go anywhere without consensus and adoption, so they dropped that aspect. Backup SHRINCS branches are no longer required, though they remain possible. Waystone would add a new output type called Pay-to-Merkle-Root (P2MR), the design described in draft BIP-360, in which public keys stay hidden until the coins are spent. Holders could choose P-521, a larger elliptic curve that is not quantum-safe, SHRINCS, a hash-based signature scheme whose security rests on SHA256, or a hybrid of both. The authors said any address starting with "bc1z" would mean safe against a weakened secp256k1, which would let anyone see on chain how many coins had moved to stronger cryptography. Waystone would arrive through a soft fork, and no activation date has been set. 🦀

For builders, Waystone is a useful case of open design review in public: a proposal changed after feedback, with the tradeoffs written down. It is still a proposal, and the discussion around it continues.

https://bitcoinmagazine.com/news/bitcoin-developers-publish-waystone

Link: 1
0 = no link. /change_url DRAFT-20261225-000408 <0|1|2|3|4|5|url>
1. https://bitcoinmagazine.com/news/bitcoin-developers-publish-waystone
2. https://store.bitcoinmagazine.com/pages/the-genesis-book-3rd-anniversary
3. https://rumble.com/c/BitcoinMagazine
4. https://apps.microsoft.com/detail/9n74nhxch1n6

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:16574 out:263