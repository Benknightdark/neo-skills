---
name: neo-swift
description: >
  Use this skill when writing, reviewing, debugging, or modernizing Swift code for
  iOS, macOS, server-side Swift, or shared packages. Trigger for Swift 5+ language
  features, structured concurrency, memory safety, protocols/generics, SwiftUI
  integration, and performance-sensitive code.
compatibility: "Supports Swift 5.5 through 6.4 (with Swift 5.0+ legacy compatibility). Adaptive to Apple platforms, Linux, Windows, Android, Wasm, and Server-side Swift."
metadata:
  version: "1.1.0"
  category: "Language"
---

# Modern Swift (5.0+) Expert Skill

## Trigger On
- The user asks to write, debug, refactor, or review Swift code.
- The project directory contains `*.swift`, `Package.swift`, or `*.xcodeproj`.
- Development involves iOS (SwiftUI/UIKit), macOS, or Server-side Swift (Vapor).
- Code modernization is needed (e.g., migrating to Structured Concurrency or Swift 6 language mode).

## Workflow
1. **Perceive (Version Awareness):**
   - Identify the Swift version (e.g., check `Package.swift` or build settings).
   - Determine the platform (SwiftUI vs UIKit, Server vs App).
   - Assess dependency management (Swift Package Manager, CocoaPods).
2. **Reason (Planning Phase):**
   - Evaluate the use of modern syntax (e.g., `async/await`, `Result`, `@propertyWrapper`).
   - Decide on memory management strategies (ARC, `weak/unowned`).
   - For UI tasks, prioritize SwiftUI for modern apps or UIKit for legacy support.
3. **Act (Execution Phase):**
   - Write swifty, concise code following Apple's API Design Guidelines.
   - Implement type-safe and protocol-oriented solutions.
   - Leverage **Structured Concurrency** (`Task`, `async let`) for asynchronous operations.
4. **Validate (Standard Validation):**
   - Check for memory leaks (retain cycles) using capture lists.
   - Verify Swift 6 concurrency safety (data race detection).
   - Ensure naming conventions follow the standard `lowercamelCase` for members and `PascalCase` for types.

## Feature Roadmap (Swift 5.0 - 6.4)

### Swift 5.0 - 5.4 (Foundation)
- **Result Type**: Standardized error handling.
- **Property Wrappers**: Encapsulating property logic (e.g., `@Published`).
- **Opaque Types**: Hiding implementation details (`some View`).
- **Result Builders**: DSL support for SwiftUI.

### Swift 5.5 - 5.10 (Modern Concurrency)
- **Async/Await**: Linear asynchronous code.
- **Actors**: Thread-safe state isolation.
- **Distributed Actors**: Communicating across processes.
- **Non-copyable Types**: Explicit control over object ownership.

### Swift 6.0 - 6.1 (Strict Concurrency Foundation)
- **Full Data Isolation**: Compile-time data race prevention.
- **Typed Throws**: Explicitly defining error types (`throws(MyError)`).
- **Embedded Swift**: Running Swift on restricted environments.

### Swift 6.2 - 6.4 (Modern Ergonomics & Cross-Platform Tooling)
- **Swift 6.2**: Approachable Concurrency (smoother actor isolation and task handoffs), safe non-allocating low-level types (`Span`, `InlineArray`), and **Swift Testing** (`import Testing`, `@Test`, `#expect`).
- **Swift 6.3**: `@c` and `@implementation` attributes for C interoperability, official Swift SDK for Android, and expanded Embedded Swift support.
- **Swift 6.4**: **Swift Build** as the default SwiftPM build system, `swift-subprocess` 1.0, major Wasm / `JavaScriptKit` performance improvements, and path-based debug info.

## Coding Standards
- **Conciseness**: Use trailing closures and shorthand argument names where appropriate.
- **Safety**: Prefer `if let` or `guard let` over force unwrapping (`!`).
- **Purity**: Prefer `struct` (Value Types) over `class` (Reference Types) for data models.
- **Concurrency**: Avoid `Thread.sleep` or legacy completion handlers; use structured concurrency.

## Deliver
- **Version-Optimized Code**: Provide code using the best features of the target Swift version.
- **SwiftUI/UIKit Insights**: Recommend patterns based on the UI framework used.
- **Concurrency Migration**: Provide strategies for moving to Swift 6 strict concurrency checks.

## Validate
- Ensure code compiles without warnings in the target Swift version.
- Validate that closure capture lists correctly handle object lifecycles.
- Confirm that error handling uses the `do-catch` or `throws` patterns correctly.

## Documentation
### Official References
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
- [The Swift Programming Language Guide](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)
- [Swift 6 Migration Guide](https://www.swift.org/migration/documentation/migrationguide/)
- [Swift.org Official Blog & Releases](https://www.swift.org/blog/)
- [Swift Testing Documentation](https://developer.apple.com/documentation/testing)

### Internal References
- [Swift Coding Style and Naming Conventions](reference/coding-style.md)
- [Swift Anti-Patterns and Best Practices](reference/anti-patterns.md)
- [Modern Swift Patterns Guide](reference/patterns.md)
