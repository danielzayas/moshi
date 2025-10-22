# Moshi Benchmark Tasks - Selection Summary

This document explains the rationale for selecting and ranking the top 10 software engineering tasks from the Moshi repository for benchmarking purposes.

## Selection Criteria

Tasks were evaluated based on:
1. **Real-world significance**: Fixes for actual bugs/issues, not just code cleanup or dependency updates
2. **Non-triviality**: Complex problems requiring understanding of type systems, code generation, or runtime behavior
3. **Test coverage**: Commits that include test cases demonstrating the problem and validating the fix
4. **Clear problem statements**: Well-documented issues with reproducible test cases
5. **Code complexity**: Changes affecting core functionality rather than simple refactoring
6. **Language diversity**: Kotlin-focused tasks (addressing SWE-bench's Python bias and SWE-PolyBench's TypeScript/JavaScript bias)

## Task Rankings

### Rank 1: PR #948 - Fix TypeVariable/WildcardType recursion causing stackoverflows
- **Issue**: #338
- **Complexity**: High - Involves fixing recursive type resolution that causes stack overflows
- **Significance**: Critical bug affecting type system handling
- **Test coverage**: Includes comprehensive test cases for recursive types
- **Files changed**: Core type handling in `Types.java` and `Util.java`
- **Why #1**: Classic computer science problem (recursion/stack overflow) with real-world impact

### Rank 2: PR #1010 - Fix incorrect type variance on generated adapters
- **Issue**: #1009
- **Complexity**: High - Type variance in generic types during code generation
- **Significance**: Affects correctness of generated adapter code
- **Test coverage**: Regression tests for type variance edge cases
- **Files changed**: Type resolution and code generation logic
- **Why #2**: Complex type system problem specific to Kotlin/Java generics

### Rank 3: PR #987 - Fix handling of typealiases
- **Issues**: #983, #984, #985 (resolves 3 issues!)
- **Complexity**: High - Typealias unwrapping across different contexts
- **Significance**: Affects Kotlin typealias feature support in code generation
- **Test coverage**: Comprehensive typealias test cases
- **Files changed**: Type rendering and metadata handling
- **Why #3**: Multiple related issues, demonstrates thorough problem-solving

### Rank 4: PR #976 - Fix support for classes with multiple constructors
- **Issue**: #975
- **Complexity**: Medium-High - Constructor resolution in reflection-based code
- **Significance**: Affects code generation for classes with overloaded constructors
- **Test coverage**: Test cases for multiple constructor scenarios
- **Files changed**: Adapter generation and type handling
- **Why #4**: Real-world Kotlin pattern (multiple constructors) not handled correctly

### Rank 5: PR #1442 - Fix crash when combining generics and records
- **Complexity**: Medium-High - Java Records + generics interaction
- **Significance**: Crash fix with clear error message in commit
- **Test coverage**: Test demonstrating the crash and fix
- **Files changed**: Record adapter generation
- **Why #5**: Modern Java feature (Records) with clear before/after test case

### Rank 6: PR #1246 - Fix infinite loop with type var variance stripping
- **Complexity**: High - Infinite loop in type variable resolution
- **Significance**: Hang/infinite loop bug - severe but specific case
- **Test coverage**: Test case triggering the infinite loop
- **Files changed**: Type variable resolution logic
- **Why #6**: Another classic bug pattern (infinite loop) in complex code

### Rank 7: PR #1080 - Fix resolution of types in superclass settable properties
- **Complexity**: Medium-High - Type resolution across inheritance hierarchy
- **Significance**: Affects Kotlin property handling in inheritance
- **Test coverage**: Tests for superclass property scenarios
- **Files changed**: Type resolution for inherited properties
- **Why #7**: Object-oriented design complexity with Kotlin-specific properties

### Rank 8: PR #1311 - Fix reading property function types
- **Complexity**: Medium - Kotlin function types in properties
- **Significance**: Kotlin-specific feature (function types) not handled
- **Test coverage**: Tests for function type properties
- **Files changed**: Code generation and metadata handling
- **Why #8**: Kotlin-specific functional programming feature

### Rank 9: PR #1287 - Fix crash with annotations in annotation package
- **Complexity**: Medium - NPE when annotation package name conflicts with keyword
- **Significance**: Java NPE crash in specific namespace scenario
- **Test coverage**: Test case for annotation package edge case
- **Files changed**: Code generation annotation handling
- **Why #9**: Edge case in Java/Kotlin interop with clear crash scenario

### Rank 10: PR #1168 - R8 triggers VerifyError on KitKat devices
- **Complexity**: Medium - Platform-specific runtime error
- **Significance**: Android platform compatibility issue
- **Test coverage**: Likely includes R8/proguard configuration tests
- **Files changed**: Android-specific code
- **Why #10**: Real-world Android deployment issue affecting older devices

## Why These Tasks Are Better Than PR #1966

The example PR #1966 (Kotlin 2.1 upgrade) is primarily a dependency update that fixes build compatibility. While important, it's less suitable for benchmarking because:
- It's a version compatibility fix rather than a logic bug
- The "test" would be simply checking if the build succeeds
- Limited opportunity to demonstrate debugging/problem-solving skills

In contrast, the selected tasks:
- Require understanding complex type systems and language features
- Include meaningful test cases that validate specific behavior
- Represent real-world bugs that developers encounter
- Demonstrate both problem diagnosis and solution implementation
- Cover diverse Kotlin/Java features (generics, reflection, code generation, Android compatibility)

## Language Diversity

All tasks involve **Kotlin and Java**, addressing the lack of these languages in existing benchmarks:
- SWE-bench: ~100% Python
- SWE-Lancer: ~100% TypeScript  
- SWE-PolyBench: Mostly JavaScript/TypeScript with minimal Java

Moshi's codebase is a real-world production library combining:
- Kotlin for modern features (coroutines, nullability, data classes)
- Java for core JSON parsing and compatibility
- Annotation processing and code generation
- Android platform integration
