# How CompileDoctor works inside

This follows one program through the code, then covers the design choices and what the compiler cannot do yet.

## The pipeline

`POST /api/compile` in `backend/app.py` calls `CompileDoctorCompiler.analyze()` in `backend/compiler.py`:

| Step | Code | Input → output |
|---|---|---|
| 1. Lexing | `lexer/lexer.py` | source text → tokens with line numbers |
| 2. Parsing | `parser/parser.py` | tokens → AST, using PLY's LALR(1) tables |
| 3. Semantic analysis | `semantic/analyzer.py` | AST → list of semantic errors |
| 4. Diagnostics | `diagnostics/` | semantic errors → title, what happened, why, possible fix, example |

Step 3 runs only if step 2 found no syntax errors. Type-checking a tree that was built from a broken program would
report errors the student never made.

## The language

A program is one or more functions. A function has a return type, a name, empty parentheses and a body. Statements are
variable declarations, assignments, `return` and bare expressions. Types are `int`, `float`, `char`, `bool` and `void`.

Operator precedence, lowest to highest, set by the `precedence` table in `parser.py`:

`||` → `&&` → `==` `!=` → `<` `<=` `>` `>=` → `+` `-` → `*` `/` `%` → `!` → unary `-` `+`

The expression grammar on its own is ambiguous (`1 + 2 * 3` has two parse trees). The table settles each shift/reduce conflict,
which keeps the grammar to one rule per operator instead of one non-terminal per precedence level.

## Type rules

- `int` can be used where `float` is expected. The reverse is an error, so `int x = 1.5;` is a type mismatch.
- Arithmetic gives `float` if either side is `float`, otherwise `int`.
- Comparisons give `bool`.
- `&&` and `||` need `bool` on both sides. An `int` is not treated as true or false, unlike in C.

**One mistake gives one error.** When a sub-expression fails, its type becomes `None`, and every check above it stops quietly.
Without that, one undeclared variable would also be reported as a bad operand, a bad assignment and a bad return.

**Scope.** The symbol table is cleared at the start of each function, so functions cannot see each other's variables.

## Syntax errors

`p_error` records the token, line and column, then calls PLY's `errok()` so parsing continues. The column is worked out from the
token's position and the last newline before it, because PLY only tracks lines.

The cost is noise. `int x = 1 return x;` has one mistake, a missing semicolon, but reports two unexpected tokens
(`return` and `x`). `recovery.py` has a `synchronize()` method for skipping to a safe token such as `;`, but the parser does not
call it yet.

## Known gaps

- `if`, `else`, `while` and `for` are recognised by the lexer but have no grammar rules, so using them is a syntax error.
- No function parameters or calls.
- Syntax errors are returned in `recovery_errors` with a message and position. They do not get the plain-language explanation
  that semantic errors get.
- Invalid characters are printed to the server console and skipped. They are missing from the API response.
- Reading a variable before it has a value is not reported, nor is a missing `return`.

## Tests

`python -m pytest` runs 146 tests, one file per stage. Read `tests/test_semantic_analyzer.py` for the type rules and
`tests/test_recovery.py` for error handling.
