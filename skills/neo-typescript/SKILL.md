---
name: neo-typescript
description: >
  Use this skill when writing, reviewing, debugging, or architecting TypeScript code.
  Trigger for tsconfig/compiler options, strict mode, generics, conditional/mapped/template
  literal types, structural typing, ESM/CJS interop, decorators, library typing, or
  TypeScript runtime boundary issues.
license: MIT
compatibility: "Supports TypeScript 5.5 through 7.1 (including TS 6.0 default changes, TS 7.x native Go compiler, and Node.js type stripping)."
metadata:
  author: ant-gravity-devs
  version: "1.1.0"
---

# Neo TypeScript Expert Skill

This skill guides the AI Agent to write code that adheres to the strictest type safety, high maintainability, and advanced meta-programming flexibility, while thoroughly preventing runtime issues such as ESM/CJS interoperability pitfalls.

## 💡 Gotchas
*   **Aliasing Writable Reference Bypasses Readonly**: In TypeScript, `readonly` only restricts the assignment to the property itself. The internal members of the referenced object/array remain mutable. Furthermore, a readonly object can be assigned to a writable alias, which completely bypasses compiler readonly checks.
*   **Fatal Crash via Partial esModuleInterop**: Enabling `allowSyntheticDefaultImports` without `esModuleInterop` allows code to pass compile-time type checks but causes an immediate runtime crash (TypeError: default is not a function) due to the lack of `__importDefault` emit helpers in transpile output.
*   **Double Default Trap for Library Creators**: Using `export default` in libraries forces some Node.js ESM/CJS consumers to call `.default()` to access the module. Prefer **named exports** for modern ESM and dual-package libraries (`export =` is legacy CommonJS and fails under `--erasableSyntaxOnly` and native ESM).
*   **`--erasableSyntaxOnly` (TS 5.8+) & Node Type Stripping**: `enum`, `const enum`, runtime `namespace`, constructor parameter properties, and `export =` emit runtime JavaScript or require whole-program transforms, so they fail under `--erasableSyntaxOnly`, `isolatedModules`, or Node.js type stripping (`--strip-types`). Prefer `as const` objects paired with union types.
*   **TS 6.0 / 7.0 Breaking Defaults & Hard Errors**: TypeScript 6.0 flips defaults (`strict: true`, `types: []`, modern `target`) and deprecates `moduleResolution: "node"` and `baseUrl`. TypeScript 7.0/7.1 (native Go compiler) turns those deprecations into hard build errors (e.g., `TS5102`, `TS5108`).

## Version Roadmap (TS 5.5 – 7.1)
*   **TS 5.5 – 5.9**: Inferred type predicates (5.5), `--isolatedDeclarations` (5.5), `--erasableSyntaxOnly` (5.8), `import defer` and streamlined `tsc --init` (5.9).
*   **TS 6.0**: Final JS-based compiler bridge release; flips `strict: true` and `types: []` defaults, updates default `target`, deprecates `moduleResolution: "node"` and `baseUrl`.
*   **TS 7.0 / 7.1**: Native Go-powered compiler (`@typescript/native`), multi-threaded checking (`--checkers <n>`), and hard errors for options deprecated in TS 6.0.

## 📋 Static Code & Type Safety Review SOP

When asked to write, modify, refactor, or review TypeScript code, strictly execute the following workflow:

### Step 1 — Project Environment Perception (Perceive)
1. Inspect the project's `tsconfig.json` and installed TypeScript version (5.x vs 6.0 vs 7.x native compiler), focusing on `strict`, `target`, `module`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, and `types`.
2. Identify the target module format and resolution mechanism (`"moduleResolution"`: `"nodenext"` / `"node16"` / `"bundler"`—avoid deprecated `"node"`).

### Step 2 — Core Type Routing (Reason)
Based on the specific technical domain of the task, **progressively disclose** and load the corresponding reference files in the skill. Do not load all files at once to save context token space:
*   **Basics, Narrowing, Classes, & Function Design** ➡️ Load [type-system-basics.md](references/type-system-basics.md)
*   **Generic Constraints, Variance, & Advanced Types from Types** ➡️ Load [advanced-meta-types.md](references/advanced-meta-types.md)
*   **Structural Compatibility, Decorators, & ESM/CJS Interop** ➡️ Load [compatibility-and-interop.md](references/compatibility-and-interop.md)

### Step 3 — Precise Code Generation & Review (Act)
1. Ensure all generated or modified code strictly adheres to the loaded reference guidelines (e.g., never declare optional callback parameters, ensure generic type parameters appear at least twice to establish correlation).
2. For advanced type generation, recommend clear unit test assertions based on the evals configuration.

---

## 🛠️ Available Resources (Relative Paths)
*   [Type System Basics Guide](references/type-system-basics.md)
*   [Advanced Meta Types Guide](references/advanced-meta-types.md)
*   [Compatibility and Interop Guide](references/compatibility-and-interop.md)

## Official References
*   [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
*   [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
*   [TypeScript Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html)
*   [Microsoft TypeScript Blog](https://devblogs.microsoft.com/typescript/)
*   [Node.js TypeScript Support](https://nodejs.org/api/typescript.html)
