# Evaluation Traces

This document shows **step-by-step execution** of JSL programs through both evaluators. Each trace shows exactly what happens at each step.

## How to Read These Traces

- **env** shows the current environment bindings (simplified)
- **→** indicates the result of an evaluation step
- Indentation shows nested evaluation
- The recursive and stack evaluators are shown side-by-side where instructive

---

## Trace 1: Simple Arithmetic

**Expression**: `["+", 1, 2, 3]`

### Recursive Evaluator

```
eval(["+", 1, 2, 3], env={prelude})
├── Recognize: list, first element is string "+", not a special form
├── Look up "+" in env → <built-in function add>
├── Evaluate arguments:
│   ├── eval(1, env) → 1
│   ├── eval(2, env) → 2
│   └── eval(3, env) → 3
├── Apply add to [1, 2, 3]
└── → 6
```

### Stack Evaluator

```
Compile: ["+", 1, 2, 3] → [1, 2, 3, 3, "+"]
                           ↑  ↑  ↑  ↑   ↑
                           │  │  │  │   operator
                           │  │  │  arity (3 args)
                           operands

Execute:
  PC=0: Push 1           Stack: [1]
  PC=1: Push 2           Stack: [1, 2]
  PC=2: Push 3           Stack: [1, 2, 3]
  PC=3: See arity=3
  PC=4: See op="+"       Pop 3 values, apply +, push result
                         Stack: [6]

  → 6
```

---

## Trace 2: Variable Lookup and Let Binding

**Expression**: `["let", [["x", 5]], ["*", "x", "x"]]`

### Recursive Evaluator

```
eval(["let", [["x", 5]], ["*", "x", "x"]], env={prelude})
├── Recognize: special form "let"
├── Bindings: [["x", 5]]
│   └── Evaluate 5 → 5
├── Create new environment: env' = env.extend({"x": 5})
├── Evaluate body in env':
│   eval(["*", "x", "x"], env'={x:5, parent:prelude})
│   ├── Look up "*" → <built-in multiply>
│   ├── Evaluate arguments:
│   │   ├── eval("x", env')
│   │   │   └── Look up "x" in env' → 5
│   │   └── eval("x", env') → 5
│   ├── Apply multiply to [5, 5]
│   └── → 25
└── → 25
```

### Environment Chain Visualization

```
┌─────────────────┐
│   env' (local)  │
│   x = 5         │
│   parent ───────┼──┐
└─────────────────┘  │
                     ▼
┌─────────────────┐
│  prelude        │
│  + = <add>      │
│  * = <multiply> │
│  ...            │
│  parent = None  │
└─────────────────┘
```

When we look up "x", we find it in env'. When we look up "*", we don't find it in env', so we follow the parent pointer to prelude.

---

## Trace 3: Lambda Creation and Application

**Expression**: `[["lambda", ["x"], ["+", "x", 1]], 10]`

### Recursive Evaluator

```
eval([["lambda", ["x"], ["+", "x", 1]], 10], env={prelude})
├── First element is a list (not string) → evaluate it first
├── eval(["lambda", ["x"], ["+", "x", 1]], env)
│   ├── Recognize: special form "lambda"
│   ├── params = ["x"]
│   ├── body = ["+", "x", 1]
│   ├── Capture current environment
│   └── → Closure(params=["x"], body=["+", "x", 1], env={prelude})
├── Now we have: [<Closure>, 10]
├── Evaluate argument: eval(10, env) → 10
├── Apply Closure to [10]:
│   ├── Create call environment: closure.env.extend({"x": 10})
│   │   → env' = {x: 10, parent: prelude}
│   └── Evaluate body in env':
│       eval(["+", "x", 1], env'={x:10, parent:prelude})
│       ├── Look up "+" → <add>
│       ├── eval("x", env') → 10
│       ├── eval(1, env') → 1
│       ├── Apply add to [10, 1]
│       └── → 11
└── → 11
```

### Closure Visualization

```
Closure created at definition site:
┌──────────────────────────────────┐
│  Closure                         │
│  params: ["x"]                   │
│  body: ["+", "x", 1]             │
│  env ────────────────────────────┼──► {prelude}
└──────────────────────────────────┘

At call site, we EXTEND the captured env (not the call site env):
┌─────────────────┐
│   call env      │
│   x = 10        │
│   parent ───────┼──► {prelude}  ← captured from closure
└─────────────────┘
```

---

## Trace 4: Recursive Function (Factorial)

**Expression**:
```json
["do",
  ["def", "fact",
    ["lambda", ["n"],
      ["if", ["<=", "n", 1],
        1,
        ["*", "n", ["fact", ["-", "n", 1]]]]]],
  ["fact", 3]]
```

### Recursive Evaluator

```
eval(["do", ...], env={prelude})
├── Recognize: special form "do"
├── Evaluate first expression (the def):
│   eval(["def", "fact", ["lambda", ...]], env)
│   ├── Recognize: special form "def"
│   ├── Evaluate the lambda → Closure(["n"], body, env)
│   ├── MUTATE env: env.bindings["fact"] = <Closure>
│   └── → <Closure>
├── Evaluate second expression:
│   eval(["fact", 3], env={fact:<Closure>, prelude...})
│   ├── Look up "fact" → <Closure>
│   ├── eval(3) → 3
│   └── Apply Closure(["n"], body, env) to [3]:
│       ├── env' = env.extend({"n": 3})
│       └── eval(["if", ["<=", "n", 1], 1, ["*", ...]], env')
│           ├── eval(["<=", "n", 1], env') → false (3 <= 1 is false)
│           ├── Since condition is false, evaluate else branch:
│           │   eval(["*", "n", ["fact", ["-", "n", 1]]], env')
│           │   ├── eval("n", env') → 3
│           │   ├── eval(["fact", ["-", "n", 1]], env')
│           │   │   ├── eval(["-", "n", 1]) → 2
│           │   │   └── RECURSIVE CALL: fact(2)
│           │   │       └── ... → 2
│           │   └── 3 * 2 = 6
│           └── → 6
└── → 6

Full recursion tree:
fact(3)
├── 3 <= 1? No
├── 3 * fact(2)
│   ├── 2 <= 1? No
│   ├── 2 * fact(1)
│   │   ├── 1 <= 1? Yes
│   │   └── → 1
│   └── 2 * 1 = 2
└── 3 * 2 = 6
```

### Why This Works (The Cycle)

After `def`, the environment contains:
```
env = {
  fact: Closure(["n"], body, env)  ← points back to env!
}
```

This is a cycle: `env` contains a closure that captures `env`. When `fact` calls `fact`, it looks up "fact" in its captured environment and finds itself.

---

## Trace 5: Closure Capturing Outer Variable

**Expression**:
```json
["let", [["multiplier", 3]],
  [["lambda", ["x"], ["*", "x", "multiplier"]], 7]]
```

### Recursive Evaluator

```
eval(["let", [["multiplier", 3]], ...], env={prelude})
├── Create env' = env.extend({"multiplier": 3})
├── Evaluate body in env':
│   eval([["lambda", ["x"], ["*", "x", "multiplier"]], 7], env')
│   ├── Create closure:
│   │   eval(["lambda", ["x"], ["*", "x", "multiplier"]], env')
│   │   └── Closure(["x"], ["*", "x", "multiplier"], env')
│   │       ↑ captures env' which has multiplier=3
│   ├── eval(7) → 7
│   └── Apply closure to [7]:
│       ├── call_env = closure.env.extend({"x": 7})
│       │   = {x: 7, parent: {multiplier: 3, parent: prelude}}
│       └── eval(["*", "x", "multiplier"], call_env)
│           ├── eval("x", call_env) → 7 (found in call_env)
│           ├── eval("multiplier", call_env)
│           │   ├── Not in call_env.bindings
│           │   ├── Check parent: {multiplier: 3, ...}
│           │   └── → 3
│           └── 7 * 3 = 21
└── → 21
```

### Environment Chain at Call Time

```
┌─────────────────┐
│   call_env      │
│   x = 7         │
│   parent ───────┼──┐
└─────────────────┘  │
                     ▼
┌─────────────────┐
│   env' (let)    │
│   multiplier = 3│
│   parent ───────┼──┐
└─────────────────┘  │
                     ▼
┌─────────────────┐
│   prelude       │
│   * = <mult>    │
└─────────────────┘

Looking up "x": found immediately in call_env
Looking up "multiplier": not in call_env, found in parent (env')
Looking up "*": not in call_env, not in env', found in prelude
```

---

## Trace 6: The `where` Special Form

**Expression**:
```json
["where",
  [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}],
  [">", "age", 27]]
```

### Recursive Evaluator

```
eval(["where", [...], [">", "age", 27]], env={prelude})
├── Recognize: special form "where"
├── Evaluate collection:
│   eval([{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}], env)
│   → [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]
├── For each item, evaluate condition in extended environment:
│
│   Item 1: {"name": "Alice", "age": 30}
│   ├── item_env = env.extend({"name": "Alice", "age": 30, "$": item})
│   ├── eval([">", "age", 27], item_env)
│   │   ├── eval("age", item_env) → 30  (found in item_env!)
│   │   ├── eval(27) → 27
│   │   └── 30 > 27 → true
│   └── Include in result
│
│   Item 2: {"name": "Bob", "age": 25}
│   ├── item_env = env.extend({"name": "Bob", "age": 25, "$": item})
│   ├── eval([">", "age", 27], item_env)
│   │   ├── eval("age", item_env) → 25
│   │   ├── eval(27) → 27
│   │   └── 25 > 27 → false
│   └── Exclude from result
│
└── → [{"name": "Alice", "age": 30}]
```

### Key Insight

The `where` special form **extends the environment** with the item's fields. That's why `"age"` works as a variable lookup—it's temporarily bound during condition evaluation.

---

## Trace 7: Serialization of a Closure

**Expression**: Create and serialize a closure that captures a variable.

```python
runner.execute('(let ((factor 10)) (lambda (x) (* x factor)))')
```

### What Gets Serialized

```json
{
  "__cas_version__": 1,
  "root": {"__ref__": "a1b2c3d4..."},
  "objects": {
    "a1b2c3d4...": {
      "__type__": "closure",
      "params": ["x"],
      "body": ["*", "x", "factor"],
      "env": {"__ref__": "e5f6g7h8..."}
    },
    "e5f6g7h8...": {
      "__type__": "env",
      "bindings": {
        "factor": 10
      },
      "parent": null
    }
  }
}
```

### What's NOT Serialized

- The prelude (it's reconstructed on the other side)
- Python function objects (not JSON-serializable)
- Any binding that's a built-in function

### Deserialization

When this is deserialized:
1. Create a fresh prelude environment
2. Reconstruct the user environment with `factor: 10`
3. Set the parent of the user environment to the prelude
4. Reconstruct the closure with the restored environment

---

## Stack Evaluator: Step-by-Step JPN Execution

Let's trace the stack evaluator in detail for `["+", ["*", 2, 3], 4]`.

### Compilation

```
["+", ["*", 2, 3], 4]
      └────┬────┘
           │
           ▼
Compile inner first: ["*", 2, 3] → [2, 3, 2, "*"]
Then outer: → [2, 3, 2, "*", 4, 2, "+"]
```

### Execution

```
Instructions: [2, 3, 2, "*", 4, 2, "+"]
              0  1  2   3   4  5   6

PC=0: Instruction is 2 (literal)
      Push 2 onto stack
      Stack: [2]

PC=1: Instruction is 3 (literal)
      Push 3 onto stack
      Stack: [2, 3]

PC=2: Instruction is 2 (number before operator = arity)
      Remember arity = 2

PC=3: Instruction is "*" (operator)
      Pop 2 values from stack: [3, 2] (reverse order!)
      Apply *: 2 * 3 = 6
      Push result
      Stack: [6]

PC=4: Instruction is 4 (literal)
      Push 4 onto stack
      Stack: [6, 4]

PC=5: Instruction is 2 (arity)
      Remember arity = 2

PC=6: Instruction is "+" (operator)
      Pop 2 values: [4, 6]
      Apply +: 6 + 4 = 10
      Push result
      Stack: [10]

End of instructions.
Return top of stack: 10
```

---

## Exercises

Try tracing these yourself:

1. `["if", [">", 5, 3], "yes", "no"]`

2. `["let", [["a", 1], ["b", 2]], ["+", "a", "b"]]`

3. ```json
   ["do",
     ["def", "double", ["lambda", ["x"], ["*", "x", 2]]],
     ["double", ["double", 5]]]
   ```

4. (Advanced) What's the environment chain when the inner lambda runs?
   ```json
   ["let", [["x", 1]],
     ["let", [["y", 2]],
       ["lambda", [], ["+", "x", "y"]]]]
   ```
