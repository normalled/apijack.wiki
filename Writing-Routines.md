# Writing Routines

## Overview

Routines are YAML-based workflow definitions that chain CLI commands with variables, conditions, loops, assertions, and sub-routines. They live in `~/.<cli>/routines/` (or `./routines/` in project mode).

Use routines to automate repetitive API workflows, set up test data, run integration tests, and build complex multi-step operations from simple CLI commands.

## Basic Structure

A routine needs a `name` and at least one step:

```yaml
name: list-all-pets
description: List every pet in the system
steps:
  - name: get-pets
    command: pets list
```

Each step has a `name` (required) and a `command` that maps to a CLI command path. The `description` field is optional but recommended.

## Discovering Commands

Use `-o routine-step` on any CLI command to get its YAML step definition:

```bash
petstore pets create-pet --name Buddy --species dog --age 3 -o routine-step
```

Outputs:

```yaml
- name: create-pet
  command: pets create-pet
  args:
    --name: "Buddy"
    --species: "dog"
    --age: "3"
    # --status: "" # optional -- Pet status
```

This is the fastest way to build routines. See [Command Discovery](Command-Discovery) for more detail.

## Variables

Define default values in the `variables:` block and reference them with `$` syntax:

```yaml
name: find-pets-by-species
description: List pets filtered by species
variables:
  species: "dog"
steps:
  - name: find-pets
    command: pets list
    args:
      --species: "$species"
```

Override at runtime with `--set`:

```bash
petstore routine run find-pets-by-species --set species=cat
```

Variables can reference other variables and built-in variables in their defaults:

```yaml
variables:
  run_id: "run-$_timestamp"
  owner_name: "Test Owner $_date"
```

Variable resolution order: built-in variables < routine defaults < `--set` overrides.

## Running Commands

### Flags with `args:`

The `args:` field is a map of flags to values. Flags use the same `--name` format as the CLI:

```yaml
- name: create-pet
  command: pets create-pet
  args:
    --name: "Buddy"
    --species: "dog"
    --age: "3"
```

Values can be strings, numbers, or booleans:

```yaml
args:
  --name: "Buddy"
  --age: 3
  --vaccinated: true
```

### Positional arguments with `args-positional:`

Some commands take positional arguments (like resource IDs in the URL path). Use `args-positional:` for those:

```yaml
- name: get-pet
  command: pets get
  args-positional:
    - 1
```

This is equivalent to running `petstore pets get 1` on the command line.

You can combine both:

```yaml
- name: update-pet
  command: pets update
  args-positional:
    - "$pet.id"
  args:
    --name: "New Name"
```

## Output Capture

Use `output:` to store a step's result under an alias. Reference it in later steps with `$alias.field`:

```yaml
steps:
  - name: create-owner
    command: owners create
    args:
      --name: "Alice"
      --email: "alice@example.com"
    output: new_owner

  - name: create-pet
    command: pets create-pet
    args:
      --name: "Buddy"
      --species: "dog"
      --age: "3"
    output: new_pet

  - name: adopt
    command: pets adopt-pet
    args-positional:
      - "$new_pet.id"
    args:
      --ownerId: "$new_owner.id"
```

Step outputs are also accessible by step name. Given a step named `create-owner`, both `$create-owner.id` and `$new_owner.id` work (if `output: new_owner` is set).

### Accessing nested fields

Use dot notation to drill into nested objects:

```yaml
args:
  --id: "$result.data.items.0.id"
```

### Checking step success

Every step output has a `.success` boolean:

```yaml
condition: "$previous-step.success"
```

## Conditions

The `condition:` field controls whether a step runs. When the expression evaluates to false, the step is skipped.

### Equality check

```yaml
- name: adopt-if-available
  command: pets adopt-pet
  args-positional:
    - "$pet.id"
  args:
    --ownerId: "1"
  condition: "$pet.status == available"
```

### Inequality check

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

A bare `$ref` evaluates as truthy (non-null, non-empty, non-zero):

```yaml
- name: process-if-exists
  command: pets get
  args-positional:
    - "$pet.id"
  condition: "$pet.ownerId"
```

### Literal values

`condition: "true"` always runs, `condition: "false"` always skips. Useful for temporarily disabling a step.

## Loops

### forEach

Iterate over an array from a previous step's output. Use `as:` to name the loop variable (defaults to `$item`):

```yaml
steps:
  - name: list-pets
    command: pets list
    output: all_pets

  - name: process-each
    forEach: "$all_pets"
    as: "pet"
    steps:
      - name: show-pet
        command: pets get
        args-positional:
          - "$pet.id"
```

Without `as:`, the loop variable is `$item`:

```yaml
- name: process-each
  forEach: "$all_pets"
  steps:
    - name: show-pet
      command: pets get
      args-positional:
        - "$item.id"
```

Loop blocks can contain multiple steps:

```yaml
- name: update-all
  forEach: "$all_pets"
  as: "pet"
  steps:
    - name: update-status
      command: pets update
      args-positional:
        - "$pet.id"
      args:
        --status: "pending"

    - name: verify-update
      command: pets get
      args-positional:
        - "$pet.id"
      assert: "$verify-update.status == pending"
```

### range

Generate a numeric sequence for iteration. The range is inclusive on both ends:

```yaml
- name: create-batch
  range: [1, 5]
  as: "i"
  steps:
    - name: create-pet
      command: pets create-pet
      args:
        --name: "Pet-$i"
        --species: "$_random_from(dog,cat,bird)"
        --age: "$_random_int(1,10)"
```

This creates 5 pets named Pet-1 through Pet-5.

### Loop modifiers

Both `forEach` and `range` loops support `shuffle:` and `reverse:`:

```yaml
- name: random-order
  forEach: "$all_pets"
  as: "pet"
  shuffle: true
  steps:
    - name: process
      command: pets get
      args-positional:
        - "$pet.id"
```

```yaml
- name: reverse-order
  range: [1, 10]
  as: "i"
  reverse: true
  steps:
    - name: countdown
      command: pets get
      args-positional:
        - "$i"
```

## Assertions

The `assert:` field validates step output after execution. It uses the same expression syntax as `condition:`. If the assertion fails, the step is marked as failed.

### Equality assertion

```yaml
- name: verify-pet
  command: pets get
  args-positional:
    - "$new_pet.id"
  assert: "$verify-pet.name == Buddy"
```

### Inequality assertion

```yaml
- name: check-status
  command: pets get
  args-positional:
    - "$pet.id"
  assert: "$check-status.status != adopted"
```

### Truthy assertion

```yaml
- name: check-exists
  command: pets get
  args-positional:
    - "$pet.id"
  assert: "$check-exists.id"
```

### Referencing the current step

Assertions run after the step executes, so you can reference the step's own output by its name:

```yaml
- name: get-owner
  command: owners get
  args-positional:
    - "1"
  assert: "$get-owner.name == Alice Johnson"
```

Or by its `output:` alias:

```yaml
- name: get-owner
  command: owners get
  args-positional:
    - "1"
  output: owner
  assert: "$owner.name == Alice Johnson"
```

## Error Handling

By default, a failed step stops the routine. Set `continueOnError: true` to keep going:

```yaml
- name: delete-maybe-missing
  command: pets delete
  args-positional:
    - "999"
  continueOnError: true

- name: this-still-runs
  command: pets list
```

This works on loop blocks too. If one iteration fails, the loop continues with the next item:

```yaml
- name: cleanup-all
  forEach: "$pets_to_delete"
  as: "pet"
  continueOnError: true
  steps:
    - name: delete-pet
      command: pets delete
      args-positional:
        - "$pet.id"
```

## Sub-routines

Call another routine inline with the `routine:` field. The sub-routine must exist in the routines directory:

```yaml
- name: setup
  routine: create-test-data
```

This dispatches `routine run create-test-data` internally. The sub-routine runs with its own variable defaults, but you can pass overrides through `args`:

```yaml
- name: setup
  routine: create-test-data
  args:
    --set-owner_name: "Custom Owner"
    --set-pet_count: "5"
```

Sub-routine args use the `--set-` prefix to pass variable overrides (mirroring the CLI's `--set key=value` syntax).

## Built-in Variables

These variables are available in every routine without declaration:

| Variable | Description | Example value |
|----------|-------------|---------------|
| `$_timestamp` | Unix epoch seconds | `1711843200` |
| `$_date` | ISO date (YYYY-MM-DD) | `2026-03-31` |

Both are resolved once when the routine starts, so all references within a single run produce the same value.

## Built-in Functions

Functions generate dynamic values. They are resolved each time they are encountered.

### `$_uuid`

Generates a random UUID v4:

```yaml
args:
  --email: "$_uuid@example.com"
```

### `$_random_hex_color`

Generates a random hex color string:

```yaml
args:
  --color: "$_random_hex_color"
  # e.g. "#a3f2c1"
```

### `$_random_int(min,max)`

Generates a random integer in the inclusive range [min, max]:

```yaml
args:
  --age: "$_random_int(1,15)"
```

### `$_random_from(a,b,c,...)`

Picks a random value from the comma-separated list:

```yaml
args:
  --species: "$_random_from(dog,cat,bird,fish,rabbit)"
```

### `$_random_distinct_from(a,b,c,...)`

Picks from the list without repeating until all values have been used. The pool resets at the start of each loop block and refills when exhausted:

```yaml
- name: create-unique-pets
  range: [1, 5]
  as: "i"
  steps:
    - name: create-pet
      command: pets create-pet
      args:
        --name: "Pet-$i"
        --species: "$_random_distinct_from(dog,cat,bird,fish,rabbit)"
```

With 5 species and 5 iterations, each species is used exactly once (in random order).

## Meta-commands

Meta-commands are built-in commands that provide control flow beyond what standard steps offer.

### `wait-until`

Polls a command repeatedly until it returns a truthy result. Useful for waiting on asynchronous operations:

```yaml
- name: wait-for-adoption
  command: wait-until
  args-positional:
    - "pets get"
  args:
    --id: "$pet.id"
    --interval: 5
    --timeout: 60
```

This runs `pets get --id <id>` every 5 seconds for up to 60 seconds, succeeding as soon as the command returns a truthy (non-null, non-empty) result.

| Arg | Default | Description |
|-----|---------|-------------|
| `--interval` | `3` | Seconds between polls |
| `--timeout` | `120` | Maximum seconds to wait |

All other args are passed through to the polled command.

### `session refresh`

Re-authenticates mid-routine. Useful for long-running routines where sessions may expire:

```yaml
- name: refresh-auth
  command: session refresh
```

## Dry Run

Preview a routine without executing commands:

```bash
petstore routine run my-routine --dry-run
```

Each step prints its resolved command and arguments without making API calls:

```
[1] create-owner: owners create --name Alice --email alice@example.com
[2] create-pet: pets create-pet --name Buddy --species dog --age 3
```

## Validating Routines

Check a routine's YAML structure before running it:

```bash
petstore routine validate my-routine
```

## Full Example

A multi-step Petstore routine that creates an owner, creates pets, adopts them all, verifies the adoptions, and cleans up:

```yaml
name: full-lifecycle
description: Create owner and pets, adopt all pets, verify, then clean up
variables:
  owner_name: "Test Owner"
  owner_email: "test-$_timestamp@example.com"
  pet_count: 3

steps:
  # ── Create an owner ──────────────────────────────────────────────
  - name: create-owner
    command: owners create
    args:
      --name: "$owner_name"
      --email: "$owner_email"
    output: owner

  # ── Create pets using a range loop ───────────────────────────────
  - name: create-pets
    range: [1, 3]
    as: "i"
    steps:
      - name: create-pet
        command: pets create-pet
        args:
          --name: "Pet-$i"
          --species: "$_random_distinct_from(dog,cat,bird)"
          --age: "$_random_int(1,10)"
        output: pet

  # ── List available pets ──────────────────────────────────────────
  - name: list-available
    command: pets list
    args:
      --status: "available"
    output: available_pets

  # ── Adopt all available pets to our owner using forEach ──────────
  - name: adopt-all
    forEach: "$available_pets"
    as: "pet"
    steps:
      - name: adopt-pet
        command: pets adopt-pet
        args-positional:
          - "$pet.id"
        args:
          --ownerId: "$owner.id"

  # ── Verify adoptions ────────────────────────────────────────────
  - name: verify-owner
    command: owners get
    args-positional:
      - "$owner.id"
    output: owner_detail

  - name: verify-pets-adopted
    forEach: "$owner_detail.pets"
    as: "adopted_pet"
    steps:
      - name: check-status
        command: pets get
        args-positional:
          - "$adopted_pet.id"
        assert: "$check-status.status == adopted"

  # ── Clean up: delete pets then owner ─────────────────────────────
  - name: cleanup-pets
    forEach: "$owner_detail.pets"
    as: "pet"
    continueOnError: true
    steps:
      - name: delete-pet
        command: pets delete
        args-positional:
          - "$pet.id"

  - name: cleanup-owner
    command: owners delete
    args-positional:
      - "$owner.id"
    continueOnError: true
```

Run it:

```bash
petstore routine run full-lifecycle
```

Override defaults:

```bash
petstore routine run full-lifecycle --set owner_name="QA Owner" --set pet_count=5
```

Preview without executing:

```bash
petstore routine run full-lifecycle --dry-run
```
