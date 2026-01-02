# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

JSL (JSON Serializable Language) is a network-native functional programming language where all programs and data are representable as standard JSON. It's a Lisp-like language designed for distributed computing with serializable closures and capability-based security.

**Current Version:** 0.4.0

## Development Commands

### Setup and Environment
```bash
make setup                    # Create venv and install dependencies
source .venv/bin/activate     # Activate virtual environment
make install-dev             # Install development dependencies
```

### Testing
```bash
make test                     # Run all tests with coverage
make test-only               # Run tests without coverage
make test-file TEST_FILE=tests/test_core.py::TestEvaluator::test_lambda  # Run specific test
```

### Running JSL Code
```bash
jsl --repl                   # Interactive REPL
jsl --eval '["+", 1, 2, 3]' # Evaluate expression
jsl program.jsl             # Run JSL file
make examples               # Run example programs
```

### Documentation
```bash
make docs                    # Build and serve docs locally (http://localhost:8000)
make docs-build             # Build documentation only
```

### Step Limiting (Network-Native Feature)
JSL includes step limiting for safe distributed execution:
```python
runner = JSLRunner(config={"max_steps": 1000})
```
- Prevents DOS attacks and infinite loops
- Enables pauseable/resumable computation
- Supports fair resource allocation
- See `examples/step_accounting.py` for network usage patterns

## Architecture Overview

### Core Module Structure

**Evaluation Engines:**
- `jsl/core.py` - Recursive evaluator (Env, Closure, Evaluator) - reference implementation
- `jsl/stack_evaluator.py` - Stack-based evaluator for resumable execution
- `jsl/compiler.py` - Compiler from S-expressions to JPN (JSL Postfix Notation)
- `jsl/stack_special_forms.py` - Special form handling for stack evaluator

**Language & Runtime:**
- `jsl/prelude.py` - Built-in functions (arithmetic, logic, collections, query operations)
- `jsl/runner.py` - High-level execution API (JSLRunner class)
- `jsl/serialization.py` - Content-addressable JSON serialization/deserialization
- `jsl/resources.py` - Gas metering and resource management

**APIs & Interfaces:**
- `jsl/fluent.py` - Fluent API for building JSL expressions (E, V classes)
- `jsl/sexp.py` - Lisp-style syntax parser
- `jsl/cli.py` - Command-line interface and REPL
- `jsl/eval_modes.py` - Evaluation mode configuration

### JSL Language Syntax

JSL supports two syntactic representations that compile to the same internal format:

**JSON Array Syntax (network-native):**
- Function call: `["+", 1, 2, 3]`
- Lambda: `["lambda", ["x", "y"], ["+", "x", "y"]]`
- Let binding: `["let", [["x", 5]], ["*", "x", 2]]`
- Conditional: `["if", ["=", "x", 0], "zero", "non-zero"]`

**Lisp-Style Syntax (human-friendly):**
- Function call: `(+ 1 2 3)`
- Lambda: `(lambda (x y) (+ x y))`
- Let binding: `(let ((x 5)) (* x 2))`
- Conditional: `(if (= x 0) "zero" "non-zero")`

Both syntaxes are fully interchangeable. The `jsl.sexp` module handles parsing Lisp-style syntax.

### Special Forms
These forms have special evaluation rules and are handled directly by the evaluator:
- `if` - Conditional evaluation
- `let` - Local variable binding
- `lambda` - Function creation
- `def` - Global variable definition
- `do` - Sequential evaluation
- `quote` / `@` - Prevent evaluation
- `try` - Error handling
- `host` - Host interaction
- `where` - Collection filtering (extends environment with item fields)
- `find-first` - Find first matching element in collection
- `count-where` - Count matching elements in collection
- `transform` - Data transformation (extends environment with item fields)

### String Conventions
- `"variable"` - Variable lookup
- `"@literal"` - Literal string value (@ prefix makes it a string literal)
- `"@/path"` - File paths in host interactions

### CRITICAL: Quoting and String Literal Semantics
**This is a common source of confusion - pay careful attention:**

1. **In regular JSL expressions:**
   - `"foo"` = symbol lookup (looks for variable named foo)
   - `"@foo"` = string literal "foo"

2. **The Quote Operator `["@", ...]` and Its Effects:**
   - The quote operator returns its argument WITHOUT evaluating it as JSL code
   - The quoted data is passed as-is to functions that interpret it
   
   **Example: Quote usage**
   ```json
   ["@", ["+", 1, 2]]  // Returns the list ["+", 1, 2] without evaluating it
   ```

3. **Special Forms (where, transform) - NOW WORK WITHOUT QUOTING:**
   
   **Where is now a special form:**
   - `["where", "products", [">", "price", 50]]`
   - No quoting needed - the condition is evaluated in an extended environment
   - The environment includes all fields from each item being filtered
   - Field access: `"price"` directly accesses the field (it's in the environment)
   - Root item access: `"$"` refers to the entire item for nested access
   
   **Example:**
   ```json
   ["where", "orders", ["=", ["get-path", "$", "@customer.vip"], true]]
   ```
   - `"$"` = the current order object
   - `["get-path", "$", "@customer.vip"]` = accesses order.customer.vip

4. **Transform is also a special form:**
   - `["transform", "data", ["pick", "@name", "@email"]]`
   - No quoting needed for the operation
   - The operation is evaluated with item fields in the environment
   - Operations like `pick`, `omit`, `assign` are evaluated in context
   
   **Example:**
   ```json
   ["transform", "users", 
     ["assign", "@fullName", ["str-concat", "firstName", "@", "lastName"]]]
   ```
   - `"firstName"` and `"lastName"` are field lookups (from environment)
   - `"@fullName"` is the literal string "fullName" (new field name)

5. **Common patterns:**
   - Field access in where/transform: `"fieldName"` (direct lookup)
   - String literals for field names: `"@fieldName"` 
   - Access entire item: `"$"`
   - Nested field access: `["get-path", "$", "@path.to.field"]`

6. **Key insight:**
   - `where` and `transform` are special forms that extend the environment
   - They make item fields available as variables during evaluation
   - This eliminates the need for quoting in most cases
   - The `$` binding provides access to the entire item when needed

### Effect System (JHIP)
All side effects go through the host dispatcher:
```json
["host", "@file/read", "@/path/to/file.txt"]
["host", "@print", "@Hello World"]
```

### Dual Evaluator Architecture

JSL provides two complementary evaluation strategies:

**1. Recursive Evaluator (jsl/core.py):**
- Traditional tree-walking interpreter
- Direct AST evaluation
- Reference implementation for language semantics
- Uses `Closure` objects with `Env` chains
- Best for: Development, debugging, simple execution

**2. Stack-Based Evaluator (jsl/stack_evaluator.py):**
- Compiles S-expressions to JPN (JSL Postfix Notation) bytecode
- Stack machine execution model
- Resumable computation (pause/resume across machines)
- Natural step/gas metering
- Dict-based closure representation for JSON serialization
- Best for: Distributed computing, resource-limited execution, long-running tasks

**JPN (JSL Postfix Notation):**
- Flat array of instructions in postfix order
- Example: `["+", 2, 3]` → `[2, 3, 2, "+"]` (arity precedes operator)
- Example: `["*", 2, ["+", 1, 2]]` → `[2, 1, 2, 2, "+", 2, "*"]`
- Still JSON (network-transmittable)
- Enables linear execution without tree traversal
- See `jsl/compiler.py` for compilation logic

**Both evaluators:**
- Produce identical results for all JSL programs
- Share the same prelude and special forms
- Pass the same test suite (see `tests/test_unified_evaluators.py`)

### Key Classes and Patterns

1. **Evaluator.eval()** - Main evaluation entry point for recursive evaluator
2. **StackEvaluator.eval()** - Stack-based evaluation with resumption support
3. **Env** - Immutable environment with lexical scoping via `extend()` and `get()`
4. **Closure** - Serializable function objects with captured environments
5. **HostDispatcher** - Manages capability-based host interactions
6. **ResourceBudget** - Tracks gas consumption and enforces limits
7. **JSLRunner** - High-level API that abstracts evaluator choice

### Testing Approach

Tests are organized by module:

**Core Functionality:**
- `tests/test_core.py` - Recursive evaluator tests
- `tests/test_stack_evaluator.py` - Stack evaluator tests
- `tests/test_unified_evaluators.py` - Unified tests ensuring both evaluators produce identical results
- `tests/test_both_evaluators.py` - Additional cross-evaluator validation

**Serialization:**
- `tests/test_serialization.py` - General serialization/deserialization
- `tests/test_stack_serialization.py` - Stack state serialization
- `tests/test_cycle_serialization.py` - Circular reference handling

**Language Features:**
- `tests/test_where_transform.py` - Query and transform operations
- `tests/test_path_navigation.py` - Deep object path access
- `tests/test_regex.py` - String pattern matching
- `tests/test_group_by.py` - Collection grouping
- `tests/test_objects.py` - Object/dict operations

**APIs & Tooling:**
- `tests/test_fluent.py` - Fluent API tests
- `tests/test_runner.py` - JSLRunner module tests
- `tests/test_compiler_roundtrip.py` - S-expression ↔ JPN conversion
- `tests/test_public_api.py` - Public API surface tests

**Important Testing Patterns:**
- Use pytest fixtures and parametrized tests extensively
- All new features must pass tests in BOTH evaluators
- Test both positive cases and error conditions
- Serialization tests should verify round-trip integrity
- Use `make test-file TEST_FILE=tests/test_foo.py::TestClass::test_method` for rapid iteration

### Common Development Tasks

**When implementing new built-in functions:**
1. Add to `jsl/prelude.py` in the appropriate section (arithmetic, collections, strings, etc.)
2. Add corresponding tests to relevant test file
3. Test in BOTH evaluators (recursive and stack-based)
4. Ensure function works with serialization/deserialization
5. Update documentation in docstrings

**When modifying the recursive evaluator:**
1. Core evaluation logic is in `jsl/core.py:Evaluator.eval()`
2. Special forms (if, let, lambda, etc.) are handled as separate cases in the main `eval()` method
3. Ensure serialization still works after changes
4. Run both `test_core.py` and `test_unified_evaluators.py`

**When modifying the stack evaluator:**
1. Stack evaluation logic is in `jsl/stack_evaluator.py:StackEvaluator.eval()`
2. Special forms are in `jsl/stack_special_forms.py:SpecialFormEvaluator`
3. Update compiler in `jsl/compiler.py` if changing how forms compile to JPN
4. Test resumption/serialization of stack state
5. Run both `test_stack_evaluator.py` and `test_unified_evaluators.py`

**When adding new special forms:**
1. Add to recursive evaluator's `Evaluator.eval()` in `jsl/core.py`
2. Add to stack evaluator's `SpecialFormEvaluator` in `jsl/stack_special_forms.py`
3. Update `detect_special_form()` in `jsl/stack_special_forms.py`
4. Add tests to verify both evaluators handle it identically (use `tests/test_unified_evaluators.py`)
5. Document the new form's evaluation semantics

### Academic Paper

A 10-page academic paper is available at `paper/jsl-paper.tex` covering:
- Content-addressable serialization with cycle detection
- Network-native language design philosophy
- Dual evaluator architecture
- JHIP capability-based security protocol

### Important Notes

- **The recursive evaluator is the reference implementation** - when in doubt, its behavior is canonical
- The language is purely functional at its core - all mutation happens through the host
- **Closures only serialize user-defined bindings**, not prelude functions (prelude is reconstructed on deserialization)
- The JSON representation must remain valid for network transmission
- Effect reification means side effects are data, not executed directly (see JHIP protocol)
- **Both evaluators must produce identical results** for all JSL programs
- Stack evaluator uses dict-based closures for JSON serialization; recursive uses `Closure` objects
- Use `make test-file` for rapid iteration on specific tests during development
- See TODO.md for current priorities and known issues