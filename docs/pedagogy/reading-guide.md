# Source Code Reading Guide

This guide tells you **what order to read the source files** and **what to look for** in each one. The goal is to build up understanding progressively.

## Phase 1: Core Language (Start Here)

### 1. `jsl/core.py` — The Heart of the Interpreter

**Lines**: ~500
**Time**: 30-45 minutes
**Concepts**: Environment, Closure, Evaluation, Special Forms

This is the most important file. Read it in this order:

#### First: The Data Structures (lines 1-100)

```python
class Env:
    """Lexical environment as a linked list of binding dictionaries."""
```

**Look for**:
- How `Env.get()` walks the parent chain
- How `Env.extend()` creates a new scope without mutating
- The `_is_prelude` flag that marks the boundary between user and built-in code

```python
@dataclass
class Closure:
    """A function with its captured environment."""
    params: List[str]
    body: JSLExpression
    env: Env
```

**Look for**:
- A closure is just three things: parameters, body, environment
- The `env` field is what makes closures "close over" their lexical scope

#### Second: The Evaluator (lines 100-400)

```python
class Evaluator:
    def eval(self, expr, env):
        # The main evaluation logic
```

**Look for**:
- The type dispatch: strings, numbers, lists, dicts each handled differently
- String literals (`"@foo"`) vs variable lookup (`"foo"`)
- Special form detection: `if`, `let`, `lambda`, `def`, `do`, etc.
- Function application: how arguments are evaluated, then passed to the function

**Key method**: `eval()` is the core. Trace through it with a simple expression like `["+", 1, 2]`.

#### Third: Special Forms (scattered throughout eval)

Each special form has custom evaluation rules:

| Form | Key Insight |
|------|-------------|
| `if` | Only evaluates one branch (short-circuit) |
| `let` | Creates a new environment, evaluates body in it |
| `lambda` | Captures the current environment, returns a Closure |
| `def` | Mutates the current environment (one of few mutations) |
| `do` | Evaluates in order, returns last result |
| `quote` | Returns argument WITHOUT evaluating |
| `where` | Extends environment with item fields for each element |

### 2. `jsl/prelude.py` — Built-in Functions

**Lines**: ~400
**Time**: 15-20 minutes
**Concepts**: Primitive Operations, Higher-Order Functions

This file defines what functions are available by default: `+`, `-`, `map`, `filter`, `get-path`, etc.

**Look for**:
- How Python functions become JSL functions
- The `make_prelude()` function that creates the initial environment
- Higher-order functions like `map` and `filter` that take closures as arguments
- The variadic patterns (e.g., `+` takes any number of arguments)

**Skim, don't study**: This file is more catalog than concept. Know it exists, reference as needed.

### 3. `jsl/sexp.py` — Lisp Syntax Parser

**Lines**: ~150
**Time**: 10 minutes
**Concepts**: Parsing, Tokenization

Converts `(+ 1 2 3)` to `["+", 1, 2, 3]`.

**Look for**:
- The tokenizer: how `(`, `)`, strings, numbers are recognized
- The recursive descent parser: how nested parentheses become nested arrays
- The `@` prefix handling for string literals

**Skip if**: You're not interested in parsing. The JSON syntax doesn't need this.

---

## Phase 2: Serialization

### 4. `jsl/serialization.py` — Content-Addressable Storage

**Lines**: ~250
**Time**: 30-45 minutes
**Concepts**: Hashing, Cycle Detection, Object Graphs

This is the second most important file. It's where the "network-native" promise is fulfilled.

**Read in this order**:

#### The Serializer Class

```python
class Serializer:
    def __init__(self):
        self.objects = {}      # hash -> serialized object
        self.computing = set() # cycle detection
```

**Look for**:
- How `_get_hash()` computes content hashes for closures and environments
- The cycle detection: if we're already computing a hash for an object, emit a cycle marker
- How the `objects` table stores each unique object once

#### Cycle Handling

```python
if env_id in self.computing:
    return f"cycle_{env_id:x}"  # Cycle detected!
```

**Look for**:
- Why we use the full object ID (not a counter) for cycle markers
- How closures reference environments by hash: `{"__ref__": "abc123..."}`
- The prelude boundary: we don't serialize built-in functions

#### Deserialization

```python
class Deserializer:
    def deserialize(self, data, prelude=None):
```

**Look for**:
- How the objects table is reconstructed
- Cycle resolution: matching cycle markers to actual environments
- How the prelude is reattached (it wasn't serialized)

**The tricky part**: Understanding why parent chains must be preserved (not flattened). Two closures might share a parent environment but have different local bindings.

---

## Phase 3: Stack-Based Evaluation

### 5. `jsl/compiler.py` — S-expression to JPN

**Lines**: ~100
**Time**: 15 minutes
**Concepts**: Compilation, Postfix Notation

Converts `["+", 2, 3]` to `[2, 3, 2, "+"]`.

**Look for**:
- The recursive structure: compile operands, then emit operator
- How arity is preserved (the `2` before `"+"`)
- Special form compilation: `if`, `let`, `lambda` need special handling

**The key insight**: Postfix order means operands are on the stack when the operator executes.

### 6. `jsl/stack_evaluator.py` — Stack Machine

**Lines**: ~350
**Time**: 30-45 minutes
**Concepts**: Stack Machines, Resumable Computation

**Look for**:
- The main loop: fetch instruction, execute, repeat
- The value stack: operands pushed, results pushed back
- How function calls work: pop closure and args, extend environment, evaluate body
- The `eval_partial()` method: how to pause and resume

#### Contrast with Recursive Evaluator

| Aspect | Recursive | Stack |
|--------|-----------|-------|
| State | Python call stack (implicit) | Value stack + PC (explicit) |
| Resumable | No | Yes |
| Closures | `Closure` class | Dict (JSON-native) |
| Simple? | Yes | More complex |

### 7. `jsl/stack_special_forms.py` — Special Forms for Stack

**Lines**: ~200
**Time**: 15 minutes
**Concepts**: How Special Forms Work in Stack Context

Special forms need custom handling because they don't follow normal evaluation rules.

**Look for**:
- `detect_special_form()`: how the compiler knows to emit special markers
- Each special form's stack-based implementation
- Why `if` needs to skip over the branch not taken

---

## Phase 4: Integration

### 8. `jsl/runner.py` — High-Level API

**Lines**: ~200
**Time**: 10 minutes
**Concepts**: API Design, Configuration

The `JSLRunner` class ties everything together.

**Look for**:
- How it chooses between recursive and stack evaluators
- Environment management (prelude, definitions)
- The fluent interface for building expressions

### 9. `jsl/resources.py` — Gas and Resource Limits

**Lines**: ~150
**Time**: 10 minutes
**Concepts**: Resource Management, Denial-of-Service Prevention

**Look for**:
- How gas costs are assigned to operations
- The `ResourceBudget` class and limit enforcement
- Why this matters for distributed/untrusted code

---

## Phase 5: Testing

### 10. `tests/test_unified_evaluators.py` — Proving Equivalence

**Time**: 15 minutes
**Concepts**: Property Testing, Parameterized Tests

**Look for**:
- The pytest parametrization that runs each test against both evaluators
- The adapter pattern that gives both evaluators the same interface
- How we ensure semantic equivalence

### 11. `tests/test_cycle_serialization.py` — Edge Cases

**Time**: 10 minutes
**Concepts**: Cycle Handling, Corner Cases

**Look for**:
- Recursive function serialization
- Mutual recursion
- Deeply nested environments

---

## Suggested Learning Projects

After reading the code, try these exercises:

1. **Add a new built-in function** to `prelude.py` (e.g., `str-upcase`)
2. **Add a new special form** (e.g., `unless` as sugar for `if not`)
3. **Trace an evaluation by hand** using the evaluation traces document
4. **Write a test** that runs against both evaluators
5. **Serialize a recursive function** and inspect the JSON output
6. **Implement a tiny subset** in another language (just `if`, `lambda`, `+`)

---

## Quick Reference: What's Where

| Concept | File | Key Function/Class |
|---------|------|-------------------|
| Environments | `core.py` | `Env` class |
| Closures | `core.py` | `Closure` class |
| Evaluation | `core.py` | `Evaluator.eval()` |
| Built-in functions | `prelude.py` | `make_prelude()` |
| Serialization | `serialization.py` | `Serializer.serialize()` |
| Cycle detection | `serialization.py` | `computing` set in `_get_hash()` |
| Compilation | `compiler.py` | `compile_to_postfix()` |
| Stack evaluation | `stack_evaluator.py` | `StackEvaluator.eval()` |
| Special forms (stack) | `stack_special_forms.py` | `SpecialFormEvaluator` |
| High-level API | `runner.py` | `JSLRunner` class |
| Resource limits | `resources.py` | `ResourceBudget` class |
