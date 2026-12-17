# Recursive Descent Parser

A small, dependency-free JavaScript parser built to explore how a recursive descent parser turns source text into an abstract syntax tree (AST). A tokenizer reads the input one token at a time, and the parser uses one-token lookahead to recognize statements and expressions. The project is intended as a learning example, rather than a complete JavaScript parser.

## Supported syntax

- Semicolon-terminated expressions and empty statements (`;`)
- Blocks with nested statements (`{ ... }`)
- Integer and quoted string literals, identifiers, and `//` line comments
- Addition, subtraction, multiplication, division, and parentheses, with the usual arithmetic precedence
- Assignment to identifiers, including chained assignments such as `x = y = 42`

The parser produces nodes such as `Program`, `BlockStatement`, `ExpressionStatement`, `BinaryExpression`, and `AssignmentExpression`. It builds a syntax tree; it does not execute the program.

## Try it

Run this from the repository root with Node.js:

```js
const { Parser } = require('./src/parser');

const parser = new Parser();
const ast = parser.parse('x = 2 + 3 * 4;');

console.log(JSON.stringify(ast, null, 2));
```

The result is a `Program` containing an `ExpressionStatement`. Its `AssignmentExpression` assigns to `x`; the right-hand side is a `BinaryExpression` for `+`, with a nested `BinaryExpression` for `3 * 4`.

For a quick command-line run:

```sh
node -e "const { Parser } = require('./src/parser'); console.log(JSON.stringify(new Parser().parse('x = 2 + 3 * 4;'), null, 2))"
```

## Run the tests

```sh
node __tests__/run.js
```

The tests cover literals, statement lists, blocks, empty statements, arithmetic precedence, and assignment.

## Project layout

- `src/tokenizer.js` defines token patterns and reads tokens from the input.
- `src/parser.js` contains the recursive descent grammar and builds AST nodes.
- `__tests__/` contains parser examples and the test runner.

This is a deliberately small grammar. It does not include control flow, functions, or variable declarations.
