# Overview

**tldr for this section:**
**`{CODE}` and `{CONTEXT}` are keywords in the messages that are replaced by code and context returned from the memory backend. Note that the `file_store` backend always returns an empty context so if you are using the `file_store` backend, do not include the `{CONTEXT}` keyword.**
**The `file_store` backend injects `<CURSOR>` in the code at the user's current cursor location.**

There are currently three available prompt formats:
* Completion
* FIM
* Chat

See the Configuration page for how to enable them.

Completion and FIM involve no additional prompts from the user. Chat requires the user to provide some messages like:
```json
{
  "messages": [
    {
      "role":"system",
      "content":"You are a programming completion tool. Replace <CURSOR> with the correct code."
    },
    {
      "role": "user",
      "content": "{CODE}"
    }
  ]
}
```

There are three steps involved before these messages are passed to the model:
1. The Memory Backend gets the code and context for the prompt
2. The `{CODE}` and `{CONTEXT}` keys are replaced with the code and context from the Memory Backend
3. The Transformer Backend converts the messages to text

## 1. The Memory Backend Gets the Code and Context
When requested, the memory backend returns the following struct:
```rust
struct Prompt {
  code: String,
  context: String
}
```

If the user is working on the following file with their cursor located right after the `n` of `return` on line `3`.
```python
def fib(n):
    if n <= 1:
        return
    else:
        return fib(n-1) + fib(n-2)
```

The `file_store` backend context is always empty, but the value of `code` will be one of three different formats depending on whether the user has specified Completion, FIM, or Chat.

**Value of `code` for Completion**
```python
def fib(n):
    if n <= 1:
        return
```

**Value of `code` for FIM**
```python
<fim_prefix>def fib(n):
    if n <= 1:
        return<fim_suffix>
    else:
        return fib(n-1) + fib(n-2)<fim_middle>
```

Note that the `<fim_prefix>`, `<fim_suffix>` and `<fim_middle>` are configurable.

**Value of `code` for Chat**
```python
def fib(n):
    if n <= 1:
        return<CURSOR>
    else:
        return fib(n-1) + fib(n-2)
```

## 2. The `{CODE}` and `{CONTEXT}` Keys Are Replaced

After the `Prompt` struct is returned from the memory backend, the `{CODE}` and `{CONTEXT}` keywords are replaced in the messages. 

Given the following `messages`:
```json
{
  "messages": [
    {
      "role":"system",
      "content":"You are a programming completion tool. Replace <CURSOR> with the correct code."
    },
    {
      "role": "user",
      "content": "{CODE}"
    }
  ]
}
```

and assuming the same code as in the section above, the `messages` would be transformed to:
 ```json
{
  "messages": [
    {
      "role":"system",
      "content":"You are a programming completion tool. Replace <CURSOR> with the correct code."
    },
    {
      "role": "user",
      "content": "def fib(n):\n    if n <= 1:\n        return<CURSOR>\n    else:\n        return fib(n-1) + fib(n-2)"
    }
  ]
}
```

## The Transformer Backend converts the messages to text

After replacing the `{CODE}` and `{CONTEXT}` keys, the messages are passed to the backend for final formatting. Typically, api providers like OpenAI handle this automatically and `messages` are just passed as a key in the JSON body. Some backends like llama.cpp require some manual formatting for which we use built in function like llama.cpp's `llama_chat_apply_template` or [MiniJinja](https://docs.rs/minijinja/latest/minijinja/).