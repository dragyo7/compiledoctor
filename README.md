# CompileDoctor

An educational compiler front-end that turns compiler errors into plain-language explanations: what happened, why, and how to fix it.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-API-000000?logo=flask&logoColor=white)
![PLY](https://img.shields.io/badge/PLY-Lex%20%26%20Yacc-orange)
[![CI](https://github.com/dragyo7/compiledoctor/actions/workflows/ci.yml/badge.svg)](https://github.com/dragyo7/compiledoctor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-backend%20complete%2C%20UI%20in%20progress-yellow)

Built as my Compiler Construction semester mini-project.

## Why

Compilers report *what* went wrong but rarely *why* or *how to fix it*. CompileDoctor runs a small C-like language through a full front-end pipeline and returns beginner-friendly diagnostics alongside the AST, so students can see every stage of compilation.

## What works today

The compiler backend and its HTTP API are complete and tested:

```
Source code → Lexer → Parser → AST → Semantic analysis → Diagnostics + error recovery
```

- **Lexer and parser** built with PLY (Python Lex-Yacc)
- **AST** built from the parse tree, returned as JSON
- **Semantic analysis** with a symbol table per function: undeclared and duplicate variables, type mismatches, invalid operands
- **Educational diagnostics:** each semantic error comes with a title, what happened, why, a possible fix and an example
- **Error recovery:** the parser keeps going after a syntax error and reports every unexpected token
- **Graphviz rendering** of the AST (`backend/utils/graphviz_renderer.py`)

The web UI (`frontend/templates`) is not built yet.

## Example

```bash
curl -X POST http://127.0.0.1:5000/api/compile \
  -H "Content-Type: application/json" \
  -d '{"source": "int main() { int x = 5; return y; }"}'
```

```json
{
  "success": false,
  "diagnostics": [{
    "title": "Undeclared Identifier",
    "what_happened": "The program uses a variable that has not been declared.",
    "why": "The compiler could not find a declaration for the variable in the current scope.",
    "possible_fix": "Declare the variable before using it.",
    "example": "int x = 10;\nx = x + 1;"
  }]
}
```

The full response also includes `ast`, `semantic_errors`, `recovery_errors` and `source_code`.

## Run it

```bash
git clone https://github.com/dragyo7/compiledoctor.git
cd compiledoctor
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

python -m backend.app      # API on http://127.0.0.1:5000
python -m pytest           # 146 tests
```

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/compile` | Compile `{"source": "..."}` and return AST + diagnostics |

AST images need the Graphviz system package in addition to the Python `graphviz` library.

## Project structure

```
backend/
  app.py            Flask API
  compiler.py       pipeline orchestration (CompileDoctorCompiler)
  lexer/  parser/  ast_nodes/  semantic/  diagnostics/  recovery/  utils/
frontend/           web UI (in progress)
tests/              pytest suite, one file per stage
docs/               PRD, design, TRD, implementation plan, learning log
```

## Roadmap

- `if`, `while` and `for` (the lexer knows them; the grammar does not yet)
- Plain-language explanations for syntax errors, not only semantic ones
- Web UI: editor, token stream, AST view, symbol table, diagnostics panel
- Parse-tree visualisation
- Intermediate representation and three-address code

## Documentation

**[How it works inside](docs/INTERNALS.md)** · [PRD](docs/PRD.md) · [Design](docs/Design.md) · [Technical requirements](docs/TRD.md) · [Implementation plan](docs/ImplementationPlan.md) · [Development guide](DEVELOPMENT_GUIDE.md)

## Author

[Abhyudaya Aware](https://github.com/dragyo7) · Computer Engineering, SVPCET Nagpur

## License

[MIT](LICENSE)
