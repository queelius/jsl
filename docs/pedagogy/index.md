# Learning from JSL's Implementation

This guide is for programmers who want to understand **how JSL is implemented**, not just how to use it. JSL is designed as a pedagogical artifact—a codebase you can learn from.

## Who This Is For

- CS students learning about interpreters and language implementation
- Developers curious about how closures and environments work
- Anyone interested in serialization, distributed computing, or language design
- Readers of SICP who want to see similar ideas in a modern Python codebase

## The Core Insights

Each module in JSL embodies one or more key insights. Here are the "aha moments" to look for:

### 1. Homoiconicity via JSON

**The insight**: If your code IS data (and vice versa), serialization becomes trivial.

Traditional languages separate code from data. A Python function is not the same kind of thing as a Python list. This makes serialization hard—you need special machinery to convert code into data.

JSL eliminates this distinction. A JSL program is a JSON array. A JSL closure is a JSON object. There's no conversion needed because code was data all along.

**Where to see it**: Compare `["lambda", ["x"], ["+", "x", 1]]` with Python's `lambda x: x + 1`. The JSL version can be `json.dumps()`ed directly.

### 2. Environments as Linked Lists

**The insight**: Lexical scoping is just linked list lookup.

An environment is a dictionary of bindings plus a pointer to a parent environment. Variable lookup walks the chain until it finds a match (or fails).

```python
class Env:
    def __init__(self, bindings=None, parent=None):
        self.bindings = bindings or {}
        self.parent = parent

    def get(self, name):
        if name in self.bindings:
            return self.bindings[name]
        elif self.parent:
            return self.parent.get(name)
        raise SymbolNotFoundError(name)
```

**Where to see it**: `jsl/core.py`, the `Env` class. Notice how `extend()` creates a new environment with the current one as parent.

### 3. Closures = Code + Environment

**The insight**: A function "remembers" where it was defined by capturing a reference to that environment.

When you create a lambda, you save three things: the parameter names, the body expression, and the current environment. When you call the lambda, you extend that captured environment with the argument bindings.

**Where to see it**: `jsl/core.py`, the `Closure` class and the lambda evaluation case in `Evaluator.eval()`.

### 4. Content-Addressable Serialization

**The insight**: Use hashes as identity, not memory addresses. Cycles resolve themselves.

The serialization challenge: closures contain environments, which contain closures, which contain environments... This can form cycles (recursive functions reference themselves).

Solution: Instead of embedding objects, embed references to objects. The reference is a content hash. If you encounter the same object twice, it gets the same hash—automatic deduplication. If you encounter a cycle, you detect it because you're already computing that hash.

**Where to see it**: `jsl/serialization.py`, especially `_serialize_value()` and the cycle detection logic.

### 5. Compilation is Just Tree Flattening

**The insight**: Converting recursive evaluation to iterative is just converting a tree to a list.

The recursive evaluator traverses the AST tree. The stack evaluator flattens the tree to postfix notation first, then processes it linearly.

`["+", 2, 3]` → `[2, 3, 2, "+"]` (push 2, push 3, call + with 2 args)

The arity (2) tells the stack machine how many items to pop.

**Where to see it**: `jsl/compiler.py`, the `compile_to_postfix()` function.

### 6. Resumability = Explicit State

**The insight**: If all your state is explicit data, you can pause and resume anywhere.

The recursive evaluator's state is implicit in Python's call stack. You can't serialize Python's call stack.

The stack evaluator's state is explicit: a value stack, a program counter, an instruction list, and an environment. All of these are data. Serialize them, send them across the network, deserialize, continue.

**Where to see it**: `jsl/stack_evaluator.py`, especially the state management and `eval_partial()`.

### 7. Effects as Data (JHIP)

**The insight**: Don't DO side effects—DESCRIBE them. Let the host decide what to do.

When a JSL program wants to read a file, it doesn't call `open()`. It evaluates `["host", "@file/read", "@/path/to/file"]`, which asks the host dispatcher "please read this file." The host can grant the request, deny it, log it, mock it, or transform it.

This is capability-based security: no implicit permissions, everything explicit and auditable.

**Where to see it**: `jsl/core.py`, the `HostDispatcher` class and the `host` special form handling.

### 8. Two Evaluators, Same Semantics

**The insight**: Having two implementations that must agree forces you to be precise about semantics.

The recursive evaluator is the "reference implementation"—clear, simple, obviously correct. The stack evaluator is the "production implementation"—efficient, resumable, but more complex.

If they ever disagree, there's a bug. The unified test suite runs every test against both evaluators.

**Where to see it**: `tests/test_unified_evaluators.py`, which parametrizes tests across both evaluators.

## What Makes This Good for Learning

1. **Small codebase**: The core is ~2000 lines of Python across a few files
2. **Clean separation**: Each module has a clear responsibility
3. **Two implementations**: Compare recursive vs stack-based approaches
4. **Comprehensive tests**: 643 tests demonstrate expected behavior
5. **Real complexity**: Handles cycles, closures, special forms—not a toy
6. **Modern Python**: Dataclasses, type hints, clean idioms

## Prerequisites

To get the most from this codebase, you should be comfortable with:

- Python (functions, classes, recursion, dictionaries)
- Basic data structures (linked lists, hash tables, stacks, trees)
- JSON (arrays, objects, parsing)
- Ideally some exposure to Lisp or functional programming concepts

## Next Steps

1. **[Reading Guide](reading-guide.md)** - What order to read the source files
2. **[Evaluation Traces](evaluation-traces.md)** - Step-by-step worked examples
3. **The Academic Paper** (`paper/jsl-paper.pdf` in the repository) - Formal treatment of the key ideas
