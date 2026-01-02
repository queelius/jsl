# JSL Design Rationale and Specification

This document captures the design decisions, tradeoffs, and philosophical commitments underlying JSL. It serves as the authoritative reference for language semantics when the implementations (recursive evaluator, stack evaluator) or documentation are ambiguous.

## Core Philosophy

### The One Insight

If you take away only one thing from studying JSL:

> **Code-as-data enables mobility.**

Homoiconicity—the property that code and data share the same representation—makes serialization trivial. A JSL closure isn't some opaque runtime object; it's a JSON structure containing parameters, body, and captured environment. This is why JSL can transmit functions over HTTP, store them in databases, and resume them on different machines.

### Canonical Representation

**JSON is canonical; Lisp syntax is convenience.**

- The JSON array syntax `["+", 1, 2]` is the "real" JSL
- The Lisp syntax `(+ 1 2)` exists for human authoring and REPL interaction
- Network transmission, storage, and serialization always use JSON
- The `jsl.sexp` parser is a convenience layer, not a fundamental part of the language

### JSON All the Way Down

**This is a firm principle, not a performance tradeoff.**

Even JPN (JSL Postfix Notation) bytecode is JSON. Even paused execution state is JSON. This choice prioritizes:

- **Debuggability**: You can inspect any JSL artifact with standard JSON tools
- **Interoperability**: Any system that handles JSON can handle JSL
- **Simplicity**: No binary formats, no special serialization protocols

If bandwidth is a concern, use transport-layer compression (gzip, brotli). The logical format stays JSON.

---

## Language Semantics

### Specification Authority

**Prose documentation is the spec.**

When the recursive evaluator and stack evaluator disagree on behavior, neither is automatically "correct." The intended semantics are defined by the documentation. Both implementations could have bugs. The unified test suite (`test_unified_evaluators.py`) encodes expected behavior but is not the ultimate authority—the tests themselves could be wrong.

### Evaluation

#### Determinism

**Determinism applies to the evaluator, not prelude functions.**

The JSL evaluation model is deterministic: given the same expression and environment, evaluation produces the same result. However, prelude functions can include non-deterministic operations (like `random-uuid` via host calls). This is the host's domain, not JSL's concern.

#### The `let` Form

**JSL's `let` matches Scheme's `let` (not `let*`).**

Bindings are evaluated in the outer environment before creating the new scope. Later bindings cannot reference earlier ones in the same `let`:

```jsl
(let ((a 1) (b a))  ; ERROR: 'a' not visible when evaluating 'b'
  ...)
```

This is a deliberate simplification. Use nested `let` for sequential bindings:

```jsl
(let ((a 1))
  (let ((b a))    ; OK: 'a' is in scope
    ...))
```

Use `def` for recursive bindings.

#### The `def` Form

**Serializing mid-`def` is undefined behavior.**

When `def` executes, it mutates the environment to add the new binding. For recursive functions, this creates a cycle (the closure's captured environment contains a reference to itself). If you somehow serialize a closure while `def` is executing (e.g., in a debugger), the environment may be in an inconsistent state. This is not a supported operation.

### Strings and Symbols

#### The `@` Prefix

**`"@hello"` is the string `"hello"`; `"hello"` is a variable lookup.**

This convention allows strings to serve dual purposes without requiring a separate symbol type in JSON.

#### Escaping the `@`

**Use the quote operator for literal `@`-prefixed strings.**

To represent the string `"@hello"` (with the `@` included):

```jsl
["@", "@hello"]   ; Returns the string "@hello"
```

The quote operator returns its argument unevaluated, so `"@hello"` passes through as-is.

### Special Forms

#### Field Shadowing in `where` and `transform`

**Item fields shadow everything, including prelude functions.**

When evaluating a condition in `where`, each item's fields are bound in the environment. If an item has a field named `map` or `+`, it will shadow the prelude binding:

```jsl
; If an item has a field "length", it shadows the prelude's length function
(where items (> length 5))  ; 'length' is the field, not the function
```

Use the `$` binding to access the full item when you need to avoid shadowing:

```jsl
(where items (> (get $ "@length") 5))  ; Explicit field access
```

#### Transform Extensibility

**Not fully designed.**

The current transform operations (`pick`, `omit`, `assign`, etc.) are a fixed set. Whether user-defined functions can integrate with `transform`'s field-binding context is an open question. The ideal is uniform treatment (any function works), but this hasn't been implemented.

### Objects

#### Computed Keys

**Not currently supported.**

Object keys must be literal strings in the source. For dynamic key construction, use `set-path` or build objects programmatically:

```jsl
; Cannot do: {[computed-key]: value}
; Instead use:
(set-path {} computed-key value)
```

This could be added in the future.

### Errors

#### Flat Error Model

**All errors have type and message; no hierarchy.**

JSL uses a simple error model:
- All runtime errors are catchable by `try`
- Errors have `type` (string) and `message` (string)
- No exception hierarchy or checked/unchecked distinction

This simplicity is intentional for pedagogy. The design rationale document discusses more sophisticated error models as a teaching topic.

### Numbers

#### JSON Numeric Semantics

**JSL inherits JSON's IEEE 754 floating-point numbers.**

This means:
- No native integer type; all numbers are doubles
- Large integers (>2^53) may lose precision
- Standard floating-point edge cases apply (NaN, Infinity)

For pedagogy, this limitation is a feature: it motivates discussion of numeric representations, JSON's constraints, and bigint implementations.

---

## Serialization

### Content-Addressable Format

#### Hash Truncation

**16 hex characters (64 bits) is a pedagogical simplification.**

The SHA-256 hash is truncated for readability in examples and debugging. The birthday-bound collision probability (~2^32 objects) is acceptable for practical use. Production systems could use longer hashes if desired.

#### Alpha-Equivalence

**Hashing is structural, not semantic.**

`(lambda (x) x)` and `(lambda (y) y)` are semantically identical but have different hashes because JSL hashes syntax, not semantics. This is a deliberate choice:

- Simpler implementation
- Predictable behavior
- Semantic hashing (e.g., de Bruijn indices) would add complexity

For pedagogy, this is an opportunity to discuss program equivalence and normalization.

### Prelude Handling

**Preludes should have versioned specifications.**

The prelude is not serialized; it's reconstructed on deserialization. This means two JSL runtimes with different prelude implementations could produce different results for the same serialized closure.

The semantic contract: a prelude must implement the documented functions with the documented behavior. Future work should define a versioning scheme so runtimes can advertise prelude compatibility.

### Cycles

**Object-ID-based cycle markers.**

During serialization, cycles are detected by tracking which environments are currently being hashed. Cycle markers use the Python object ID (full hex) to ensure distinct markers for distinct environments. This was learned the hard way—a truncated counter caused hash collisions with mutually recursive functions.

---

## Dual Evaluator Architecture

### Purpose

- **Recursive evaluator**: Reference implementation for language semantics; simple, clear, obviously correct
- **Stack evaluator**: Production implementation; resumable, network-friendly, resource-metered

### Cross-Evaluator Interop

**Serialization is the canonical bridge.**

The recursive evaluator uses `Closure` class objects; the stack evaluator uses dict closures. These are not directly interchangeable. However:

1. Both serialize to the same CAS format
2. Deserialization reconstructs into the receiving evaluator's format
3. The serialization layer normalizes representations

You should not pass `Closure` objects directly to the stack evaluator. Serialize first, then deserialize into the target evaluator.

---

## Effects and Security

### Request-Based, Not Capability-Based

**JHIP is a request/grant model.**

The term "capability-based security" in the docs is arguably imprecise. True capability security uses unforgeable tokens. In JSL:

- `["host", "@file/read", ...]` is just data anyone can construct
- The host dispatcher grants or denies requests
- Security comes from the dispatcher, not from possession of a capability

The Level 2 model (removing `host` from the environment) comes closer to true capability security, but the core model is request-based.

### Async Effects

**Async is the host's responsibility entirely.**

JSL sees synchronous host operations. If a host command takes 30 seconds, JSL blocks. This is intentional:

- JSL stays simple; no async/await complexity
- The host can implement timeouts, queuing, and retry logic
- The stack evaluator's resumability helps with compute, not I/O

---

## Scope and Non-Goals

### Distributed Runtime

**Out of scope.**

The distributed computing examples in the docs are illustrative—they show what could be built with JSL's primitives. There is no reference implementation of a distributed JSL runtime. Building one is left to the community or future projects.

### Type System

**Not a priority.**

Keeping JSL dynamically typed is intentional. Types add complexity that distracts from the core pedagogy. If types are desired, they should be a separate external layer (linter, documentation tool), not part of core JSL.

---

## Pedagogy

### Target Audience

**Broad audience with varying entry points.**

JSL serves:
- CS undergrads learning programming languages
- Working developers exploring interpreter implementation
- SICP self-studiers wanting modern Python examples
- Anyone curious about serialization and distributed computing

The pedagogical materials (`docs/pedagogy/`) provide multiple depth levels.

### Competitive Landscape

JSL exists alongside:
- **SICP/Scheme**: Metacircular evaluators in Scheme
- **Make a Lisp**: Step-by-step interpreter tutorials
- **Crafting Interpreters**: Bob Nystrom's comprehensive guide

JSL's unique niche: **JSON-native representation + serializable closures + dual evaluator architecture**. No other pedagogical project combines these exactly.

### Biggest Lesson Learned

**Cycle handling in serialization is subtle.**

The hash collision bug—where different environments got the same cycle marker—revealed deep issues about identity in object graphs. This is now one of the most valuable pedagogical topics in JSL.

---

## Summary of Design Commitments

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Canonical syntax | JSON | Network-native, universal tooling |
| Bytecode format | JSON (JPN) | Debuggability over efficiency |
| Prelude serialization | Reconstruct, don't serialize | Portability, prelude evolution |
| Evaluator authority | Prose docs | Both impls could have bugs |
| `let` semantics | Scheme's `let` | Simplicity |
| Error model | Flat (type + message) | Pedagogical clarity |
| Numeric type | JSON floats | JSON compatibility |
| Security model | Request-based | Simplicity; true capabilities too complex |
| Type system | None | Out of scope |
| Distributed runtime | None | Out of scope |
| Hash truncation | 64-bit | Pedagogical readability |
| Alpha-equivalence | Not normalized | Simpler hashing |

---

*This document captures design decisions as of JSL v0.4.0. It should be updated as the language evolves.*
