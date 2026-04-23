# Routine Conditions & Assertions

`condition:` decides **whether a step runs**. `assert:` decides **whether a step counts as passing** after it ran. Both use the same expression syntax, so they are documented together.

- [Expression syntax](#expression-syntax)
- [Conditions](#conditions)
- [Assertions](#assertions)
- [Referencing the current step in assertions](#referencing-the-current-step-in-assertions)

## Expression syntax

An expression compares a `$`-reference against another reference or a literal. Whitespace around the operator is required.

| Form | Meaning |
|------|---------|
| `$a == value` | Equal (both sides coerced to string) |
| `$a == $b` | Equal to another reference |
| `$a != value` | Not equal |
| `$a` | Truthy: non-null, non-empty, non-zero |
| `true` / `false` | Literal always-run / always-skip (or always-pass / always-fail) |

Values on the right-hand side are treated as strings; quote them only if they contain spaces or special YAML characters. Equality is stringwise — `1` equals `"1"`.

There is no `&&`, `||`, `>`, `<`, or regex operator in the core expression language. For richer checks, use a [custom resolver](Project-Mode#custom-resolvers) and pair it with `$_contains(...)`-style truthy/falsy returns.

## Conditions

`condition:` is evaluated **before** the step runs. When it evaluates to false, the step is skipped (not failed).

### Equality

```yaml
- name: adopt-if-available
  command: pets adopt-pet
  args-positional:
    - "$pet.id"
  args:
    --ownerId: "1"
  condition: "$pet.status == available"
```

### Inequality

```yaml
- name: skip-if-adopted
  command: pets update
  args-positional:
    - "$pet.id"
  args:
    --status: "pending"
  condition: "$pet.status != adopted"
```

### Truthy check

A bare `$ref` runs the step only if the reference resolves to a non-empty, non-zero, non-null value.

```yaml
- name: process-if-owner-set
  command: pets get
  args-positional:
    - "$pet.id"
  condition: "$pet.ownerId"
```

### Literal `true` / `false`

`condition: "false"` is the idiomatic way to temporarily disable a step without deleting it:

```yaml
- name: disabled-for-now
  command: pets delete
  args-positional:
    - "$pet.id"
  condition: "false"
```

## Assertions

`assert:` is evaluated **after** the step runs. A failed assertion marks the step as failed — which (unless `continueOnError: true` is set) stops the routine.

### Equality assertion

```yaml
- name: verify-pet
  command: pets get
  args-positional:
    - "$new_pet.id"
  output: verify
  assert: "$verify.name == Buddy"
```

### Inequality assertion

```yaml
- name: check-status
  command: pets get
  args-positional:
    - "$pet.id"
  output: check
  assert: "$check.status != adopted"
```

### Truthy assertion

Require a field to be non-empty:

```yaml
- name: require-id
  command: pets get
  args-positional:
    - "$pet.id"
  output: result
  assert: "$result.id"
```

## Referencing the current step in assertions

Assertions run after the step completes, so the step's own output is in scope. You can reference it in any of three ways:

**By `output:` alias:**

```yaml
- name: get-owner
  command: owners get
  args-positional:
    - "1"
  output: owner
  assert: "$owner.name == Alice Johnson"
```

**By step name:**

```yaml
- name: get-owner
  command: owners get
  args-positional:
    - "1"
  assert: "$get-owner.name == Alice Johnson"
```

**By prior-step alias** (when asserting on an earlier result, not this step's):

```yaml
- name: create
  command: pets create-pet
  args:
    --name: "Buddy"
  output: new_pet

- name: noop
  command: pets list
  assert: "$new_pet.id"
```

---

## See also

- [Writing Routines](Writing-Routines) — overview
- [Routine Output Capture](Routine-Output) — how `$ref` fields resolve
- [Routine Error Handling](Routine-Error-Handling) — continuing past a failed assertion
- [Routine Testing](Routine-Testing) — assertions as a test-suite primitive
- [Routine YAML Schema](Routine-YAML-Schema) — formal field reference
