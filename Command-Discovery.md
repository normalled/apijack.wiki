# Command Discovery

## Overview

Put `-o routine-step` in front of any CLI command to output its YAML step definition instead of executing it. This is the primary way to discover command signatures for building routines — it shows you exactly how to wire a command into a routine, including which args are required and which are optional.

## Basic Usage

Without the flag, a command runs normally:

```bash
apijack pets create-pet --name "Buddy" --species dog --age 3
# Output: { "id": 6, "name": "Buddy", "species": "dog", "age": 3, "status": "available" }
```

With `-o routine-step`, nothing is executed. Instead, the YAML step definition is printed:

```bash
apijack -o routine-step pets create-pet --name "Buddy" --species dog --age 3
```

Output:

```yaml
- name: create-pet
  command: pets create-pet
  args:
    --name: "Buddy"
    --species: "dog"
    --age: "3"
```

Copy this directly into a routine file as a starting point.

### Put `-o` first

`-o routine-step` also works after a generated command (`apijack pets list -o routine-step`), but in front is the safer habit. A [project command](Project-Mode#a-commands-own--o) can declare a `-o` of its own (e.g. `-o, --out <path>`); an `-o` placed after such a command is passed to it, and the command **runs**. Placed in front, such a command is rejected instead, so nothing happens by accident. The MCP `get_routine_templates` tool always puts it first.

### Give the required parameters

The command is still parsed, so it needs its required parameters: path parameters as positional arguments, and required query parameters and body properties as flags. A command missing one is rejected before any template is printed:

```
$ apijack -o routine-step pets create-pet --name "Buddy"
error: required option '--species <value>' not specified
```

`<command> --help` (or the MCP `describe_command` tool) shows which they are.

## Reading the Output

The step output tells you everything you need to know about a command's interface.

**Provided args** — every required one, plus any optional ones you passed — appear as active (uncommented) lines with your values:

```yaml
args:
  --name: "Buddy"
  --species: "dog"
  --age: "3"
```

**Optional args** appear as commented-out lines with an `# optional` annotation and a description of accepted values:

```bash
apijack -o routine-step pets list
```

```yaml
- name: list
  command: pets list
  args:
    # --species: "" # optional — Filter pets by species [dog, cat, bird, fish, rabbit]
    # --status: "" # optional — Filter pets by status [available, pending, adopted]
```

To use an optional arg, uncomment the line and fill in the value. The annotations show accepted values, so you can see constraints without consulting separate documentation.

## Building Routines from Discovery

The typical workflow for authoring a new routine:

1. Run the command you want with `-o routine-step` in front
2. Copy the YAML output into your routine file
3. Replace hardcoded values with variables (`$variable_name`)
4. Add `output:` to capture results for later steps
5. Connect steps with variable references (`$alias.field`)

## Example Workflow

This example builds a routine that creates a pet and then retrieves it to confirm the result.

### Step 1: Discover the create-pet signature

```bash
apijack -o routine-step pets create-pet --name "Buddy" --species dog --age 3
```

```yaml
- name: create-pet
  command: pets create-pet
  args:
    --name: "Buddy"
    --species: "dog"
    --age: "3"
```

### Step 2: Discover the get signature

```bash
apijack -o routine-step pets get 1
```

```yaml
- name: get
  command: pets get
  args-positional:
    - "1"
```

The pet ID is a path parameter, so it is a positional argument. In a routine it can go in `args-positional:`, or in `args:` as a flag named after the parameter (`--id`), as in the next step.

### Step 3: Compose into a routine

With both signatures in hand, compose a routine. Add `output: created` to the first step to capture its response, then reference `$created.id` in the second step:

```yaml
name: create-and-verify-pet
description: Create a pet and retrieve it to confirm the result

variables:
  pet_name: "Buddy"
  pet_species: "dog"
  pet_age: "3"

steps:
  - name: create-pet
    command: pets create-pet
    args:
      --name: "$pet_name"
      --species: "$pet_species"
      --age: "$pet_age"
    output: created

  - name: get-pet
    command: pets get
    args:
      --id: "$created.id"
```

Run it:

```bash
apijack routine run create-and-verify-pet
# or override a variable at runtime:
apijack routine run create-and-verify-pet --set pet_name="Luna"
```

See [Writing Routines](Writing-Routines) for the full routine YAML reference, including conditions, loops, and assertions.
