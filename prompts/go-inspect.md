# Prompt: Go Code Inspection

## When to use
Use this for Go services when you need architecture and risk clarity before edits.

## Copy-paste prompt
```text
Inspect this Go service and explain key architecture and risks.

Scope:
- [go files/packages]

Please include:
1) Entry points and handler flow
2) Interface boundaries and dependencies
3) Error handling and timeout behavior
4) Concurrency risks (goroutines/channels/shared state)
5) Test coverage gaps and recommended tests

Output should include exact file references.
```
