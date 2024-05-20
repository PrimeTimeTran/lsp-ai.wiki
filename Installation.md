# Installation

LSP-AI is entirely written in Rust. Install it on any platform with [cargo](https://doc.rust-lang.org/cargo/). Be sure to first install rust with [rustup](https://rustup.rs/).
```bash
cargo install lsp-ai
```

Install with the `llamacpp` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp). This automatically compiles with Metal integration if installing on MacOS.
```bash
cargo install lsp-ai -F llamacpp
```

Install with `llamacpp` and `cublas` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp) models with cuBlas. **This is recommended for Linux users with Nvidia GPUs**
```bash
cargo install lsp-ai -F llamacpp cublas
```