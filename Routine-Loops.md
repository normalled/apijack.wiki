# Routine Loops

Loops let a routine run the same steps many times — once per item in an array, or across a numeric range. apijack supports two loop forms (`forEach` and `range`) and two modifiers (`shuffle`, `reverse`) that compose with both.

- [forEach](#foreach) — iterate over an array from a previous step's output
- [range](#range) — iterate over a numeric sequence
- [Loop modifiers](#loop-modifiers) — `shuffle`, `reverse`
- [Loop variables](#loop-variables) — `as:` and the default `$item`
- [Errors in loops](#errors-in-loops) — `continueOnError` on a loop block
- [Examples](#examples) — six real-world patterns

> For loop **field definitions**, see [Routine YAML Schema](Routine-YAML-Schema). This page is the tutorial.

## forEach

`forEach` takes a reference to an array and runs its `steps:` once per element:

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

`forEach:` accepts any reference that resolves to an array:

- A step output alias: `forEach: "$all_pets"`
- A nested field: `forEach: "$response.data.items"`
- A routine variable: `forEach: "$ids"` (when `variables.ids` is a YAML list)

If the reference doesn't resolve to an array, the loop is skipped with a warning.

## range

`range` generates a numeric sequence. The range is **inclusive on both ends**:

```yaml
- name: create-batch
  range: [1, 5]
  as: "i"
  steps:
    - name: create-pet
      command: pets create-pet
      args:
        --name: "Pet-$i"
```

`range: [1, 5]` produces `1, 2, 3, 4, 5` — five iterations.

`range` bounds must be literal numbers — they are not resolved as expressions. If you need a dynamic count, use `forEach` over a variable-backed array instead:

```yaml
variables:
  ids: [1, 2, 3, 4, 5]
steps:
  - name: batch
    forEach: "$ids"
    as: "i"
    steps: [...]
```

## Loop modifiers

`shuffle: true` randomises iteration order. `reverse: true` flips it. They apply to both `forEach` and `range`:

```yaml
- name: randomise
  forEach: "$all_pets"
  as: "pet"
  shuffle: true
  steps: [...]

- name: countdown
  range: [1, 10]
  as: "i"
  reverse: true
  steps: [...]
```

When both are set, `shuffle` runs first, then `reverse`.

## Loop variables

Inside a loop's `steps:`, the current element is exposed under a variable name.

- With `as: "pet"` → reference it as `$pet`, fields as `$pet.id`
- Without `as:` → the default name is `$item`

```yaml
# default name
- name: loop-default
  forEach: "$all_pets"
  steps:
    - name: fetch
      command: pets get
      args-positional:
        - "$item.id"
```

For `range` loops, the loop variable is the numeric value itself (no `.id` suffix needed):

```yaml
range: [1, 5]
as: "i"
steps:
  - name: echo
    command: pets get
    args-positional:
      - "$i"
```

### `$_random_distinct_from` and loops

The `$_random_distinct_from(...)` resolver draws from a pool without repeats, and **its pool resets at the start of each loop block**. This makes it perfect for generating unique test data across a fixed number of iterations:

```yaml
range: [1, 3]
as: "i"
steps:
  - name: create
    command: pets create-pet
    args:
      --species: "$_random_distinct_from(dog,cat,bird)"
```

Three iterations + three species → each species used exactly once, in random order. If the range is longer than the pool, the pool refills once exhausted.

## Errors in loops

By default, a step failure stops the entire routine — including aborting the remaining loop iterations. Set `continueOnError: true` on the loop block to keep iterating past failed iterations:

```yaml
- name: cleanup-all
  forEach: "$pets_to_delete"
  as: "pet"
  continueOnError: true
  steps:
    - name: delete
      command: pets delete
      args-positional:
        - "$pet.id"
```

`continueOnError` on the **loop block** applies to the whole iteration: if any step in the block fails, the loop moves to the next item. To continue past a single step while still failing the loop on other errors, set `continueOnError: true` on that specific step instead.

---

## Examples

### 1. Process each item returned by a list command

The most common pattern: list a resource, then operate on each entry.

```yaml
name: cancel-pending-adoptions
description: Cancel every pending adoption request
steps:
  - name: list-pending
    command: adoptions list
    args:
      --status: "pending"
    output: pending

  - name: cancel-each
    forEach: "$pending"
    as: "adoption"
    steps:
      - name: cancel
        command: adoptions cancel
        args-positional:
          - "$adoption.id"
```

### 2. Nested forEach: for each owner, for each pet

Loops compose. The inner loop's `as:` name replaces the outer loop's in scope — so if you need outer-item data inside an inner loop, capture it in a step output first and reference the output.

```yaml
name: audit-all-pets
description: Walk every owner's pet collection and verify status
steps:
  - name: list-owners
    command: owners list
    output: owners

  - name: for-owner
    forEach: "$owners"
    as: "owner"
    steps:
      - name: get-detail
        command: owners get
        args-positional:
          - "$owner.id"
        output: owner_detail

      - name: for-pet
        forEach: "$owner_detail.pets"
        as: "pet"
        steps:
          - name: verify
            command: pets get
            args-positional:
              - "$pet.id"
            assert: "$verify.ownerId == $owner_detail.id"
```

Inside `for-pet`, `$owner_detail` stays resolvable because it's a step output (shared across iterations), while `$owner` would not — the inner `forEachItem` shadowed it.

### 3. forEach with a per-iteration conditional skip

`condition:` inside a loop's steps runs per iteration. Use it to filter without filtering the source array.

```yaml
name: adopt-available-only
description: Adopt every pet in the list, skipping already-adopted ones
variables:
  adopter_id: "1"
steps:
  - name: list-pets
    command: pets list
    output: all_pets

  - name: adopt-each
    forEach: "$all_pets"
    as: "pet"
    steps:
      - name: adopt
        command: pets adopt-pet
        args-positional:
          - "$pet.id"
        args:
          --ownerId: "$adopter_id"
        condition: "$pet.status == available"
```

Steps whose `condition:` evaluates to false are counted as skipped (not failed) and leave the loop intact.

### 4. Pagination: range over pages, forEach over items

When an API returns paged results, combine `range` (for page numbers) with `forEach` (for items on each page).

```yaml
name: walk-all-pages
description: Visit every pet across 5 pages of results
variables:
  page_size: 20
steps:
  - name: each-page
    range: [1, 5]
    as: "page"
    steps:
      - name: fetch-page
        command: pets list
        args:
          --page: "$page"
          --pageSize: "$page_size"
        output: results

      - name: process-page
        forEach: "$results"
        as: "pet"
        steps:
          - name: touch
            command: pets get
            args-positional:
              - "$pet.id"
```

The inner loop reuses the step alias `results` — each page's output overwrites the previous page's, which is what you want here. `range` bounds must be literal numbers; to make the page count configurable, drive the outer loop from a `forEach` over a variable-backed list of page numbers instead.

### 5. range with randomised test data

Good for seeding realistic test fixtures. `$_random_distinct_from` guarantees no-duplicate species; `$_random_int` and `$_random_from` generate the rest.

```yaml
name: seed-test-pets
description: Create 5 distinct test pets with varied attributes
steps:
  - name: create-owner
    command: owners create
    args:
      --name: "Seed Owner $_date"
      --email: "seed-$_uuid@example.com"
    output: owner

  - name: create-pets
    range: [1, 5]
    as: "i"
    steps:
      - name: create
        command: pets create-pet
        args:
          --name: "Seed-Pet-$i"
          --species: "$_random_distinct_from(dog,cat,bird,fish,rabbit)"
          --age: "$_random_int(1,12)"
          --ownerId: "$owner.id"
```

Five iterations, five species, every species used exactly once.

### 6. Shuffle + `continueOnError` for resilient cleanup

When tearing down fixtures, iteration order rarely matters — but a single 404 shouldn't abort the teardown. `shuffle: true` + `continueOnError: true` handle this cleanly.

```yaml
name: teardown
description: Best-effort cleanup of any leftover test pets
steps:
  - name: list-test-pets
    command: pets list
    args:
      --namePrefix: "Seed-Pet-"
    output: leftovers

  - name: delete-each
    forEach: "$leftovers"
    as: "pet"
    shuffle: true
    continueOnError: true
    steps:
      - name: delete
        command: pets delete
        args-positional:
          - "$pet.id"
```

Each delete runs independently; failures are reported but don't stop subsequent deletes.

---

## See also

- [Writing Routines](Writing-Routines) — the overview and basic structure
- [Routine Variables](Routine-Variables) — variable scoping inside loops
- [Routine YAML Schema](Routine-YAML-Schema) — formal field reference
- [Routine Testing](Routine-Testing) — asserting on loop results
