# Routine YAML Schema

Complete field reference for routine YAML files. For a tutorial introduction, see [Writing Routines](Writing-Routines).

---

## Top-level fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Routine identifier used in `routine run <name>` |
| `description` | string | no | Human-readable description shown in `routine list` |
| `variables` | map | no | Default variable values; overridden at runtime with `--set key=value` |
| `steps` | array | yes | Ordered list of steps to execute |

```yaml
name: my-routine
description: Example workflow
variables:
  env: staging
  count: 5
steps:
  - name: first-step
    command: resources list
```

---

## Step fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Step identifier; used to reference output as `$name.field` |
| `command` | string | no | CLI command path to execute (e.g., `pets create-pet`). Omit on loop container steps. |
| `args` | map | no | Named flag arguments as `--flag: value`. Values support variable interpolation. |
| `args-positional` | array | no | Positional arguments passed before flags. Values support variable interpolation. |
| `output` | string | no | Alias for storing step output. Lets you reference the result as `$alias.field` instead of `$name.field`. |
| `condition` | string | no | Expression that must be truthy for the step to run. Skipped steps count toward `stepsSkipped`. |
| `assert` | string | no | Expression evaluated after the step succeeds. Failure marks the step as failed. |
| `continueOnError` | boolean | no | When `true`, execution continues even if this step fails or its assertion fails. Default: `false`. |
| `forEach` | string | no | Variable reference resolving to an array. Iterates over each element, running `steps` once per item. |
| `range` | [number, number] | no | Numeric range `[start, end]` (inclusive). Iterates over integers from `start` to `end`, running `steps` once per value. |
| `as` | string | no | Name for the loop variable inside `forEach` or `range` iterations. Default: `item`. |
| `shuffle` | boolean | no | When `true`, randomizes the iteration order of `forEach` or `range` items before iterating. |
| `reverse` | boolean | no | When `true`, reverses the iteration order of `forEach` or `range` items (applied after `shuffle`). |
| `steps` | array | no | Child steps executed per iteration in `forEach` or `range` loops. |

### Loop step example

```yaml
- name: process-items
  forEach: "$created.items"
  as: item
  shuffle: true
  steps:
    - name: handle-item
      command: items process
      args:
        --id: "$item.id"
```

### Range step example

```yaml
- name: create-ten-users
  range: [1, 10]
  as: i
  steps:
    - name: create-user
      command: users create
      args:
        --username: "user-$i"
```

### Sub-routine step example

```yaml
- name: run-sub
  command: routine run
  args-positional:
    - "setup-environment"
  args:
    --set-env: "$target_env"
```

---

## Variable syntax

Variables are referenced with a leading `$`. When an entire value is a single `$ref`, it resolves to the native type (object, array, number, boolean). When embedded in a string, it is interpolated as a string.

| Syntax | Resolves to |
|--------|-------------|
| `$varName` | Value of `varName` from `variables:` block |
| `$alias` | Full output object of the step that used `output: alias` |
| `$alias.field` | Single field on a step output object |
| `$alias.nested.path` | Deeply nested field using dot notation |
| `$alias.success` | Boolean — whether the step succeeded |
| `$item` | Current loop element in a `forEach` or `range` iteration (or whatever name is set via `as:`) |
| `$item.field` | Field on the current loop element |

### Resolution order

For a given `$ref`, the resolver checks in this order:

1. The active `forEach` / `range` loop variable (matched by `as` name)
2. Step outputs (stored by `name` or `output` alias)
3. Top-level `variables` (including built-ins)

Unresolved references produce a warning and resolve to an empty string in interpolated contexts.

### Interpolation example

```yaml
variables:
  prefix: "run"
  run_name: "$prefix-$_timestamp"   # resolved at startup: "run-1711900800"
steps:
  - name: create
    command: resources create
    args:
      --name: "$run_name"
      --label: "item-$item.id"      # inline interpolation
```

---

## Expression syntax

Expressions are used in `condition:` and `assert:` fields. All comparisons are string-based after resolving references.

| Form | Description | Example |
|------|-------------|---------|
| `$ref == value` | Equality — LHS ref string-equals RHS literal | `"$status == active"` |
| `$ref == $ref2` | Equality — both sides resolved | `"$a.id == $b.id"` |
| `$ref != value` | Inequality | `"$created.status != error"` |
| `$ref != $ref2` | Inequality — both sides resolved | `"$new.id != $old.id"` |
| `$ref` | Truthy check — passes when the value is non-null/non-empty/non-false | `"$created.id"` |
| `true` | Always passes | `"true"` |
| `false` | Always skips/fails | `"false"` |

Notes:
- The LHS must always be a `$ref`; bare strings on the LHS are not supported.
- Numeric comparison operators (`>`, `<`, `>=`, `<=`) are **not** supported; cast values to strings or use assertions on string-comparable fields.
- Compound expressions (`&&`, `||`) are not supported; use multiple steps with `condition:` instead.

---

## Built-in variables and functions

Built-ins are available in every routine without declaring them in `variables:`. They are evaluated once at routine startup (variables) or on each reference (functions).

### Built-in variables

| Variable | Type | Description | Example value |
|----------|------|-------------|---------------|
| `$_timestamp` | integer | Unix epoch seconds at routine start | `1711900800` |
| `$_date` | string | ISO 8601 date at routine start (UTC) | `"2024-03-31"` |

### Built-in functions

Functions are evaluated fresh on every access, making them useful for generating unique values per iteration.

| Function | Arguments | Description | Example output |
|----------|-----------|-------------|----------------|
| `$_uuid` | none | Random UUID v4 | `"550e8400-e29b-41d4-a716-446655440000"` |
| `$_random_hex_color` | none | Random hex color string | `"#a3f2c1"` |
| `$_random_int(min,max)` | `min`, `max` — integers | Random integer in `[min, max]` inclusive | `42` |
| `$_random_from(a,b,c)` | comma-separated values | Picks one value at random | `"b"` |
| `$_random_distinct_from(a,b,c)` | comma-separated values | Picks values without replacement; reshuffles when pool is exhausted | `"c"` |

The distinct pool for `$_random_distinct_from` is reset at the start of each `forEach` or `range` block.

### Function examples

```yaml
steps:
  - name: create-resource
    command: resources create
    args:
      --id: "$_uuid"
      --color: "$_random_hex_color"
      --priority: "$_random_int(1,10)"
      --env: "$_random_from(dev,staging,prod)"

  - name: assign-roles
    range: [1, 5]
    steps:
      - name: assign
        command: roles assign
        args:
          --role: "$_random_distinct_from(admin,editor,viewer,analyst,guest)"
```

---

## Assertion format

The `assert:` field takes a single expression string using the same syntax as `condition:`. It is evaluated after a step executes successfully.

```yaml
- name: create-pet
  command: pets create-pet
  args:
    --name: "$pet_name"
  output: created
  assert: "$created.name == $pet_name"
```

When an assertion fails:
- The step is marked as failed (`success: false`).
- An error message is printed: `Assert failed on "<name>": <expression>`
- Execution halts unless `continueOnError: true` is set on that step.

The assertion expression has access to the step's own output because the step result is stored in `stepOutputs` before the assertion runs.

---

## Meta-commands

Meta-commands are built-in commands handled by the dispatcher. They use the same `command:` field as regular CLI commands.

### `wait-until`

Polls a command repeatedly until it returns a truthy result.

```yaml
- name: wait-for-ready
  command: wait-until
  args-positional:
    - "resources get"
  args:
    --id: "$created.id"
    --interval: 5
    --timeout: 60
  output: resource
```

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| positional[0] | string | required | The command to poll |
| `--interval` | number | `3` | Seconds between polls |
| `--timeout` | number | `120` | Maximum seconds to wait before throwing a timeout error |
| any other flag | any | — | Forwarded to the polled command |

A result is considered truthy when it is not `0`, `null`, `undefined`, `""`, or an empty array. Returns the final truthy result, so the output can be captured with `output:`.

### `session refresh`

Calls the CLI's `refreshSession` hook to renew credentials mid-routine.

```yaml
- name: refresh-auth
  command: session refresh
```

Returns `{ refreshed: true }` on success.

### `routine run`

Runs a named sub-routine inline. Variable overrides can be passed as `--set-<key>: value` arguments.

```yaml
- name: run-sub
  command: routine run
  args-positional:
    - "setup-environment"
  args:
    --set-env: "$target_env"
```

The sub-routine shares the same dispatcher context but maintains its own variable scope. If the sub-routine fails, the step throws and halts the parent routine (unless `continueOnError: true`).
