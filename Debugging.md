Debugging can be enabled by setting the `LSP_AI_LOG` env variable.

For example to enable debug mode:
```bash
export LSP_AI_LOG=DEBUG
```

By default the level is set to `ERROR`. 

We use the Rust [tracing](https://docs.rs/tracing/latest/tracing/) crate and [tracing_subscriber](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/) to log function calls and parameters. 

Some work still needs to be put into the debugging system. Please create new issues where applicable and feel free to contribute!