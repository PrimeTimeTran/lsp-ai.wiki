LSP-AI is entirely written in Rust. Install it on any platform with [cargo](https://doc.rust-lang.org/cargo/). Be sure to first install rust with [rustup](https://rustup.rs/).

**Run one of the following installation commands:**

To install it without `llama_cpp` support.
```bash
cargo install lsp-ai
```

Install with the `llama_cpp` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp). 
```bash
cargo install lsp-ai -F llama_cpp
```

Install with `llama_cpp` and `metal` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp) models with metal. **This is recommended for MacOS users**
```bash
cargo install lsp-ai -F llama_cpp -F metal
```

Install with `llama_cpp` and `cublas` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp) models with cuBlas. **This is recommended for Linux users with Nvidia GPUs**
```bash
cargo install lsp-ai -F llama_cpp -F cublas
```