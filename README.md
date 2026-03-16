# @pleaseai/tree-sitter-wasms

Prebuilt WASM binaries for tree-sitter's language parsers.

Forked from [tree-sitter-wasms](https://github.com/Gregoor/tree-sitter-wasms) to include only the languages needed for PleaseAI.

**NPM Package**: https://www.npmjs.com/package/@pleaseai/tree-sitter-wasms

## Installation

```bash
pnpm add @pleaseai/tree-sitter-wasms
# or
yarn add @pleaseai/tree-sitter-wasms
# or
npm install @pleaseai/tree-sitter-wasms
```

## Usage

```ts
import treeSitterRust from "@pleaseai/tree-sitter-wasms/out/tree-sitter-rust.wasm"
parser.setLanguage(treeSitterCpp);
```

## Supported Languages

This package includes WASM binaries for tree-sitter language parsers listed in [package.json](./package.json) `devDependencies` (packages starting with `tree-sitter-`).

You can also browse all available WASM files at https://unpkg.com/browse/@pleaseai/tree-sitter-wasms@latest/out/
