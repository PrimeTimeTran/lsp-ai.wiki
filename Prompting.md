# Overview

**tldr for this section:**
**`{CODE}` and `{CONTEXT}` are keywords in the messages that are replaced by code and context returned from the memory backend. Note that the `file_store` backend always returns and empty context so if you are using the `file_store` backend, do not include the `{CONTEXT}` keyword.**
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
2. The `{CODE}` and `{CONTEXT}` keys are search and replaced with the code and context from the Memory Backend
3. The Transformer Backend converts the messages to text

# 1. The Memory Backend Gets the Code and Context
The memory backend 