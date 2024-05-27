# Why Plugins
LSP-AI is meant to be used by editor specific plugins. 

By default it provides `textDocument/completion` capabilities which is enough for most editors with language server support to have decent LLM powered auto completion. 

However, to replicate inline completion like VS Code's copilot plugin, editor specific plugins must typically be written.

Note that the goal behind LSP-AI is to provide shared functionality across all editors for these plugins to take advantage of.

## Plugins

# VS Code
The LSP-AI project maintains an official VS Code plugin. Functionality is currently limited, but it supports inline completion and a custom function `lsp-ai.generation`. 

