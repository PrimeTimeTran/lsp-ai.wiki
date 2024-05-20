# Overview

LSP-AI is configured by passing `initializationOptions` to the language server at startup. There are three configurable keys:
- memory
- models
- completion

## Memory

LSP-AI keeps track of the text in all opened files during the editor session and builds prompts using this text. The `memory` key configures the method LSP-AI uses to track text and build prompts. Currently an empty `file_store` object is only one valid option for `memory`:
```json
{
    "memory": {
        "file_store": {}
    }
}
```

There will soon be more options that allow for the usage of vector storage backends such as [PostgresML](https://postgresml.org/). This will enable more powerful context building for prompts, and even future features like semantic search over the codebase.

## Models

At server initialization, LSP-AI configures models per the `models` key specification. These models are then used during `textDocument/completion` and `textDocument/generation` requests. 

There are three different types of configurable models:
- llama.cpp models
- OpenAI compatible API models
- AnthropicAI compatible models

### llama.cpp

LSP-AI binds directly to the llama.cpp library and runs LLMs locally.

```json
{
    "models": [
        "model1": {
            "type": "llamacpp",
            "repository": "stabilityai/stable-code-3b",
            "name": "stable-code-3b-Q5_K_M.gguf",
            "n_ctx": 2048,
            "n_gpu_layers": 1000
        }
    ]
}
```

Parameters:
- **repository** the HuggingFace repository the model is located in
- **name** the name of the model file
- **n_ctx** the maximum number of tokens the model can process at once
- **n_gpu_layers** the number of layers to offload onto the GPU

### OpenAI Compatible APIs

LSP-AI works with any OpenAI compatible API. This means LSP-AI will work with OpenAI and any model hosted behind a compatible API. We recommend considering [Groq](https://groq.com/), [OpenRouter](https://openrouter.ai/), or [Fireworks AI](https://fireworks.ai) for hosted model inference though we are sure there are other good providers out there.

Using an API provider means parts of your code may be sent to the provider in the form of a prompt. **If you do not want to potentially expose your code to 3rd parties we recommend using the llama.cpp backend**

```json
{
    "models": [
        "model1": {
            "type": "openai",
            "completions_endpoint": "https://api.groq.com/openai/v1/chat/completions",
            "model": "llama3-70b-8192",
            "auth_token_env_var_name": "GROQ_API_KEY",
        }
    ]
}
```

Parameters:
- **completions_endpoint** is the endpoint for text completion
- **chat_endpoint** is the endpoint for chat completion
- **model** specifies which model to use
- **auth_token_env_var_name** is the environment variable name to get the authentication token from. See `auth_token` for more authentication options
- **auth_token** is the authentication token to use. This can be used in place of `auth_token_env_var_name`

## Anthropic Compatible APIs

LSP-AI works with any Anthropic compatible API. This means LSP-AI will work with Anthropic and any model hosted behind a compatible API.

Using an API provider means parts of your code may be sent to the provider in the form of a LLM prompt. **If you do not want to potentially expose your code to 3rd parties we recommend using the llama.cpp backend.** 

```json
{
    "models": [
        "model1": {
            "type": "openai",
            "completions_endpoint": "https://api.groq.com/openai/v1/chat/completions",
            "model": "llama3-70b-8192",
            "auth_token_env_var_name": "GROQ_API_KEY",
        }
    ]
}
```

Parameters:
- **chat_endpoint** is the endpoint for chat completion
- **model** specifies which model to use
- **auth_token_env_var_name** is the environment variable name to get the authentication token from. See `auth_token` for more authentication options
- **auth_token** is the authentication token to use. This can be used in place of `auth_token_env_var_name`