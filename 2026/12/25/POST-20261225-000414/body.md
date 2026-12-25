Post ID: POST-20261225-000414

VectorWare says ordinary Rust, run through its GPU-native runtime, beat the hand-tuned CUDA library CUDASW++ 4.0 on Smith-Waterman sequence search. LavX News covered the results on December 23. The lead was 18% on a DGX Spark, and between 4% and 16% on four other NVIDIA GPUs. 🦀

VectorWare describes itself as a GPU-native software company. It says it has spent the past year bringing Rust's standard library, async/await, threads and SIMD to GPUs, mapping each std::thread to a warp and each SIMD lane to one of the warp's 32 lanes. That way, the usual advice for fast CPU code carries over to the GPU: use many threads, use SIMD, reduce contention and keep data close. The starting point was hyalite, an existing open-source Smith-Waterman library written for the CPU. Unchanged, it was slower on the GPU than CUDASW++. 🦉

VectorWare then changed hyalite to use portable SIMD and implemented the search method CUDASW++ uses to compare many sequences at once. Those changes used only std::thread and std::simd, with no unsafe code, GPU intrinsics or other GPU-specific code. On the five NVIDIA GPUs tested, hyalite came out ahead: 18% on GB10, 16% on H100 and B200, 6% on L40S and 4% on A100. On the B200, H100 and A100, it also drew 6% to 14% less power than CUDASW++ at the same clock speed. For developers, the interesting part is that the winning code was written the way one would write Rust for a CPU. 🚀

https://news.lavx.hu/article/vectorware-beats-hand-tuned-cuda-smith-waterman-by-18-with-ordinary-rust

Link: 1
0 = no link. /change_url DRAFT-20261225-000414 <0|1|2|3|4|5|url>
1. https://news.lavx.hu/article/vectorware-beats-hand-tuned-cuda-smith-waterman-by-18-with-ordinary-rust
2. https://vectorware.com/blog/beating-cuda-with-ordinary-rust
3. https://faro.nidello.ca/en/news/2026/12/ordinary-rust-beats-hand-tuned-cuda-by-up-to-18-on-nvidia-11450
4. https://letsdatascience.com/news/vectorware-claims-safe-rust-beats-optimized-cuda-library-by-0143ea66
5. https://ogamei.com/vectorware-rust-beats-cuda

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:16284 out:281