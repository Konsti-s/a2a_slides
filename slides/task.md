## Task Lifecycle - The State Machine

**Tasks move through states as agents work:**
```
submitted → working → completed ✓
                   ↘ failed ✗
                   ↘ input-required ❓ → working
```

**Key states:**
* `working` - Agent is processing your request
* `input-required` - Agent needs clarification (multi-turn!)
* `completed` / `failed` - Terminal states with results

> This is what enables real conversations - not just "call function, get result"
