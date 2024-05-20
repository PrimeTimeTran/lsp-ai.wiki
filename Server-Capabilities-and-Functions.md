LSP-AI provides support for the following requests:
- `textDocument/completion`
- `textDocument/didOpen`
- `textDocument/didChange`
- `textDocument/rename`

LSP-AI also provides the custom capability: `textDocument/generation`

This function takes the following JSON parameters:
```
{
    textDocument: {
        uri: "Some uri like: file://home/silas/test.txt/"
    },
    position: {
        line: 0,
        character: 10
    },
    model: "The key of the model to use as specified in `models` in the server initialization parameters",
    parameters: "The parameters. See https://github.com/SilasMarvin/lsp-ai/wiki/Configuration#completion"
}
```

For an example using this. See our vscode plugin: https://github.com/SilasMarvin/lsp-ai/blob/main/editors/vscode/src/index.ts