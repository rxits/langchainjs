---
"@langchain/anthropic": patch
---

Throw a descriptive error when a tool's schema does not convert to a JSON Schema object schema, instead of sending an `input_schema` the API rejects with `tools.0.custom.input_schema.type: Field required`. Top-level `.optional()`, `.nullable()` and union schemas convert to `{"anyOf": [...]}` with no `type`, which is not a valid Anthropic `input_schema`
