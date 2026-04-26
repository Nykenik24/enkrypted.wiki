# Spec

## Format

Events must be declared like this:

### Name of the event

#### Description

Brief description of the event, how and when to use it, etc.

#### Definition

```json
{
  "kind": "enkr:<ns>:<name>",
  "data": { ... }
}
```

#### Reply (if the event has one)
```json
{
  "kind": "enkr:<ns>:<name>",
  "data": { ... },
  "repliesTo": "<id>"
}
```

---