# ShardScript Documentation vs. Source Code Comparison Audit

**Audited Docs Repository:** `D:\repos\Rikitav\shardscript-docs` (**all 119 `.mdx` files** + `docs.json`, `AGENTS.md`, `README.md`)  
**Source of Truth:** `D:\repos\Rikitav\ShardScript` — **v0.7.0** (`SHARDSCRIPT_VERSION = "0.7.0"` in `CMakeLists.txt:5` & `ShardScript/include/shard/Definitions.hpp:68`, `HEAD = 34585ef`, plus uncommitted working-tree edit enabling `FileSystem` in `ShardScript.Framework/CMakeLists.txt`).

---

## Executive Summary

Almost the entire documentation site was authored for **ShardScript v0.5–v0.6** and predates major v0.7 architectural rewrites across the language, compiler, runtime, standard library, and C++ native library API. **Zero of the 119 `.mdx` files are fully accurate** as written.

| Documentation Tab | Total Files | Partially Outdated | Heavily Outdated / False Claims | Completely Obsolete / Removed / Placeholder |
|---|---:|---:|---:|---:|
| Getting Started & Index | 6 | 1 | 5 | 0 |
| Related Projects | 3 | 0 | 0 | 3 |
| Implementation Details | 4 | 0 | 3 | 1 |
| Syntax — Fundamentals & Control Flow | 14 | 1 | 11 | 2 |
| Syntax — OOP, Functional, Async & Resource Mgmt | 20 | 1 | 11 | 8 |
| Standard Library | 31 | 0 | 20 | 11 |
| Library Building — Concepts, Tutorials & How-To | 24 | 0 | 4 | 20 |
| Library Building — Reference | 17 | 0 | 11 | 6 |
| **Total** | **119** | **3** | **65** | **51** |

### Recommended Action Categories for Rewrite Agent
- **DELETE / REMOVE FROM `docs.json` (Removed Features & Dead APIs — 27+ pages):**
  - Syntax: `syntax/control-flow/switch-expressions.mdx`, `syntax/control-flow/switch-statements.mdx`, `syntax/object-oriented/classes.mdx` (replace with `structs.mdx`), `syntax/async/cancellation-tokens.mdx`
  - Stdlib: `stdlib/environment/environment.mdx`, `stdlib/collections/dictionary.mdx`, `stdlib/collections/queue-and-stack.mdx`, `stdlib/json/json-serializer.mdx`, `stdlib/json/json-node.mdx`, `stdlib/subprocess/process-and-processstartinfo.mdx`, `stdlib/subprocess/subprocess-io-and-lifecycle.mdx`, `stdlib/async/cancellation-token-and-source.mdx`, `stdlib/interop/native-interop.mdx`, `stdlib/reflection/type-introspection.mdx`, `stdlib/time/date-and-time.mdx`, `stdlib/debug/developer-tools.mdx`
  - Library Building: `library-building/reference/class-symbol-builder.mdx`, `library-building/reference/native-callback-helpers.mdx`, `library-building/reference/async-helpers-reference.mdx`, `library-building/reference/native-helpers-reference.mdx`, `library-building/reference/runtime-exception-reference.mdx`, `library-building/how-to/invoking-generic-methods.mdx` (or replace with `libframework` equivalents)
- **MARK EXPERIMENTAL / CURRENTLY DISABLED IN CMAKE (or defer):**
  - `ShardScript.Framework/Sockets` and `ShardScript.Framework/HttpLib` exist as rewritten multi-file libraries, but are **commented out** in `ShardScript.Framework/CMakeLists.txt` (still using pre-`8a14817` `SymbolBuilder` async patterns).
  - `ShardScript.Framework/FileSystem` uses modern `libframework` v0.7 API and is enabled in the local uncommitted `ShardScript.Framework/CMakeLists.txt`, though absent in committed `HEAD` (and all `ShardScript.Framework/*` subdirs are currently gitignored via commit `1e211fd`).
- **REWRITE FROM SCRATCH:** All remaining ~85 pages + fill `related-projects/*` placeholders + create new pages for major undocumented v0.7 features (listed in [Section 9](#9-master-inventory-of-undocumented-v070-features)).

---

## Global Cross-Cutting Breaking Changes (v0.6 → v0.7.0)

Every page rewrite must respect these codebase-wide ground truths:

### A. Language Syntax & Semantics
1. **`float`, NOT `double`:** Floating-point primitive is `float` (64-bit IEEE-754 `double` internally; `LexicalAnalyzer.cpp:136`, `Primitives.cpp:10`). `double` does not exist.
2. **Unified `struct` (reference semantics), NO `class`, NO struct inheritance:** `SourceParser.cpp:530,673` only parses `struct`, `interface`, `enum`, `delegate`. `class` is not parsed (`ClassDeclarationSyntax` and `ClassSymbol` do not exist). All user-defined `struct`s have **reference semantics** (`tests/semantic/reference_semantics.shard`, `SemanticModel.cpp:351-369`), while `PlacementAnalyzer` transparently stack-places or return-buffer-places non-escaping instances. Structs can only implement interfaces (`TypeBinder.cpp:322`: `"Base type must be an interface"`).
3. **Constructors use `new(...)`, NOT `init(...)`:** `SourceParser::read_constructor_declaration` requires `TokenType::NewKeyword` (`public new(...) { ... }` or `=> expr;`). `init(...)` is rejected at parse time.
4. **Properties & indexers use `->`, NOT `:`:** `Name -> Type { get; set; } [= expr;]` and `Name[i: int] -> Type { get; set; }` (`tests/semantic/valid_members.shard`, `indexator_bodies.shard`).
5. **Non-nullable by default (`T` vs `T?`):** Assigning `null` (or alias `nil`) to any non-nullable type (`string`, `int[]`, `struct`, interface, delegate) is a compile error (`ExpressionBinder.cpp:563-567`). Nullable types use `T?`, `??`, lifted operators, nullable casts, `default`/`default(T)`, and flow-sensitive null narrowing (`NullableFlowAnalyzer.cpp`, 29 tests in `tests/semantic/nullable_*.shard`).
6. **No `foreach` and no C-style `for`:** Only `for ident in expr { }` (NO parentheses) exists (`SourceParser.cpp:2242,2580-2603`). It iterates 4 sources: arrays (`T[]`), lazy `RangeEnumerable` (`a..b`, `a..&b`), `IEnumerable<T>`, and `IIndexable<T>` / structural `Count` + `[int]`.
7. **Arrays do NOT implement `IEnumerable<T>`:** `Primitives.cpp:13` + `Enumerables.cpp:17-30` only add `Array.Length` (PascalCase `Length`). To get `IEnumerable<T>` from an array, use `linq`'s `as_enumerable()`.
8. **Ranges (`1..5`, `1..&5`) are lazy `RangeEnumerable`, NOT `int[]`:** No `.Length`, cannot assign to `int[]`, `[1..5]` is a 1-element `RangeEnumerable[]`, and descending ranges (`3..0`) yield 0 iterations (`VirtualMachine.cpp:57-78,1743-1745`).
9. **Conditionals & loops:** Parentheses on `if`/`unless`/`while`/`until` are **optional**; braces `{ }` are **mandatory** (`SourceParser.cpp:2138,2441`). Ternary `? :` **does not exist**, while `if` expressions **are fully implemented and emitted** (`ByteCodeEmitter_Expressions.cpp:1519-1541`). `switch` statements and `switch` expressions **do not exist**.
10. **Exceptions & checked effects:** `catch` has **no parentheses** and supports 3 forms (`catch ex: T { }`, `catch T { }`, `catch { }`). `IThrowable` properties are lowercase `message` (get) and `stack_trace` (get + set). `RuntimeException` and `UndefinedBehaviour` are built-in. Unhandled throwing calls are **compile-time errors** (not warnings); propagate explicitly with the prefix **`try <expr>`** operator (`ControlFlowAnalyzer.cpp:1188-1225`). `throw` is statement-only.
11. **Pipe lambdas, NO `lambda (...)` keyword, NO inline `delegate int(int)`:** Lambdas are `|params| => expr` / `|params| { body }` (`| |` for 0 params), with parameter type inference and return-type inference (`SourceParser.cpp:2970-2991`, `ExpressionBinder_Lambdas.cpp`). No `async lambda`. Closures are shallow by-value `CaptureBox` structs (stack-placed when non-escaping); capturing `this`/instance members or generic type parameters is rejected. Named function-to-delegate conversion currently fails bytecode emission (`ByteCodeEmitter_Expressions.cpp:971`).
12. **Operators:** `&&`, `||`, `&=`, `|=` are commented out in `LexicalAnalyzer.cpp:1140-1186`. `and`/`or` work on `bool` and **short-circuit** (`ByteCodeEmitter_Expressions.cpp:650-669`); `&`/`|` do NOT work on `bool`. Compound assignment (`+=`, `-=`, `*=`, `/=`, `%=`, `^=`) **is implemented** (`ByteCodeEmitter_Assignment.cpp:250-374`). `^` is **left-associative** (`SourceParser.cpp:2702-2708`) and uses checked integer pow. Integer arithmetic checks overflow (`OverflowException`). Implicit numeric widening (`byte`/`char`/`nint`/`enum` -> `int`, any numeric -> `float`) **is supported** (`SemanticModel.cpp:435-450`).
13. **Modifiers & types that don't exist:** No `any`, no `object`, no `extern`, no `export`, no `event`. `protected` and `internal` lex/parse but `SymbolFactory::apply_modifiers` ignores them (only `Public`/`Private` exist).
14. **Deterministic cleanup & memory:** `drop { ... }` / `drop => expr;` placement-aware finalizers (`tests/semantic/drop_finalizer.shard`), `weak` fields (`tests/semantic/weak_fields.shard`), `defer { ... }` blocks, `defer v := expr;`, and nullable `IDisposable?` defers.

### B. Async & Concurrency Rewrite
1. **No compiler state machines:** `AsyncStateMachineLowering`, `MoveNext`, `IAsyncState`, `IAwaitable`, `IAwaiter`, `ResumeContinuation` are all **removed**. `OpCode::AWAIT` suspends/resumes live `CallStackFrame`s directly via `AsyncRuntime` + libuv `EventLoop` (`VirtualMachine_Async.cpp`).
2. **No `ValueTask<T>`, no `using async;`, no `Task.Wait` / `Task.Shoot` / `CancellationToken`:** Root namespace provides `Task`, `Task<T>`, `Task.Delay(ms)`, `ContinueWith(Action)` (extension on `Task` & `Task<T>`), `TaskCompletionSource<T>` (lowercase `.task` property returning `Task<T>`, `SetException(IThrowable)`), and `Action` (`AsyncTypes.cpp`).
3. **Unwrapped `async func` return types & sync `await`:** Write `async func Foo() -> int` (callers get `Task<int>`) and `async func Bar() -> void` (callers get `Task`). `await` is valid inside synchronous functions including `Main` (while `async func Main()` is an error).
4. **Structured concurrency:** Unawaited child async tasks are automatically awaited when the spawning frame returns (`wait_for_children`), unobserved faults rethrow on frame exit, and children are abandoned on exception unwind (`abandon_children`).

### C. Compiler Pipeline, Pragmatic Phase, Bytecode & Deferred-RC GC
1. **Compiler phases:** `LexicalAnalyzer` -> `SourceParser` -> `SemanticAnalyzer` (5 passes: `DeclarationCollector`, `TypeBinder`, `ExpressionBinder`, `ControlFlowAnalyzer`, `NullableFlowAnalyzer`) -> **`PragmaticAnalyzer`** (4 steps: interface vtable slots, `SinkAnalyzer`, `PlacementAnalyzer`, `LayoutGenerator`) -> `ByteCodeEmitter` -> `VirtualProgramImage` (NOT `ProgramVirtualImage`, `Semanter`, `AbstractEmiter`).
2. **Deferred Reference Counting + Slab GC (`GarbageCollector.hpp/.cpp`, `ObjectHeader.hpp`):** Primitives are inline values (no small-int cache). Objects have a 16-byte `ObjectHeader` (shape ptr, 24-bit RC + flags `YOUNG`/`LISTED_IN_ZCT`/`FINALIZED`/`MARKED`/`ENTRY_TAG`/`STACK_PINNED`, 32-bit `payloadBytes`), allocated in a non-moving `SlabAllocator` backed by **mimalloc**. Stack slots/eval entries are `STACK_PINNED` and not refcounted; only heap-to-heap pointers count references via specialized write-barrier opcodes. `reconcile()` marks roots and sweeps `m_zeroCountTable`/`m_youngTable`, clears `m_weakSlots`, and runs `drop` finalizers. **Strong reference cycles leak** (must use `weak`).

### D. Standard Library & `ShardScript.Framework`
1. **Deleted v0.6 `system/*.shard.cpp`:** Renamed to `.old` in `d5b0feb` and permanently wiped in `9fa35c7`. Every `ShardScript.Framework/system/*.shard.cpp` GitHub link across the docs is a **404**.
2. **Active framework libraries (`ShardScript.Framework/CMakeLists.txt`):** `Mathlib` (`shard.mathlib`), `Collections` (`shard.collections` — `List<T>` + delegates only), `Linq` (`shard.linq`), `Streams` (`shard.streams`, namespace `streams` — not `io`), plus `FileSystem` (`shard.filesystem` — added in uncommitted working tree). `Sockets` (`shard.sockets`, namespace `sockets`) and `HttpLib` (`shard.http`, namespace `http`) are **commented out**.
3. **Host-embedded `stdio`:** `ShardScript.Interpreter/StandardLibrary.cpp` registers only `print`, `println` (scalars, `IPrintable`, nullables), `parse_int`, `sum` (no `input`, `clear`, `Dump`, `readKey`).
4. **Completely removed libraries:** `environment`, `json`, `subprocess`, `cinterop`, `reflection`, `time`, `debug`, `strings`, `async`.

### E. Native C++ Library API (`libframework`) & Flat C ABI
1. **Deleted headers & types:** `<shard/ShardScriptLIB.hpp>`, `<shard/runtime/MethodCallState.hpp>`, `<shard/runtime/NativeAsync.hpp>`, `<shard/runtime/NativeHelpers.hpp>`, `<shard/runtime/RuntimeException.hpp>`, `CallState`, `ClassSymbol`, `TypeSymbol`, `ObjectRef`, `AsyncScope`, `AsyncValueScope`, `TYPE_*`, `TRAIT_*`, `CLASS_*`, `GarbageCollector::NullInstance`, `FieldSymbol::SlotIndex`, `shard::runtime_exception`, `VirtualMachine::SetPendingTypeArguments`.
2. **Current C++ API:** Umbrella header `#include <ShardScript.hpp>` (hard `#error` if `<Windows.h>` precedes it), `<shard/LibraryMetadata.hpp>`, `<shard/ReferenceContract.hpp>`, `<shard/semantic/SymbolBuilder.hpp>` (all `snake_case`, `StructSymbol`, no lambda overloads, `EscapeContract` on params/receivers), `<shard/libframework/*>` (`FuncHandler = void(*)(FuncCallState&)`, `AsyncFuncHandler = void(*)(AsyncFuncCallState&)`, `AsyncToken`, `ObjectInstance` by value, `Sink` [`Borrowed`/`Bounded`/`Heaped`], `ScopedPin`/`PinBatch`, `FieldView`, `ArrayView`, `NativeWrapper`, `AsyncMutex`, `ArrayAdapter`, `EnumerableAdapter`), and flat C ABI `<ShardScriptLibrary.h>` / `<ShardScriptExtern.h>` generated by `tools/capi` (`capigen`).

---

## 1. Getting Started, Index & Related Projects (9 Files)

### 1.1 `index.mdx` — `PARTIALLY OUTDATED`
- **L8:** Calls native libraries "`.shard.cpp` libraries" — repo has zero `.shard.cpp` files; libraries are multi-file CMake shared libraries exporting `ShardLib_GetMetadata`/`ShardLib_EntryPoint`, plus a flat C ABI (`ShardScriptLibrary.h`).
- **L15:** Lists `classes` — `class` is not parsed (`SourceParser.cpp:530` only parses `struct`).
- **L18:** Lists `JSON`, `HTTP`, `sockets`, `filesystem` as standard library — `JSON` is deleted, `Sockets`/`HttpLib` are commented out in `ShardScript.Framework/CMakeLists.txt`, `FileSystem` is absent in committed `HEAD`, `stdio` has no `input`.

### 1.2 `getting-started/philosophy.mdx` — `HEAVILY OUTDATED`
- **L26, 35, 71, 81:** Mentions "classes, structs, and enums" — only `struct` exists (no `class`, no struct inheritance).
- **L39–40:** Cites `VM::Run()` — actual C++ API is `snake_case`: `CompilationContext::parse_file`/`analyze_tree`/`emit_program`/`compile` -> `domain->get_virtual_machine().run()`.
- **L60–61:** Claims async compiles into state machines — removed; VM suspends `CallStackFrame`s via `OpCode::AWAIT` + `AsyncRuntime`.
- **L69:** Claims ShardScript has no REPL — **FALSE**: `shard -i`/`--interactive`/`-r`/`--repl` (`InteractiveConsole.cpp`, `VirtualMachine::run_interactive`) is implemented.
- **L45–53, 72:** Omits `drop` finalizers, `weak` fields, and `PragmaticAnalyzer` stack/return-slot placement.
- **Meta/MDX:** Missing `description` front matter; `Related articles` uses plain backticks instead of links and references removed `Classes` / `switch`.

### 1.3 `getting-started/installation.mdx` — `HEAVILY OUTDATED`
- **L15, 71–73:** References version **`0.5.1`** (`shardscript-0.5.1-*`) — current version is **`0.7.0`** (`CMakeLists.txt:5`, `Definitions.hpp:68`).
- **L43–44, 65–66, 90–91, 171, 225, 233:** Claims release zips and builds place libraries in `system/` next to `shard`. While `ShardScript.Interpreter.cpp:207,255` scans `<exe_dir>/system`, CMake outputs DLLs flat into `build/bin/` (and `Mathlib` into `build/ShardScript.Framework/Mathlib/`), and `.github/workflows/release.yml:45-53` packs `build/bin/*` flat with no `system/` subdirectory.
- **L94–143 (Standard Shards table):** Lists 16 shards including **deleted** `strings`, `json`, `time`, `environment`, `interop`/`cinterop.dll`, `debug` (`PrintGcInfo`), `reflection`, `subprocess`, `async`; claims `stdio` is a DLL (host-embedded in `StandardLibrary.cpp`, no `input`/cursor); claims `collections` has `Dictionary`/`Stack`/`Queue` (only `List<T>` exists); claims `linq` uses C# `Select`/`Where`/`OrderBy` (uses Rust-style `map`/`filter`/`fold`/`collect`); claims `http`/`socket` use namespace `net` (commented out in CMake, actual namespaces `http` and `sockets`).
- **L151–167:** Lists nonexistent `third_party/` shards (`raylib`, `Database`/SQLite3, `terminality`) — none exist in the repo.
- **L178–222, 235:** Documents nonexistent `ShardScript.LspServer` / `lsp` binary — does not exist in repo (`CMakeLists.txt` only has `ShardScript`, `ShardScript.Framework`, `ShardScript.Interpreter`; note `cppdap` is bundled in `ShardScript.Interpreter` for a planned DAP server).
- **MDX:** Raw `<h3 className=...>` HTML tags, `// install-windows.ps1` outside code fence, missing `description` front matter.

### 1.4 `getting-started/hello-world.mdx` — `HEAVILY OUTDATED`
- **L25–27:** Claims *"Every ShardScript file lives in a namespace. The entry point is a public static method named `Main` that returns `void`."* — `namespace` is optional (`TypeBinder.cpp:331`), top-level functions are implicitly `LINK_STATIC` (`DeclarationCollector.cpp:518-521`), and `ByteCodeEmitter::is_entry_point_candidate` (`ByteCodeEmitter.cpp:677-704`) only requires `name == L"Main"`, `LINK_STATIC`, 0 parameters, and `!is_async()` (not `public` or `void`).
- **L51–63 (Step 4):** Calls `input("Enter your name: ")` — **`input` does not exist** in `StandardLibrary.cpp`; Step 4 fails to compile!
- **MDX:** `&apos;` entity in heading, plain backticks in `What's next?`, `// hello.shard` outside fence, missing `description` front matter.

### 1.5 `getting-started/building-from-source.mdx` — `HEAVILY OUTDATED`
- **L8:** States CMake `3.31.6` — `CMakeLists.txt:1` & `CMakePresets.json:3-7` require **`3.30`**.
- **L30–50:** Omits `CMakePresets.json` (`x64-clang-debug`, `x64-clang-release`, `x64-clang-pgo`), build scripts (`build_debug/release/optimized.bat/.sh` building into `out/build/x64-*`), and CMake options (`ENABLE_ASAN`, `SHARD_ENABLE_AVX2`, `SHARD_ENABLE_LTO`, `SHARD_PGO_PROFILE`).
- **L54–68, 86, 94:** Shows `build/bin/system/` containing `stdio.dll`, `collections.dll`, `math.dll` — `stdio` is host-embedded (no DLL), `Collections`/`Linq`/`Streams` output flat into `build/bin/`, and `Mathlib` outputs to `build/ShardScript.Framework/Mathlib/` (no `RUNTIME_OUTPUT_DIRECTORY` override).
- **L93:** Troubleshooting mentions nonexistent `raylib`/`SQLite` MinGW skip logic; omits actual vendored deps (`libuv`, `mimalloc`, `string-intern`, `cppdap`, `nlohmann-json`).
- **MDX:** Missing `description` front matter and Markdown links in `See also`.

### 1.6 `getting-started/runtime-architecture.mdx` — `HEAVILY OUTDATED`
- **L20–101 (Pipeline):** Cites deleted `Semanter`, `SemanticValidator`, `AsyncStateMachineLowering`, `AsyncEmissionPass`, `AbstractEmiter`, `ProgramVirtualImage`, `CompilationUnit`. Actual: `TranslationUnitSyntax` -> `SemanticAnalyzer` (5 passes incl. `ControlFlowAnalyzer`, `NullableFlowAnalyzer`) -> **`PragmaticAnalyzer`** (interface slots, `SinkAnalyzer`, `PlacementAnalyzer`, `LayoutGenerator` -> `PragmaticModel`) -> `ByteCodeEmitter` -> `VirtualProgramImage`.
- **L52–54:** Calls size suffixes "SI-style" — `ExpressionBinder_Literals.cpp:76-101` uses binary powers-of-2 (`kB`/`mB`/`gB`/`tB`/`pB`, `1<<10`..`1<<50`).
- **L109–196 (Opcodes):** Lists removed opcodes (`LOAD_VARIABLE`, `STORE_VARIABLE`, `POPSTACK`, `POPSTACK_N`, `CREATE_DUPLICATE`, `MATH_MULTIPLICATION`, `MATH_LEFTSHIFT`, `CALLGENERICMETHOD`, `CALLINTERFACE`, `NEWOBJECT`, `CASTINTERFACE`). Actual names in `OperationCode.hpp`: `LOAD_LOCAL`, `STORE_LOCAL`, `LOAD_ARG`, `STORE_ARG`, `LOAD_SLOT_ADDR`, `POP`, `DUP`, `MATH_MULTIPLY`, `MATH_SHL`, `ALLOC_HEAP`, `CALLMETHODSYMBOL` (w/ `interfaceSlot` + `returnSlot`), `CALL_METHOD_INTO`, `RETURN_PLACED`, `AWAIT`, `IS_NOT_NULL`, `ASSERT_NONNULL`, `SET_FIELD_SCALAR`, `INIT_FIELD_PTR`, `SET_FIELD_NULL`, `SET_FIELD_PTR`, `FINALIZE`, `CAST_AS`, `JUMP_NULL`, `JUMP_TABLE`, `LOADENUMFIELD`, `LOAD_TYPEARGUMENT`, `LOAD_CURRENT_EXCEPTION`, `STORE_CURRENT_EXCEPTION`.
- **L204–248 (Snippet & Disassembly):** Uses invalid `public class Program` and braceless `if`/`else`; disassembly shows fabricated header lines (`; Access:`, `; Return:`, `; Parameters:`, `; Locals:`), wrong string operand `pool[0]` (actual: `literal[0]`), and impossible byte offsets (`JUMP*` takes 8-byte `size_t`, `CALLMETHODSYMBOL` is 16 bytes).
- **L255–291 (VM/`CallStackFrame`):** Eval stack is a flat fixed-stride byte region (`m_evalRegion`, 16-byte `ObjectHeader` per entry) from `FrameBlockPool`, NOT a stack of `ObjectInstance*`; no `TypeArguments` field on `CallStackFrame`; method is `process_code`, not `ProcessCode`; omits return-buffer placement and async suspension fields.
- **L293–300 (GC):** Claims small-int cache `-5..256` (does not exist; primitives are inline) and immediate refcounting (actual: deferred RC + `SlabAllocator` + `m_youngTable` + `m_zeroCountTable` + `m_weakSlots` + `drop` finalizers + mimalloc).
- **L302–381 (Event Loop/Async):** Cites deleted `AsyncScope::Delay`, `Task.Wait()`, `ResumeContinuation`, `MoveNext`, `RunOnThreadPool`, `using async;`; example `event_loop.shard` fails to compile (`using async;`, `-> Task`, `t1.Wait()`).
- **MDX:** Raw React JSX `{['...'].map(...)}` and Tailwind `<div className=...>`, missing `description`.

### 1.7 `related-projects/index.mdx` — `COMPLETELY OBSOLETE / PLACEHOLDER`
- **L24–53:** Ships literal `PLACEHOLDER — Official project name`, `PLACEHOLDER — Community project name`, and `{/* PLACEHOLDER: ... */}` JSX comments.

### 1.8 `related-projects/official-projects.mdx` — `COMPLETELY OBSOLETE / PLACEHOLDER`
- **L18–37:** Ships literal `## PLACEHOLDER — Official tooling`, `## PLACEHOLDER — Official libraries`, and `PLACEHOLDER` table rows instead of real official projects (`ShardScript.Interpreter`, `ShardScript.Framework`, `tools/capi`).

### 1.9 `related-projects/community-showcase.mdx` — `COMPLETELY OBSOLETE / PLACEHOLDER`
- **L13–35:** Ships literal `PLACEHOLDER` instructions and project cards.

---

## 2. Implementation Details (4 Files)

### 2.1 `implementation-details/compiler-pipeline.mdx` — `HEAVILY OUTDATED`
- **L7–95:** Claims "four ordered passes" then lists 5 (`Semanter.Analyze`, `SemanticValidator`, `FlowAnalyzer`), omits `NullableFlowAnalyzer` and the entire `PragmaticAnalyzer` phase (`SinkAnalyzer`, `PlacementAnalyzer`, `LayoutGenerator`), and still lists removed `Async lowering` and `ProgramVirtualImage`.
- **L63–80 (Closures):** Claims `DeclarationCollector` skips lambda bodies and `ExpressionBinder` synthesizes `<Parent>k__ClosureBox__N`. Actual: `DeclarationCollector.cpp:960-986` creates private struct `CaptureBox` with `Invoke` AND visits the lambda body; **`PlacementAnalyzer.cpp:1076-1108`** populates captured fields and decides `Stack` vs `Heap` placement for `CaptureBox`.
- **L147, 159–162, 169, 312, 322:** Mentions `switch` and `"Break statement must be inside a loop or switch"` — actual diagnostic in `ControlFlowAnalyzer.cpp:340` is `"Break statement must be inside a loop"` (`switch` doesn't exist).
- **L174:** Claims async skips missing-return check due to state-machine rewrite (state-machine rewrite is gone).
- **L327–551 (Side-effect & exception checking — CRITICAL):**
  - Claims uncaught throwing calls emit **warnings** — actual `ControlFlowAnalyzer.cpp:1158,1188,1205,1224` emits **compile-time errors**!
  - Completely omits the `try <expr>` propagation operator (`edge.isTryWrapped`), `MethodEffectSummary::asyncThrownTypes`, async await diagnostics, unknown callee diagnostic, and field-assignment effect sets (`mayAssign*`, `definitelyAssigns*`, `camelCase` field names).
  - **L369–372:** Uses removed PascalCase `SymbolBuilder` methods (`SetMayThrow`, `SetMutatesInstance`, `SetThrowsType(TypeSymbol*)`) instead of `snake_case` taking `StructSymbol*` + `set_instance_escape`/`promise_pure_function`.
- **L390–527 (Broken snippets):** All use invalid `public class` and struct inheritance (`NetworkException : RuntimeException`, `TimeoutException : NetworkException`) and label errors as `// WARNING:`.
- **MDX:** Missing `description`, `// filename.shard` outside fences, plain-text `Related articles`.

### 2.2 `implementation-details/bytecode.mdx` — `HEAVILY OUTDATED`
- **L8:** Uses `ProgramVirtualImage` — actual is **`VirtualProgramImage`** (`m_dataSection`, `m_textSection`, `m_entryPoint`, `m_stringLiterals` indexed table).
- **L19–27:** Claims jump operands are 4-byte signed relative offsets and cites `TypeSymbol` — actual jump operands in `ByteCodeEncoder.cpp:200-220` / `ByteCodeDecoder.hpp:97` are **8-byte unsigned `std::size_t` absolute byte offsets** on 64-bit, and types are `StructSymbol*`.
- **L32–33:** `RETURN` also writes into caller-provided return buffers (`CALL_METHOD_INTO` + `RETURN_PLACED`) and awaits/settles pending async child frames.
- **L46–133 (Opcode list):**
  - **Removed/wrong names:** `BR_NULL` (actual: `JUMP_NULL`, disassembles as `brnull`), `CALLINTERFACE` (removed; interface dispatch uses `CALLMETHODSYMBOL` with `interfaceSlot` != `0xFFFFFFFF`), `NEWOBJECT` (renamed `ALLOC_HEAP`).
  - **23 real opcodes in `OperationCode.hpp` (83 total) missing:** `LOADCONST_BOOLEAN`, `LOADCONST_RATIONAL64`, `LOADCONST_CHAR`, `LOAD_SLOT_ADDR`, `MATH_DIVISION`, `MATH_NEGATIVE`, `MATH_OR`, `MATH_AND`, `LOGICAL_OR`, `LOADENUMFIELD`, `SET_FIELD_SCALAR`, `INIT_FIELD_PTR`, `SET_FIELD_NULL`, `SET_FIELD_PTR`, `CALL_METHOD_INTO`, `RETURN_PLACED`, `AWAIT`, `LOAD_TYPEARGUMENT`, `IS_NOT_NULL`, `ASSERT_NONNULL`, `FINALIZE`.
- **L147–158:** Disassembly shows `pool[0]` (actual `literal[0]`) and impossible byte offsets.
- **MDX:** Raw React JSX `{['...'].map(...)}` + `<div className=...>`, missing GitHub `Source` links and `description`.

### 2.3 `implementation-details/virtual-machine.mdx` — `HEAVILY OUTDATED`
- **L19–45:** Wrong casing `ProcessCode` (`process_code`), eval stack is a flat byte region with 16-byte `ObjectHeader`s (not `ObjectInstance*` stack), no `TypeArguments` on `CallStackFrame`, omits `FrameBlockPool`, return-buffer placement, `InterruptionReason`, and async suspension fields.
- **L46–55:** Claims stack slots update reference counts — **FALSE**: frame/eval entries are `STACK_PINNED` and never refcounted; GC is deferred RC (`SlabAllocator` + mimalloc + `m_youngTable` + `m_zeroCountTable` + root scanning + `m_weakSlots` + `drop` finalizers).
- **L76:** Claims integer div-by-zero throws `DivideByZeroException` type — actual `VirtualMachine.cpp:1417-1419` throws `RuntimeException` with message `"DivideByZeroException"`.
- **L80–88 (Undefined Behaviour table — MULTIPLE FALSE CLAIMS):**
  - Row 1 (L82): Claims escaping lambda capture is unimplemented — **FALSE** (`CaptureBox` + `PlacementAnalyzer` + `ByteCodeEmitter_Expressions.cpp:1788-1804`).
  - Row 2 (L83): Claims `+=` emits plain assignment — **FALSE** (`ByteCodeEmitter_Assignment.cpp` implements compound assignments).
  - Row 3 (L84): Mentions `switch` expression — `switch` does not exist in parser.
  - Row 6 (L87): Claims GC may **move** objects — **FALSE**: `SlabAllocator` GC is non-moving.
  - Row 7 (L88): Mentions reflection library — deleted.
- **MDX:** Missing `description`, plain-text `Related articles`.

### 2.4 `implementation-details/event-loop.mdx` — `COMPLETELY OBSOLETE / FALSE`
- **L23–39:** Cites deleted "async shard", `AsyncScope::Delay`, and raw `new uv_timer_t` code — `Task`/`Task<T>`/`TaskCompletionSource<T>`/`ContinueWith` live in root namespace (`AsyncTypes.cpp`); `Task.Delay` calls `AsyncRuntime::delay` -> `EventLoop::schedule_timer` behind a PIMPL (`EventLoopImpl`, mimalloc).
- **L41–46:** Cites deleted `Task.Wait` and detached fire-and-forget — synchronous frames use `await` directly (`wait_for_task`), and unawaited children are automatically awaited on frame return (`wait_for_children`, `tests/async/auto_await.shard`) or abandoned on unwind (`abandon_children`).
- **L47–50:** Cites deleted `ResumeContinuation` and state-machine `MoveNext` — replaced by suspended `CallStackFrame`s in `TaskRuntime::waiters` -> `AsyncRuntime::runnable` + `pendingContinuations`, drained by `VirtualMachine::pump_async_once(block)`.
- **L52–56:** Cites deleted `RunOnThreadPool` — does not exist; native async uses `AsyncFuncCallState`/`AsyncToken` + `NativeAsyncResource`.
- **MDX:** Missing `description`, `// task_delay.cpp` outside fence, plain-text `Related articles`.

---

## 3. Syntax — Fundamentals & Control Flow (14 Files)

### 3.1 `syntax/fundamentals/variables-and-types.mdx` — `HEAVILY OUTDATED`
- **L18, 57, 81, 107, 157–169:** Uses `double` instead of `float`.
- **L59, 187–213 (FALSE):** Claims nested `{ }` blocks do NOT introduce a new scope and prints `inner` outside `if`. Actual (`DeclarationCollector.cpp:991`, `TypeBinder.cpp:1299`, `ExpressionBinder.cpp:1001`): blocks ARE lexically scoped (`push_scope`/`pop_scope`).
- **L160–173:** Invalid `public class Circle : IShape` and `public init(r: double)` (must be `struct` + `new`).
- **L95–118:** `inference.shard` promises type inference but never uses `:=`.
- **L61:** Advises `null` on non-nullable reference locals (compile error; requires `T?`); omits `default`/`default(T)`.
- **L20, 34, 36–41, 47, 147, 258:** `char` is platform `wchar_t` (2B Windows / 4B Unix), not always UTF-16; `var` is lexed and explicitly rejected (`TypeBinder.cpp:898`); omits nullable flow narrowing, `??`, lifted ops, `nil`; references nonexistent class inheritance.

### 3.2 `syntax/fundamentals/type-inference.mdx` — `HEAVILY OUTDATED`
- **L13, 64, 92:** Raw HTML `<li>` tags leaked into Markdown.
- **L15, 26, 92, 297, 327–333 (FALSE):** Fabricates `any` type and `## The any fallback` — `any` does not exist (`:=` leaves symbol type `nullptr` until `ExpressionBinder` binds the RHS).
- **L76 (FALSE):** Claims return types can never be inferred — `ExpressionBinder.cpp:588-604,707-724,1031-1046` DOES infer return types for functions/lambdas omitting `-> Type`.
- **L38, 156, 167–170:** `1..10` is `RangeEnumerable` (not `Range`); `[1..10]` is 1-element `RangeEnumerable[]` (`.Length == 1`, NOT `9`); array literals infer element type by **most frequent** element type (`ExpressionBinder_Literals.cpp:445-481`), not first element.
- **L64, 71–73, 176–197, 362, 376:** Uses nonexistent C-style `for` and `foreach`.
- **L33–414:** Uses `double`, `class`, `init`, non-nullable `null` assignments, and passes `int[]` to `IEnumerable<int>` (arrays do not implement `IEnumerable<T>`).

### 3.3 `syntax/fundamentals/primitive-types.mdx` — `HEAVILY OUTDATED`
- **Throughout:** Uses `double` instead of `float`.
- **L112–117, 292–316 (FALSE):** Denies implicit numeric widening — `SemanticModel.cpp:435-450` implicitly widens `byte`/`char`/`nint`/`enum` -> `int` and all numerics -> `float`.
- **L57–58, 122–124, 214–216, 307–310 (WRONG):** `byte + byte` produces `int` (not `byte`, so `sum: byte = a + b;` fails); `char + int` produces `int` (not `string`); `char` does NOT support `++`/`--` (`ExpressionBinder_Binary.cpp:683` allows only `int`/`float`).
- **L126–130 (FALSE):** Claims `&`/`|` work on `bool` and `and`/`or` don't short-circuit — opposite is true (`ExpressionBinder_Binary.cpp:504-516`, `ByteCodeEmitter_Expressions.cpp:650-669`).
- **L109–110 (FALSE):** Claims contextual typing doesn't flow into array literals (`ExpressionBinder_Literals.cpp:426-435` DOES push `LeftDenotationSymbol`).
- **L45, 60, 81–82, 96, 140:** `string` is a `StructSymbol` (no `ClassSymbol`), non-nullable by default; recommends nonexistent `strings.Format`.
- **L26, 29, 101, 185, 240–256:** Double-escaped backslash artifacts (`'\\\\n'`, `@"C:\\\\Users..."`, ``1\`000\`000``).
- **Missing:** Checked integer overflow (`OverflowException`, `tests/semantic/integer_overflow_errors.shard`), primitive `IHashable`/`IComparable<T>`/`Equals`.

### 3.4 `syntax/fundamentals/operators.mdx` — `HEAVILY OUTDATED`
- **L26, 93–94, 194, 206–209:** Lists `&&`, `||`, `&=`, `|=` (all commented out in `LexicalAnalyzer.cpp:1140-1186`) and ternary `? :` (does not exist in `SourceParser.cpp`).
- **L23, 43, 61, 87–94, 279–280, 589 (FALSE):** Claims `&`/`|` work on `bool` and `and`/`or` never short-circuit — inverted!
- **L26, 127–132, 333–334 (OUTDATED):** Claims `+= -= *= /= %= ^=` emit plain assignment — fully implemented in `ByteCodeEmitter_Assignment.cpp:250-374`.
- **L42, 60, 96–99, 189–190, 200, 221–223 (WRONG):** Claims `^` is right-associative and uses `std::pow` for ints — `SourceParser.cpp:2702-2708` parses `^` **left-associatively** (`2 ^ 3 ^ 2 == 64`), and `PrimitiveMath.cpp:206-221` uses checked integer pow-by-squaring (negative exp returns 0).
- **L52, 199:** Claims unary `+x` is a no-op — `ByteCodeEmitter_Expressions.cpp:720-816` lacks `AddOperator` and fails compilation!
- **L53, 118–121:** `++`/`--` only work on `int`/`float` local variables and parameters (not fields/properties/indexers).
- **L10, 108:** Binary operator overload lookup checks `leftType` first, then falls back to `rightType` (`ExpressionBinder_Binary.cpp:425-427`).
- **L73, 134–183, 311–312, 356–361, 493–531:** Wrong implicit widening, `byte + byte`, array literal contextual typing, array `IEnumerable`, non-nullable `null`; uses nonexistent `double`, `object`, `class`, `init`, class inheritance, `strings.Format`; omits `OverflowException`.
- **L197–209 (Precedence table):** Omits `try`, `not`, `new`, `default`, `if..else`; wrongly marks `??` right-to-left (binary ops are left-associative in `SourceParser.cpp:2702-2708`) and prefix unary left-to-right.
- **L607, 612–616:** Links nonexistent `switch Expressions` and nonexistent source files (`PrimitiveMathModule.cpp`, `compiler/Parser.cpp`, `compiler/SemanticAnalyzer.cpp`).

### 3.5 `syntax/fundamentals/enums.mdx` — `FALSE CLAIMS`
- **L36, 56, 145–146 (FALSE):** Documents `HasFlag()` — **does not exist** anywhere in repo (use `(flags & First) == First`, `tests/semantic/flags_enum.shard:20-22`).
- **L8, 37, 53–55, 63–66, 95–96, 120, 144, 150 (FALSE):** Claims enums implement `IPrintable`, have `ToString()`, and `println(color)` prints `"Red"` — `DeclarationCollector.cpp:380-442` NEVER adds `IPrintable`/`ToString()`; `status.ToString()` is a compile error, and `println(color)` widens to `int` and prints the integer!
- **L132–138 (WRONG):** `enum Permissions : flags { None, Read, Write, Execute }` sets `None = 1 << 0 = 1`, NOT `0` (`DeclarationCollector.cpp:427`)!
- **L25:** Initializer must be a constant integer literal (not arbitrary constant expression, `DeclarationCollector.cpp:415-420`).
- **Missing:** Bitwise `&`/`|` on non-flags enums is a compile error (`tests/semantic/non_flags_enum_errors.shard`); `: int` underlying syntax; bodyless `enum Name;`; namespace-only restriction; enum-to-`int` widening; unqualified shorthand in `==`/`!=`/`and`/`or`; required `## See also` and `## Source`.

### 3.6 `syntax/fundamentals/strings-and-interpolation.mdx` — `FALSE CLAIMS`
- **L9, 177–208, 215, 249, 273, 282–289, 303, 318 (FABRICATED):** Documents `using strings;`, `strings.Format`, `strings.Join`, `strings.Concat` — NO `strings` library exists anywhere!
- **L48, 243, 258, 349 (FABRICATED):** Uses `empty.Length()`, `original.Replace(...)`, `text.Substring(...)`, `ToUpper` — `string` ONLY has `ToString()`, `GetHashCode()`, `CompareTo(string)`, and `Equals`!
- **L78, 89–96, 108, 128, 214, 322:** Literal `*[Table conversion failed]*` on L78; double-escaped backslashes (`"C:\\\\\\\\tools"`, `'\\\\t'`); raw JSX string `{'$"..."'}`.
- **L116, 130–131 (FALSE):** Claims verbatim `@"..."` supports doubled `""` quotes — `LexicalAnalyzer.cpp:590-597` terminates immediately at the first `"`.
- **L167, 169 (FALSE):** Claims `char * int` repeats a string — `char` is numeric, so `'-' * 5` evaluates to `int` `225`!
- **L7, 28, 141–143, 196, 278–280, 311:** Uses `double`; `char` is platform `wchar_t` (not always 16-bit); `string + anyValue` works via `to_display_string`; cites `ldstr` as opcode name.

### 3.7 `syntax/fundamentals/arrays.mdx` — `HEAVILY OUTDATED`
- **L16–17, 30–31, 49–50, 83–94, 186–213, 286 (WRONG):** Claims `1..5`/`1..&5` return `int[]`, `[1..5]` is a range, and `3..0` counts down — ranges produce lazy `RangeEnumerable` (no `.Length`, not assignable to `int[]`), `[1..5]` is `RangeEnumerable[]`, and `3..0` yields 0 items (`VirtualMachine.cpp:57-70,1743-1745`).
- **L8–9, 78–81, 233–238 (FALSE):** Claims arrays implement `IEnumerable<T>` — they do NOT (`Primitives.cpp:13`, `Enumerables.cpp:17-30`; `for-in` handles arrays directly).
- **L10, 35, 44, 60, 80, 208, 228, 235, 273:** Uses nonexistent `foreach`.
- **L58, 281–288 (FALSE):** Claims empty literal `[]` is unimplemented — `ExpressionBinder_Literals.cpp:408-425` DOES support target-typed `empty: int[] = [];` (also uses C-style `int[] empty` and illegal `null` on non-nullable `T[]`).
- **L39, 59, 61–63, 81, 97, 155–168, 266:** Uses nonexistent `double`, `object`, `class`; cites nonexistent dictionaries/queues/stacks; outdated exception strings (actual: `IndexOutOfRangeException`, `NullReferenceException`, plus array size overflow); oversimplified GC note.

### 3.8 `syntax/fundamentals/lists-and-dictionaries.mdx` — `FALSE CLAIMS`
- **Half the page (FABRICATED):** `Dictionary<K, V>` and `KeyValuePair<K, V>` **do not exist** in `ShardScript.Framework/Collections` (only `List<T>` and delegates exist).
- **L15, 36, 76, 98, 108, 164, 174, 296–306 (INVERTED):** Documents `list.Length` and explicitly warns against `Count` — actual property in `ListClass.cpp:635` is **`Count`** (there is NO `Length`!).
- **L72, 97, 108:** `ElementAt` does not exist on `List<T>`.
- **L115–121 (FALSE):** Claims O(n) copy-on-add — `ListClass.cpp:61` uses geometric doubling (amortized O(1)).
- **L70 (FALSE):** Negative capacity throws `ArgumentOutOfRange` (`ListClass.cpp:129-133`), does not clamp to 0.
- **Missing:** `Capacity`, `new List<T>(T[])`, and 13+ methods (`AddRange`, `Insert`, `Remove`, `RemoveAll`, `Contains`, `IndexOf`, `LastIndexOf`, `Find*`, `Exists`, `TrueForAll`, `ForEach`, `Reverse`, `Sort`, `ToArray`, `GetRange`, `TrimExcess`); required `## See also` and `## Source`.
- **Broken syntax:** `foreach`, `catch (ex: RuntimeException)`, `double`, `class`.

### 3.9 `syntax/control-flow/conditionals.mdx` — `HEAVILY OUTDATED`
- **L14, 77 (FALSE):** Claims parentheses are required on `if`/`unless` — `SourceParser.cpp:2433-2473` makes parens optional.
- **L18–40, 56, 79, 84–87, 172–191 (FALSE):** Claims braceless single-statement `if` is valid — `SourceParser.cpp:2138,2441` mandates `{ }` braces!
- **L108–114, 217–236 (COMPLETELY INVERTED):** Claims `if` expressions aren't emitted yet and recommends ternary `? :` (`ternary_value_selection.shard`) — **ternary `? :` does NOT exist in the parser**, while **`if` expressions ARE fully emitted** (`ByteCodeEmitter_Expressions.cpp:1519-1541`)!
- **L80:** `if` expression branches allow mutually assignable widening (not strictly identical types).
- **Missing:** Nullable flow narrowing in `if`/`unless`/`else`, required `## See also` and `## Source`; broken `` ` ` `` on L78.

### 3.10 `syntax/control-flow/loops.mdx` — `HEAVILY OUTDATED`
- **L9–11, 22, 30–32, 43–45, 63, 67, 106–107, 155–181, 314, 317 (NON-EXISTENT):** C-style `for (init; cond; step)` does NOT exist (`SourceParser.cpp:2242` only parses `for x in expr { }`).
- **L11, 23, 33–35, 46–47, 65, 82–100, 203, 214–309, 316 (NON-EXISTENT):** `foreach (...)` does NOT exist; falsely calls `for (x in ...)` a legacy array-only alias, whereas `for ident in expr { }` (no parens) is the ONLY iteration loop and handles arrays, `RangeEnumerable`, `IEnumerable<T>`, and `IIndexable<T>` (`ExpressionBinder.cpp:876-907`).
- **L17–21:** Parentheses on `while`/`until` are optional (`SourceParser.cpp:2554-2578`).
- **L50–80, 183–212, 317 (FALSE):** Ranges are lazy `RangeEnumerable` (no heap `int[]`, no `.Length`, `3..0` yields 0 items).
- **L107–109 (FALSE):** Claims `continue` doesn't run loop-body defers — `ByteCodeEmitter_Statements.cpp:856` DOES drain loop-body defers on `continue`!
- **L116–122, 314:** `+=`/`-=` ARE implemented; L90–94 falsely claims arrays implement `IEnumerable<T>`.
- **MDX:** Literal `&#123;`, `&#125;`, `&lt;span&gt;` artifacts; missing `## See also` and `## Source`.

### 3.11 `syntax/control-flow/switch-expressions.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- **`switch` expressions do not exist** in `SyntaxFacts`, `SourceParser`, `ExpressionBinder`, or `ByteCodeEmitter` (`SwitchExpression` in `SyntaxKind.hpp:79` is a dead enum value).
- Cites nonexistent `AbstractEmiter.cpp` and `IsPatternSyntax.hpp`; uses invalid `class`, class inheritance, non-nullable `null`, and broken `syntax/switch-statements` link.

### 3.12 `syntax/control-flow/switch-statements.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- **`switch` statements do not exist** in `SyntaxFacts`, `SourceParser`, `ExpressionBinder`, or `ByteCodeEmitter` (`SwitchStatement`/`SwitchCaseClause` in `SyntaxKind.hpp:66-67` are dead enum values).
- Cites nonexistent `AbstractEmiter.cpp`; uses invalid `class` and class inheritance.

### 3.13 `syntax/control-flow/exceptions.mdx` — `HEAVILY OUTDATED`
- **L24–31, 49–50, 71, 106 & ALL examples (L179–712) (FALSE):** Writes `catch (ex: Type)` with parentheses and claims bare/variable-less catches are rejected — `SourceParser.cpp:2522-2552` rejects parens and supports `catch ex: Type { }`, `catch Type { }`, and bare `catch { }`!
- **L40–41 (FALSE):** `throw` is statement-only (`SourceParser.cpp:2221`), NOT a prefix expression.
- **L111–128, 348–408 (CRITICAL):** Claims unhandled throwing calls emit warnings — `ControlFlowAnalyzer.cpp:1188-1225` emits **compile errors** and requires explicit prefix **`try <expr>`** to propagate!
- **L80–84 (FALSE):** `IThrowable.stack_trace` has BOTH `get` and `set` (`Interfaces.cpp:74-75`, `tests/semantic/stack_trace.shard:29`), not read-only.
- **L205–208, 229, 473–476, 642, 660, 672, 706:** Invalid `class`, missing `{ }`, illegal inheritance from `RuntimeException` (custom exceptions implement `IThrowable`), invalid `for (code: int in 1..4)`, illegal `null` on non-nullable types.
- **L547–590:** Missing built-in `UndefinedBehaviour`; outdated exception message strings (actual: `DivideByZeroException`, `OverflowException`, `NullReferenceException`, `IndexOutOfRangeException`, `InvalidCastException`, `InvalidOperationException: nullable value is null`, `delegate target is not callable`).

### 3.14 `syntax/control-flow/deferred-execution.mdx` — `PARTIALLY OUTDATED`
- **L5–11:** Broken old-site URL `/shardscript-info/docs/common-language-features/defer-and-idisposable`.
- **L20–40:** Omits `defer { ... }` blocks (`DeferBlockSyntax`), inferred `defer v := expr;`, `drop` finalizers (preferred over `IDisposable`), nullable `IDisposable?` defers (`tests/semantic/dispose_hook.shard:63-67`), and nullable defer flow analysis (`NullableFlowAnalyzer.cpp:810-850`).
- **L17–18, 76–78:** Omits that `continue` also drains loop-body defers (`ByteCodeEmitter_Statements.cpp:856`).
- **L144, 215, 297, 304, 306, 333:** Invalid `public class`, `for (i in 0..3)` (parens), uncaught throwing calls missing `try`, `catch (ex: RuntimeException)` (parens). Missing `## See also` and `## Source`.

---

## 4. Syntax — Object-Oriented, Functional, Async & Resource Management (20 Files)

### 4.1 `syntax/object-oriented/classes.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- **`class` keyword does not exist** (`SourceParser.cpp:530` only parses `struct`; no `ClassDeclarationSyntax`, no `ClassSymbol`).
- False `class` (ref) vs `struct` (value) split — all `struct`s have reference semantics (`tests/semantic/reference_semantics.shard`) with automatic `PlacementAnalyzer` optimization.
- False base-class inheritance (`TypeBinder.cpp:322` only allows interfaces).
- Nonexistent modifiers `extern`/`export`; `protected`/`internal` ignored by `SymbolFactory::apply_modifiers`; omits `weak`, `drop`, indexers.
- Wrong `where` clause order: `SourceParser::read_struct_declaration` parses `where` **before** `: BaseInterfaces`.
- All snippets use `class`, `init`, `double`, colon properties. Broken `Source` paths (`ClassDeclarationSyntax.hpp`, `ClassSymbol.hpp`).

### 4.2 `syntax/object-oriented/fields-and-properties.mdx` — `HEAVILY OUTDATED`
- **Wrong property syntax:** Uses `Name: Type { get; set; }` instead of `Name -> Type { get; set; }`.
- **Missing:** Expression-bodied accessors (`get => ...; set => ...;`), property initializers (`= expr;`), `weak` fields (`tests/semantic/weak_fields.shard`), static property `field` keyword (`tests/semantic/static_accessor_field.shard`).
- **Outdated field initializer claim:** `ByteCodeEmitter.cpp:546,576,771,800,860` DOES emit field initializers in explicit and default constructors.
- **Outdated opcodes/heap claims:** Field writes lower to `SET_FIELD_SCALAR`, `INIT_FIELD_PTR`, `SET_FIELD_NULL`, `SET_FIELD_PTR`; stack-placed structs live in frame slots.
- **Broken snippets:** `class`, `init`, `double`, colon properties, `null` assigned to non-nullable `string`.

### 4.3 `syntax/object-oriented/methods.mdx` — `HEAVILY OUTDATED`
- **FALSE:** `-> ReturnType` is NOT mandatory (`SourceParser::read_function_declaration` + `TypeBinder` default/infer it).
- **FALSE:** `async` methods declare their unwrapped result type (`async func Fetch() -> int`), NOT `Task` or nonexistent `ValueTask<T>`.
- **Missing:** Expression-bodied methods (`=> expr;`), `drop` finalizers.
- **Nonexistent modifiers:** `extern`, `export` (`protected`/`internal` ignored).
- **Broken snippets & Source:** Uses `class`, `init`, `double`, `using async;`, `ValueTask<T>`, `Task.Wait`; cites nonexistent `MethodDeclarationSyntax.hpp` (actual: `FunctionDeclarationSyntax.hpp`).

### 4.4 `syntax/object-oriented/constructors.mdx` — `HEAVILY OUTDATED`
- **Wrong keyword (`init` vs `new`):** Entire page uses `init(...)`; parser requires `new(...)` (`SourceParser::read_constructor_declaration`).
- **FALSE warning:** Claims inline field initializers aren't executed — `ByteCodeEmitter::emit_field_initializers` executes them in both explicit and synthesized constructors!
- **FALSE heap claim:** `new` does not always allocate on the GC heap (`NEWOBJECT` is gone; `ALLOC_HEAP` is only emitted for `Heap` verdicts, while `Stack`/`ReturnSlot` place directly in frames).
- **Missing:** Expression-bodied `new(...) => ...;`, required `## See also` and `## Source`. Broken snippets (`class`, `init`, `double`, colon properties, non-nullable `null`).

### 4.5 `syntax/object-oriented/interfaces.mdx` — `HEAVILY OUTDATED`
- **FALSE:** Interface inheritance (`interface IDerived : IBase`) is NOT parsed (`SourceParser::read_interface_declaration` parses no base list).
- **Wrong property syntax:** `Name: Type` instead of `Name -> Type`.
- **Missing:** Indexer contracts on interfaces (`tests/semantic/valid_interface.shard`); explicit compiler rejections of method bodies, accessor bodies, constructors, operators, property initializers, and fields (`tests/semantic/interface_*.shard`).
- **FALSE:** Claims interfaces can declare `events` (no `event` feature exists); advises abstract-class workaround using base classes (class inheritance doesn't exist).
- **Incomplete standard interfaces:** Omits `IHashable`, `IComparable<T>`, `IIndexable<T>`, and primitive conformance (`PrimitiveHashAndCompare.cpp`).
- **Outdated dispatch & Source:** Uses `CALLMETHODSYMBOL` with vtable slot (not `CALLINTERFACE`); cites nonexistent `SemanticValidator.cpp`. Broken snippets (`class`, `init`, `double`, non-nullable `as` result, `intBox.Value` nonexistent on `IContainer<int>`).

### 4.6 `syntax/object-oriented/extension-methods.mdx` — `HEAVILY OUTDATED`
- **Broken snippets:** Uses `class`, `init`, `double`, `foreach`, `lambda (a: int) -> int`, outdated `collections` signatures.
- **Incomplete lookup rules:** `ExpressionBinder_FunctionsResolution.cpp:890-952` resolves in order: (1) receiver members/constraints, (2) current scope & imported `using` namespaces, (3) **root-namespace functions** (`find_root_functions`, e.g. `ContinueWith`, `Equals`), with full overload scoring, generic inference, and pending lambda binding.
- **Missing:** Real-world `linq` & `ContinueWith` examples; required `## See also` and `## Source`.

### 4.7 `syntax/object-oriented/generics.mdx` — `HEAVILY OUTDATED`
- Uses `class` throughout; contains leaked JSX `{'public class Name<T> { ... }'}` and `&#123;`; uses reserved keyword `this: T` as a parameter name in syntax table.
- **Missing:** Generic interfaces (`interface IName<T>`), nullable generics (`T?`, `Box<int?>`, `tests/semantic/nullable_generics.shard`), generic-context lambda capture/signature restriction (`ByteCodeEmitter_Expressions.cpp:1732-1765`), required `## See also` and `## Source`.
- Broken snippets (`class`, `init`, `double`, `lambda`, non-nullable `null`).

### 4.8 `syntax/object-oriented/generic-constraints.mdx` — `HEAVILY OUTDATED`
- **L53 (FALSE):** Claims operators can have `where` clauses — `SourceParser::read_operator_declaration` rejects generics on operators.
- **Delegate `where` clauses:** Parsed after `-> ReturnType`, and `TypeBinder::visit_delegate_declaration` currently does NOT call `bind_where_clauses` (unenforced).
- **Wrong `where` order on types:** `SourceParser::read_struct_declaration` parses `where` **before** `: BaseInterfaces`.
- **L313 syntax error:** `public class Counter` missing `{ }` body; leaked JSX `{'where T : INameable'}`; uses `class`, `init`, `double`.
- **Missing:** Primitive satisfaction of `IHashable` and `IComparable<T>` (`tests/semantic/hashable_comparable.shard`). Broken `Source` path (`WhereClauseSyntax.hpp` -> `WhereClausesListSyntax.hpp`).

### 4.9 `syntax/object-oriented/operator-overloading.mdx` — `HEAVILY OUTDATED`
- **WRONG operators table:** Lists `|=` and `&=` (commented out in `TokenType.hpp`/`LexicalAnalyzer.cpp`, not overloadable).
- **L85, 119 (FALSE):** Claims `&&` and `||` cannot be overloaded — `SyntaxFacts::get_operator_method_name` maps `AndOperator`/`OrOperator` (`and`/`or`) to `op_AndOperator`/`op_OrOperator`, and `ExpressionBinder_Binary.cpp:425` resolves them on non-primitives!
- **L300–313 (self-contradictory broken snippet):** Declares `public value: int;` alongside `operator .` — rejected by `DeclarationCollector.cpp:471,654` (`"Type declaring access operator ('.') cannot have public fields"`).
- **Missing:** `operator as` 0- or 1-param bidirectional search (`sourceType` & `targetType`), unary overloading (`-`, `+`, `!`, excluding `++`/`--`), expression-bodied operators, indexers (`IndexatorDeclarationSyntax`), required `## See also` and `## Source`. Uses `class`, `init`, `double`.

### 4.10 `syntax/object-oriented/self-type.mdx` — `PARTIALLY OUTDATED`
- Omits lowercase **`self`** keyword (`TokenType::SelfKeyword`, `tests/semantic/self_alias.shard`), which works alongside `Self`.
- Uses `class` in examples; wrong error message (actual: `"'<name>' can only be used inside a struct declaration"`); wrong PascalCase `VisitIdentifierNameType` in `Source` (actual: `visit_identifier_name_type`).

### 4.11 `syntax/functional/functions-and-delegates.mdx` — `HEAVILY OUTDATED / FALSE CLAIMS`
- **FALSE:** Inline delegate type syntax `delegate int(int)` does NOT exist (`SourceParser::read_type` only accepts named `delegate` declarations).
- **WRONG lambda syntax:** Uses `lambda (params) -> Type { }` instead of `|params| => expr` / `|params| { }` (`| |` for 0 params).
- **FALSE:** `async lambda` does NOT exist.
- **L21 (FALSE):** Delegates cannot be declared at type scope (`DeclarationCollector.cpp`: `"Delegates can only be declared inside Namespace"`).
- **BROKEN FEATURE:** Named function-to-delegate conversion (`mult: IntFunc = Triple;`) binds semantically (`ExpressionBinder_MemberAccess.cpp:251`) but **fails bytecode emission** (`ByteCodeEmitter_Expressions.cpp:971`: `unsupported: this member access shape`); `CALLDELEGATE` assumes a `CaptureBox` and `NEWDELEGATE` is never emitted.
- Broken snippets: `foreach`, `class`, `double`.

### 4.12 `syntax/functional/lambda-expressions.mdx` — `COMPLETELY OBSOLETE / FALSE CLAIMS`
- **ENTIRE SYNTAX WRONG:** Documents `lambda (params) -> Type { }` instead of `|params| => expr` / `|params| { }`; return types are always inferred (never `-> ReturnType`).
- **FALSE claims:** Claims single-expression bodies aren't supported (FALSE: `|x| => expr` is primary), claims parameter types can't be omitted (FALSE: full inference via `m_pendingLambdas`), claims `async lambda`, `ValueTask<T>`, `Task.Wait`, inline `delegate int(int)`, and `NEWDELEGATE` emission exist (all FALSE — lambdas build `CaptureBox` structs, stack-placed when non-escaping).
- **Missing real restrictions:** Cannot capture `this`/instance members (`ByteCodeEmitter_Expressions.cpp:1776`) or type-parameter-typed signatures/captures in generics (`:1765`).
- Broken `Source` path (`AbstractEmiter.cpp`).

### 4.13 `syntax/functional/closures.mdx` — `HEAVILY OUTDATED / FALSE CLAIMS`
- Wrong `lambda (...)` syntax throughout.
- **Misleading capture semantics:** Capture is **shallow by-value** into a private `CaptureBox` struct at creation time (`PlacementAnalyzer.cpp:1087`, `ByteCodeEmitter_Expressions.cpp:1801-1840`): primitive locals are copied (mutating inside the lambda does NOT update the outer local), while reference-shaped structs/arrays share the referenced object.
- **Missing:** Instance-member / `this` capture is explicitly rejected (`ByteCodeEmitter_Expressions.cpp:1776`); non-escaping `CaptureBox`es are stack-placed (`LOAD_SLOT_ADDR`).
- Broken snippets (`foreach`, `class`, `init`); plain-text `Related articles`.

### 4.14 `syntax/async/cooperative-multitasking.mdx` — `COMPLETELY OBSOLETE / FALSE CLAIMS`
- Obsolete C# state-machine architecture (`IAsyncState`, `IAwaitable`, `IAwaiter`, `MoveNext`, `NativeContinuation`, `RootTask` — all removed; replaced by `CallStackFrame` suspension + `AsyncRuntime` + `EventLoop`).
- Nonexistent `using async;`, `Task.Wait`, `Task.Shoot`, custom awaitable protocol (and snippet L180 has syntax error missing `OnCompleted` body), and C++ `NativeAsync.hpp`/`DoAsync`/`RunOnThreadPool`.
- **FALSE claims:** Claims `await` is illegal in sync functions (FALSE: works in `Main`), claims `ContinueWith` is unimplemented (FALSE: root extension on `Task`/`Task<T>`), claims unawaited async calls are fire-and-forget (FALSE: structured concurrency auto-awaits children on frame exit).

### 4.15 `syntax/async/async-functions.mdx` — `COMPLETELY OBSOLETE / FALSE CLAIMS`
- **FALSE:** Async functions declare unwrapped return types (`async func Foo() -> int`, `-> void`), NOT `Task` or nonexistent `ValueTask<T>`.
- Nonexistent `ValueTask<T>`, `ValueTask.Wait`/`FromResult`, `task.Result`/`IsCompleted`, `Task.Wait`/`Shoot`, `using async;`.
- **FALSE:** `await` works in sync functions (`Main` can `await`, though `async func Main()` is disallowed: `ByteCodeEmitter.cpp:707`).
- Obsolete 4-pass state-machine compiler description (`AsyncHoistingPass`, `AsyncAnalysisPass`, `AsyncStateMachineLowering`, `AsyncEmissionPass` — all deleted).
- Broken snippets (`class`, `catch (...)`); missing `## See also` and `## Source`.

### 4.16 `syntax/async/await-and-state-machines.mdx` — `COMPLETELY OBSOLETE / FALSE CLAIMS`
- Entire article describes deleted compiler state machines (`AsyncStateMachineLowering`, `IAsyncState`, `MoveNext`, `IAwaitable`/`IAwaiter`, `ResumeContinuation`, `ValueTask<T>`).
- Actual mechanism (`OpCode::AWAIT` suspending `CallStackFrame` or pumping `wait_for_task` in sync frames) is completely absent.
- False claims about `Main` needing `Task.Wait`, `using async;`, custom awaitables, and `async lambda`. Raw HTML `<ol className=...>`; missing `## Related articles`.

### 4.17 `syntax/async/task-and-valuetask.mdx` — `COMPLETELY OBSOLETE / FALSE CLAIMS`
- `ValueTask<T>` does NOT exist (only `Task` and `Task<T>` in root namespace, no `using async;`).
- Nonexistent `Task.Wait`, `Task.Shoot`, `task.Result`, `task.IsCompleted`, `InternalRoot`, `IAwaiter`/`IAwaitable`/`IAsyncState`.
- Wrong `TaskCompletionSource<T>`: lives in core root namespace (not `shard.async`), property is lowercase `.task` returning `Task<T>` (not `.Task` returning `ValueTask<T>`), `SetException` takes `IThrowable`.
- Omits `ContinueWith` on `Task` and `Task<T>`; wrong `-> Task`/`-> ValueTask<T>` signatures; missing `## See also` and `## Source`.

### 4.18 `syntax/async/cancellation-tokens.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- **`CancellationToken` and `CancellationTokenSource` do NOT exist** anywhere in `ShardScript` or `ShardScript.Framework`, nor do any `CancellationToken` stream overloads.
- Broken snippets (`using async;`, `Task.Wait`, `catch (...)`, bare `throw;`); missing `## See also` and `## Source`.

### 4.19 `syntax/resource-management/garbage-collection.mdx` — `COMPLETELY OBSOLETE / FALSE CLAIMS`
- Obsolete memory model: claims heap-boxed primitives, 64-bit refcounts, `InstancesHeap` vector, `IncrementReference`/`DecrementReference`, small-int cache `-5..255`, bool/null singletons. Actual: inline primitives, 16-byte `ObjectHeader` (24-bit RC + flags), `SlabAllocator` + mimalloc, deferred RC (`m_zeroCountTable` + `m_youngTable` + root-scanning `reconcile()`), write-barrier opcodes.
- **FALSE:** Claims strong reference cycles are automatically collected — **strong cycles leak!** (`tests/semantic/weak_fields.shard`).
- **FALSE warning:** Claims user-defined finalizers aren't implemented — **`drop` finalizers ARE implemented** (`tests/semantic/drop_finalizer.shard`, `OpCode::FINALIZE`).
- Omits `weak` fields and compile-time `PlacementAnalyzer`. Broken snippets (`class`, non-nullable `null`, C-style `for`).

### 4.20 `syntax/resource-management/object-lifetime.mdx` — `HEAVILY OUTDATED / FALSE CLAIMS`
- **FALSE:** Claims user-defined `struct`s are value-copied (`b = a` copies `Point`) while `class` is reference — `class` doesn't exist and ALL user `struct`s have **reference semantics** (`tests/semantic/reference_semantics.shard`); only primitive scalars are value types.
- **FALSE:** Claims immediate refcounting on locals, automatic cycle collection, and no script-level finalizers (actual: deferred RC, strong cycles leak without `weak`, placement-aware `drop` finalizers exist).
- Omits `PlacementAnalyzer` (`Stack`, `ReturnSlot`, `Heap`), `defer` + `IDisposable`/`IDisposable?`/`drop`, and structured async child lifetimes. Broken snippets (`class`, `using async;`, `Task.Wait`, inline `delegate void()`, `lambda ()`).

---

## 5. Standard Library (31 Files)

*(Note: ALL 31 files have broken `## Source` links pointing to deleted `ShardScript.Framework/system/*.shard.cpp` files, and most use obsolete `double`, `foreach`, `class`, `catch (...)`, `ex.Message`, `lambda (...)`.)*

### 5.1 `stdlib/constream/console-io.mdx` — `HEAVILY OUTDATED`
- `shard.stdio` / `constream.shard.cpp` removed; `stdio` is host-embedded in `ShardScript.Interpreter/StandardLibrary.cpp`.
- **Nonexistent documented functions:** `println(IEnumerable<T>)`, `input()`, `input(prompt)`, `clear()`, `setCursor(x, y)`, `setCursorVisible(bool)`, `readKey()`, `Dump(obj[, maxDepth, colorized])`. All examples calling them fail!
- **Actual `stdio` surface (`StandardLibrary.cpp:291-327`):** `print`/`println` for `int`, `string`, `float`, `bool`, `IPrintable`, `IPrintable?`, `bool?`, `int?`, `float?`, `char?`, `byte?`, `nint?`, `string?` (null prints `<NULL?>`), plus **undocumented** `parse_int(value: string) -> int?` and `sum(value: IEnumerable<int>) -> int`.

### 5.2 `stdlib/environment/environment.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.environment`, `environment` namespace, `Environment` (`Args`, `GetVariable`, `SetVariable`, `NAME`), and `environment.shard.cpp` do **not exist** anywhere in the active codebase.

### 5.3 `stdlib/math/basic-math.mdx` — `HEAVILY OUTDATED`
- Library renamed to **`shard.mathlib`** v`6.2.0` (`ShardScript.Framework/Mathlib/src/Mathlib.cpp:42-46`, namespace `math`, `Math` globally declared).
- Uses `double` instead of `float`.
- **FALSE claims:** Claims `Math` has only `double` overloads (`Abs`, `Min`, `Max`, `Sign`, `Clamp` all have **both `float` and `int` overloads**; `Math.Abs(-42)` returns `int` `42`, not `42.0`, and `Min`/`Max` use `std::min`/`std::max`, not `fmin`/`fmax`); claims `Fmod` is not exposed (**`Math.FMod(a: float, b: float) -> float` IS exposed**, `MathFunctions.cpp:620`).
- **Missing:** 15 more constants (`Tau`, `Phi`, `Sqrt2`, `Sqrt3`, `InvSqrt2`, `Ln2`, `Ln10`, `Log2E`, `Log10E`, `Deg2Rad`, `Rad2Deg`, `Epsilon`, `Infinity`, `NegativeInfinity`, `NaN`) and 35+ methods (`Sign`, `Clamp`, `Saturate`, `Clamp01`, 2-arg `Round(x, digits)`, `Trunc`, `Frac`, `FMod`, `Lerp`, `InverseLerp`, `Remap`, `SmoothStep`, `SmootherStep`, `MoveTowards`, `PingPong`, `Repeat`, `IsNaN`, `IsInfinity`, `IsFinite`, `Approximately` x2, `IsPowerOfTwo`, `NextPowerOfTwo`, `PopCount`, `CountLeadingZeros`, `CountTrailingZeros`, `RotateLeft`, `RotateRight`, `Gcd`, `Lcm`, `Factorial`, `Binomial`, `Permutations`).
- Outdated internal mechanics (`AsDouble`, `FromValue`, heap boxing) and raw Tailwind `<div className=...>`.

### 5.4 `stdlib/math/random.mdx` — `HEAVILY OUTDATED`
- `math.random` shard removed; `Random` is now in `shard.mathlib` (`ShardScript.Framework/Mathlib/src/Random.cpp`), a **seedable value-like struct** implementing **xoshiro256\*\*** (seeded via `splitmix64`) with a `thread_local` global RNG (NOT static-only per-call `std::mt19937`).
- **Removed methods:** `Random.Integer(...)`, 0/1-arg `Random.Double()`, `Random.Propably(...)` — ALL removed!
- **Actual API:** Constructors `new Random()`, `new Random(seed: int)`; instance `NextInt` (0/1/2 args), `NextFloat` (0/2 args), `NextBool` (0/1 arg probability `[0..1]`), `NextGaussian` (0/2 args), `NextExponential` (0/1 arg), `InsideUnitCircle`, `OnUnitCircle`, `InsideUnitSphere`, `OnUnitSphere`, `NextRotation`; static `Random.Int(min, max)`, `Random.Double(min, max)`, `Random.Value()`, `Random.Bool()`, `Random.Gaussian` (0/2 args).

### 5.5 `stdlib/math/trigonometry-and-logarithms.mdx` — `HEAVILY OUTDATED`
- Uses `double` instead of `float`; wrong library name (`shard.math` -> `shard.mathlib`).
- **L138–139 (FALSE):** Claims no degree/angle helpers exist — `MathFunctions.cpp:667-670` exposes `ToRadians`, `ToDegrees`, `NormalizeAngle`, `DeltaAngle`, plus `Deg2Rad`, `Rad2Deg`.
- **Missing:** `Sinh`, `Cosh`, `Tanh`, `Asinh`, `Acosh`, `Atanh`, `Hypot` (2-arg & 3-arg), `Exp2`, `Expm1`, `Log2`, `Log1p`. Outdated internal mechanics + raw `<div className=...>`.

### 5.6 `stdlib/collections/ienumerable-and-ienumerator.mdx` — `HEAVILY OUTDATED`
- Uses `foreach (x in src)` (must be `for x in src { }`) and `prop Current: T;` (must be `Current -> T { get { ... } }`).
- **FALSE claims:** Arrays do NOT implement `IEnumerable<T>` (no `ArrayEnumerator<T>`); `List<T>` does NOT implement `IEnumerable<T>` and has NO `GetEnumerator()` (`for-in` iterates `List<T>` via structural **`IIndexable<T>`**); `Dictionary`/`Queue`/`Stack` don't exist; user structs **CAN** implement `IEnumerable<T>`/`IEnumerator<T>` (`tests/semantic/enumerable_adapter.shard`, refuting L330–336 warning!).
- Incomplete `for-in` 4-path lowering description (`Array`, `RangeEnumerable`, `IEnumerable<T>`, `IIndexable<T>`). All examples broken.

### 5.7 `stdlib/collections/list.mdx` — `HEAVILY OUTDATED`
- **MAJOR INVERSION:** Documents `Length` and warns against `Count` — `ListClass.cpp:620-623` exposes **`Count`** (no `Length`!).
- **FALSE claims:** `Capacity` (get/set) **IS** exposed (`ListClass.cpp:625-634`); negative capacity **throws** `ArgumentOutOfRangeException` (not clamped); backing fields are `_items`/`_size` with amortized O(1) doubling growth starting at 4 (NOT O(n) copy-on-add `_array`); `Clear()` clears in-place.
- **Removed members:** `ElementAt`, `GetEnumerator`, `ListEnumerator<T>`, `IEnumerable<T>` conformance.
- **Missing:** `new List<T>(T[])`, `AddRange`, `Insert`, `Remove`, `RemoveAll`, `IndexOf`, `LastIndexOf`, `FindAll`, `FindIndex`, `Exists`, `TrueForAll`, `ToArray`, `GetRange`, `TrimExcess`, plus `CollectionsDataTypes.cpp` delegates (`Predicate<T>`, `Action<T>`, `Comparison<T>`).

### 5.8 `stdlib/collections/dictionary.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `Dictionary<K, V>`, `KeyValuePair<K, V>`, `DictionaryEnumerator<K, V>`, `Entry<K, V>`, `Factory<T>`, `Modifier<T>` do **not exist** anywhere in the active codebase.

### 5.9 `stdlib/collections/queue-and-stack.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `Queue<T>`, `Stack<T>`, `QueueEnumerator<T>`, `StackEnumerator<T>` do **not exist** anywhere in the active codebase. (Also leaked `&#123;' '&#125;` on L298, 301.)

### 5.10 `stdlib/streams/stream-interfaces.mdx` — `HEAVILY OUTDATED`
- **Wrong namespace:** `using io;` -> **`using streams;`** (`StreamsLib.cpp:15`; types also registered on root namespace).
- **Wrong interface hierarchy (`StreamInterfaces.cpp:250-345`):** `IStream : IDisposable` declares **ALL** properties (`Length`, `Position`, `CanRead`, `CanWrite`, `CanSeek`, `IsClosed`) and methods (`Seek`, `Read`, `ReadByte`, `ReadAllBytes`, `Write`, `WriteByte`, `Flush`, `CopyTo` x2, `Close`, `Dispose`, plus async `ReadAsync`, `ReadByteAsync`, `ReadAllBytesAsync`, `WriteAsync`, `WriteByteAsync`, `FlushAsync`, `CopyToAsync` x2). `IReadableStream` and `IWritableStream` add zero extra members.
- **Nonexistent:** `ValueTask<int>`, `CancellationToken` overloads, `using async;`, `Task.Wait`, `SocketStream` (now `NetworkStream`), `StreamReader`/`StreamWriter` (now `TextReader`/`TextWriter`).
- **Missing:** Global `streams` extension methods (`CopyTo`, `CopyToAsync`, `ReadAllBytes`, `ReadAllBytesAsync`).
- **MDX bug:** Unclosed ```` ```csharp ```` fence at L354 swallows `## See also` and `## Source`! Also uses `ex.Message` instead of `ex.message`.

### 5.11 `stdlib/streams/memory-stream.mdx` — `HEAVILY OUTDATED`
- **Wrong namespace:** `using io;` -> `using streams;`.
- **CRITICAL FALSE CLAIM:** Claims `new MemoryStream(buffer)` is read-only — `MemoryStream.cpp:311-334` sets `writable = true` by default! Must pass `new MemoryStream(buffer, false)` (or use `ReadOnlyMemoryStream`) for read-only.
- **Missing constructors (6 total vs 3 documented):** `init()` (starts at capacity **32**, not 0), `init(capacity)`, `init(buffer)`, `init(buffer, writable)`, `init(buffer, index, count)`, `init(buffer, index, count, writable)`.
- **Wrong mutability & properties:** `Length` is **read-only** (`get` only; use `SetLength`); `CanRead`, `CanWrite`, `CanSeek`, `IsClosed`, and `BasePointer: nint` **ARE** exposed (refuting L142–148 warning).
- **Wrong growth floor & `Capacity` setter:** Floor is **32 bytes** (not 256); `Capacity` setter never shrinks and does not check `IsWritable`.
- **Nonexistent/missing:** No `ValueTask`/`CancellationToken`/`using async;`/`Task.Wait`; missing `ReadByte`, `WriteByte`, `ReadAllBytes`, `CopyTo` x2, `AsView() -> MemoryView`, and async counterparts.

### 5.12 `stdlib/streams/stream-reader-writer.mdx` — `HEAVILY OUTDATED`
- **Classes RENAMED:** `StreamReader` / `StreamWriter` do not exist -> **`TextReader`** / **`TextWriter`** in namespace **`streams`** (`TextReaderWriter.cpp`).
- **Wrong `ReadLine()` signature & behavior:** Returns **`string?`** (`null` on EOF, not `""`) and **DOES strip `\r`** (`TextReaderWriter.cpp:172-173, 330` — refuting Mistake 3!).
- **FALSE `Read()` claim:** `Read()` returns one **raw byte** (`0..255`, `-1` on EOF), NOT a decoded UTF-8 codepoint (and does not throw on invalid UTF-8; UTF-8 helpers only handle BMP 1–3 byte sequences).
- **FALSE warning:** Async extensions **ARE implemented** (`ReadAsync`, `ReadLineAsync`, `ReadToEndAsync`, `WriteAsync`, `WriteLineAsync`, `FlushAsync` in `TextReaderWriter.cpp:303-355`, plus `TextEncodeUtf8`/`TextDecodeUtf8`).
- **Missing/wrong:** Missing `BaseStream: IStream` property; no internal `_disposed` flag; `TextWriter.Close()`/`Dispose()` closes underlying stream without flushing first.

### 5.13 `stdlib/streams/binary-reader-writer.mdx` — `HEAVILY OUTDATED`
- **Wrong namespace:** `using io;` -> `using streams;` (`BinaryReaderWriter.cpp`).
- **MAJOR API MISMATCH:** `BinaryWriter.Write(...)` overloads **DO NOT EXIST** — all methods are explicitly named (`WriteByte`, `WriteBytes` x2, `WriteBoolean`, `WriteInt16`, `WriteInt32`, `WriteInt64`, `WriteFloat`, `WriteDouble`, `WriteChar`, `WriteString`, `WriteVarInt`).
- **MAJOR WIRE-FORMAT MISMATCH:** `BinaryReader.ReadString(byteLength: int)` takes an explicit byte length and `WriteString` writes raw UTF-8 with **NO 4-byte length prefix**! *(Note: `bin_reader_read_string` currently calls `reserve` instead of `resize` in C++ — runtime UB bug.)*
- **FALSE endianness claim:** `enum ByteOrder { LittleEndian = 0, BigEndian = 1 }`, 2-arg constructors, `Endianness` property, and explicit big-endian swapping **DO exist**, plus `BaseStream` property.
- **Missing:** `ReadInt16`, `ReadFloat`, `ReadChar`, `ReadVarInt`, full async API on both classes; `ms.Length = 3` in example fails (`Length` is read-only); no `_disposed` flag; `Close()` doesn't flush first.

### 5.14 `stdlib/filesystem/file-and-path.mdx` — `HEAVILY OUTDATED`
- Implemented in `ShardScript.Framework/FileSystem/` (`shard.filesystem`, enabled in uncommitted `CMakeLists.txt`, absent in `HEAD`, gitignored).
- **ALL `File` & `Path` method names are `snake_case`, properties are `camelCase`:** `File.read_all_text`, `write_all_text`, `append_all_text`, `read_all_bytes` *(undoc)*, `write_all_bytes` *(undoc)*, `read_all_text_async` (returns `Task<string>`, not `ValueTask<string>`), `write_all_text_async` (`Task`), `exists`, `delete`, `copy`, `move`; `Path.join(string[])`, `Path.join(string, string)` *(undoc)*, `get_extension`, `get_file_name`, `get_file_name_without_extension`, `get_directory_name`, `has_extension`, `change_extension`, `get_full_path`, `get_temp_path`, `create_temp_file`; properties `directorySeparatorChar`, `altDirectorySeparatorChar`, `pathSeparator`.
- **FALSE claims:** Both sync and async use binary UTF-8 (`std::ifstream`/`ofstream` + `gmt::utf8_to_wide`/`wide_to_utf8`), not `wifstream`; `File.exists` uses `fs::is_regular_file` (returns `false` for directories, not `true`); references nonexistent `string / string` operator, `class`, and `CALLSTATICMETHODSYMBOL`.

### 5.15 `stdlib/filesystem/directory-and-directoryinfo.mdx` — `HEAVILY OUTDATED`
- Wrong library name `shard.io` -> `shard.filesystem`.
- **Wrong casing:** `Directory.exists`, `create`, `delete(path)`, `delete(path, recursive)` *(undoc)*; `DirectoryInfo` properties `fullName`, `name`, `exists`, methods `create()`, `delete()`, `ToString()` (`IPrintable`, *undoc*).
- **FALSE claims:** `Directory.exists` & `DirectoryInfo.exists` use `fs::is_directory` (returns `false` for regular files, not `true`); `DirectoryInfo / string` is **NOT** overloaded by return type to yield `FileInfo` (only `DirectoryInfo / string -> DirectoryInfo` and `DirectoryInfo / FileInfo -> FileInfo` exist, `DirectoryInfoType.cpp:215-224`). Wrong callback name `shard_directory_CreateDirectory` (`directory_create`) and `CALLSTATICMETHODSYMBOL`.

### 5.16 `stdlib/filesystem/path-concatenation.mdx` — `HEAVILY OUTDATED`
- Wrong library name `shard.io` -> `shard.filesystem`.
- **NONEXISTENT `string / string -> string` operator:** Majority of page and 3 examples rely on `string / string`, which does not exist anywhere in `FileSystem` or `Primitives.cpp`.
- **FALSE warning:** `DirectoryInfo / FileInfo` does NOT collide with `DirectoryInfo / string` (distinct RHS types; verified by `tests/libraries/filesystem.shard`).
- Wrong `PascalCase` on `Path.*`, `DirectoryInfo.FullName`, `FileInfo.FullName`.

### 5.17 `stdlib/filesystem/special-directories.mdx` — `HEAVILY OUTDATED`
- **ALL 7 static properties are `camelCase` (`SpecialDirectoriesType.cpp:239-260`):** `home`, `currentDirectory`, `applicationData`, `localApplicationData`, `commonApplicationData`, `myDocuments`, `desktop`. Every snippet fails due to `PascalCase`.
- Recommends nonexistent `string / string` and PascalCase `Path.Join`.

### 5.18 `stdlib/json/json-serializer.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.json` (`system/json.shard.cpp`) deleted in `9fa35c7`; zero references in codebase.

### 5.19 `stdlib/json/json-node.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.json` deleted in `9fa35c7`; zero references in codebase.

### 5.20 `stdlib/subprocess/process-and-processstartinfo.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.subprocess` (`system/subprocess.shard.cpp`) deleted in `9fa35c7`; zero references in codebase. (Also unclosed code fence at L300–313.)

### 5.21 `stdlib/subprocess/subprocess-io-and-lifecycle.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.subprocess` deleted in `9fa35c7`; zero references in codebase. (Also unclosed code fence at L319–332.)

### 5.22 `stdlib/async/task-completion-source.mdx` — `HEAVILY OUTDATED`
- Moved into core runtime (`AsyncTypes.cpp:173-200`, `VirtualMachine_Async.cpp`), declared in **root namespace** (no `using async;`, no `system/async.shard.cpp`).
- Produces **`Task<T>`** (NOT nonexistent `ValueTask<T>`), property is lowercase **`.task`** (NOT `.Task`), `SetException` takes **`IThrowable`** (NOT `any`).
- Uses nonexistent `ValueTask.Wait`, `Task.Delay(50).Wait()`, `.Result`, `.IsCompleted`, `Task.Wait`, and wrong `async func -> Task`/`ValueTask<T>`.
- **TWO FALSE WARNINGS:** (1) Multiple awaiters **ARE** supported (`waiters` vector, verified by `tests/async/task_multiple_waiters.shard` — `tcs_single_continuation.shard` is false!); (2) Multiple `SetResult`/`SetException` calls are safely ignored (`if (record.completed) return;`), not corrupting.

### 5.23 `stdlib/async/cancellation-token-and-source.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `CancellationToken` / `CancellationTokenSource` deleted in `9fa35c7`; zero references anywhere; `FileStream`/`NetworkStream` have no cancellation overloads.

### 5.24 `stdlib/http/http-client.mdx` — `HEAVILY OUTDATED`
- Rewritten at `ShardScript.Framework/HttpLib/` (`shard.http`, **commented out** in `ShardScript.Framework/CMakeLists.txt`).
- Wrong namespace `using net;` -> `using http;` (or `shard.http`; types also globally declared).
- Wrong property: `response.StatusCode` -> **`response.Status`** (`HttpResponseClass.cpp`).
- **FALSE "Not implemented" claims:** Timeout defaults to **30s** and `Timeout: int` is r/w; `Post` defaults to `"text/plain"`; `SetHeader`, `ClearHeaders`, `Head`, `Options`, `Delete`, `Put`, `Patch`, `Send(HttpMethod, path, body)`, `FollowRedirects`, `BaseUrl`, `IsClosed`, `Close`, `new HttpClient(host, port)`, and `HttpResponse` (`new HttpResponse(status, body)`, `IDisposable`, `IsSuccess`, `ContentType`, `IsDisposed`, `HeaderCount`, `GetHeader`, `HasHeader`, `GetHeaderName`) are **all implemented**; body uses UTF-8 conversion; updated exception prefixes (`HttpRequestException:`, `ObjectDisposedException:`).

### 5.25 `stdlib/http/http-server.mdx` — `HEAVILY OUTDATED`
- Rewritten at `ShardScript.Framework/HttpLib/` (**commented out** in `CMakeLists.txt`), namespace `http` (not `net`).
- **Wrong handler delegate:** `ServerGetCallback(string) -> string` -> **`HttpHandler(request: HttpRequest) -> HttpResponse`**.
- **Wrong `Listen` model:** Blocking `Listen(host, port)` -> **async zero-arg `await server.Listen()`** on the VM's libuv loop (`listen_uv`), configured via `Host`/`Port` properties or `new HttpServer(port)`, stopped via `server.Stop()`.
- **FALSE "Not implemented" claims:** `Post`, `Put`, `Delete`, `HttpRequest` headers/method/path/body, custom `HttpResponse` status/body, `IsRunning`, `RouteCount`, `Stop()` are all implemented. Default content type is `"text/plain"`.

### 5.26 `stdlib/socket/tcp-sockets.mdx` — `HEAVILY OUTDATED`
- Rewritten at `ShardScript.Framework/Sockets/` (`shard.sockets`, **commented out** in `CMakeLists.txt`), namespace **`sockets`** (not `net`), depends on `streams` (not `io`).
- **`SocketStream` removed** -> replaced by **`NetworkStream`** (`new NetworkStream(socket[, ownsSocket])`, implements `IStream`/`IReadableStream`/`IWritableStream`/`IDisposable`, no `Connect()`, no `CancellationToken`).
- **`Socket` redesigned:** No parameterless ctor (requires `(AddressFamily, SocketType, ProtocolType)` or `(SocketType, ProtocolType)`); `Bind(IPEndPoint) -> void`, `Listen([backlog]) -> void`, `Connect` x3 -> `void`; `Send`/`Receive` take **`byte[]`** (not `string`) + `SendTo`/`ReceiveFrom`/`Shutdown`; async methods return `Task`/`Task<T>` (not `ValueTask<T>`); 16 option/state properties.
- **FALSE "Not implemented" claims:** IPv6, UDP (`UdpClient`/`UdpReceiveResult`), DNS (`Dns`), `TcpClient`/`TcpListener`, `IPAddress`/`IPEndPoint`, and socket options (`NoDelay`, timeouts, buffers, `Blocking`, `DualMode`) are **all implemented**.

### 5.27 `stdlib/interop/native-interop.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.cinterop` (`system/cinterop.shard.cpp`) deleted in `9fa35c7`; zero references in codebase.

### 5.28 `stdlib/reflection/type-introspection.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.reflection` (`system/reflection.shard.cpp`) deleted in `9fa35c7`; zero references in codebase.

### 5.29 `stdlib/time/date-and-time.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.time` (`system/time.shard.cpp`) deleted in `9fa35c7`; zero references in codebase (also broken `/blob/main/` URL vs `master`).

### 5.30 `stdlib/debug/developer-tools.mdx` — `COMPLETELY OBSOLETE / REMOVED`
- `shard.debug` (`system/debug.shard.cpp`) deleted in `9fa35c7`; no `debug` namespace, `typeof`, `sizeof`, `PrintGcInfo`, or `PrintStackFrameInfo`. (Partial CLI-only replacement: `shard --stats` and `--gc-stress`.)

### 5.31 `stdlib/debug/vm-inspection.mdx` — `HEAVILY OUTDATED`
- `-d`/`--decompiled` and `ProgramDisassembler` still exist, but runtime `debug` API (`PrintStackFrameInfo`, `PrintGcInfo`) is deleted.
- **Wrong C++ API:** `ProgramDisassembler(const ApplicationDomain& domain)` (not default-constructed); only public method is `void disassemble(std::wostream& out)` (no `MethodSymbol*` overload); `VirtualProgramImage` (not `ProgramVirtualImage`).
- **FALSE output claims:** Zero ANSI escape codes; header only prints `;  DISASSEMBLY: <name>` (no `Handle`/`Access`/`Return`/etc.); literals print as `literal[N]` (not `pool[N]`), slots as `slot_N`, calls with `[slot N]`/`[ret N]`; missing entry point silently skipped.
- **Outdated opcode table & FALSE warning:** Claims `CAST`/`CASTPRIMITIVE` disassemble as `unknown` (**FALSE**, both are handled); lists removed `pop.n`, `pos`, `newobj`, `callgeneric`, `callinterface`; `halt` takes no operand; misses 22 current opcodes (`ldc.i1`, `ldc.nint`, `ldarg`, `starg`, `load_slot_addr`, `brnull`, `jmptable`, `bor`, `band`, `alloc_heap`, `stscalar`, `stinit`, `stnull`, `stptr`, `finalize`, `call.into`, `ret.placed`, `await`, `is_not_null`, `assert_nonnull`, `cast`, `castprimitive`).
- Outdated interpreter symbol names and raw `<div className=...>`.

---

## 6. Library Building — Concepts, Tutorials & How-To (24 Files)

*(ALL 24 files target the deleted pre-v0.7 C++ API: `<shard/ShardScriptLIB.hpp>`, `<shard/runtime/{MethodCallState,NativeAsync,NativeHelpers,RuntimeException}.hpp>`, `CallState`, `ClassSymbol`, `TypeSymbol`, `ObjectInstance*`, `ObjectRef`, `TYPE_*`, `TRAIT_*`, `CLASS_*`, `GarbageCollector::NullInstance`, `FieldSymbol::SlotIndex`, PascalCase `SymbolBuilder`, and `ShardScript.Framework/system/*.shard.cpp` glob.)*

### Concepts (5 Files)
- **6.1 `library-building/concepts/native-library-overview.mdx` — `HEAVILY OUTDATED`:** Obsolete `CallState` callback & PascalCase `AddClass` API; false `file(GLOB ... *.shard.cpp)` claim; contradicts topological dependency load order by advising lazy `EnsureSymbols`; table of 12 "existing libraries" lists deleted `system/*.shard.cpp` files; omits `libframework`, `EscapeContract`, `MethodEffectSummary`, `drop`, `declare_native_layout`, and `ShardScriptLibrary.h`.
- **6.2 `library-building/concepts/callback-contract-overview.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Documents deleted `ObjectInstance* Callback(const CallState&)` instead of `void fn(FuncCallState&)` / `void fn(AsyncFuncCallState&)`; `ObjectInstance` is now a value handle (`is_null()`); all `As*`, `FromValue`, `FromNint(isTransient)`, `GetArgs<T...>`, `ObjectRef` removed.
- **6.3 `library-building/concepts/garbage-collection-rules.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** False stop-the-world compacting GC description (actual: deferred RC + ZCT + non-moving `SlabAllocator`); completely omits the #1 v0.7 hazard (`ScopedPin`/`PinBatch` around allocations across subsequent allocations), stack placement (`STACK_PINNED`), `EscapeContract`, `Sink` (`Borrowed`/`Bounded`/`Heaped`); documents removed `FromNint(isTransient)`, `ObjectRef`, `DoAsync`, `RunOnThreadPool`.
- **6.4 `library-building/concepts/native-handles-and-object-lifetime.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed headers/APIs; C++ syntax error at L62–65 (missing `{}` body on `TimerHandle` ctor); false `TYPE_NINT`/`isTransient` model (`nint` is a plain scalar `std::uintptr_t`); omits **`drop` finalizers** (idiomatic v0.7 shares one idempotent callback across `drop`, `Dispose`, `close` with `ESC_BORROW`); uses removed `ObjectRef`, `DoAsync`, `TRAIT_DISPOSABLE`.
- **6.5 `library-building/concepts/design-best-practices.mdx` — `HEAVILY OUTDATED`:** Recommends monolithic `.shard.cpp` (v0.7 uses one type/operator per `.cpp` in multi-file CMake subprojects); recommends PascalCase methods & `_field` (v0.7 `.docs/SKILL.md` standardizes `snake_case` methods, `camelCase` fields/props, `PascalCase` types); recommends throwing `std::runtime_error` (use `state.throw_runtime(...)` + `return;`); recommends lazy `EnsureSymbols` instead of registration-time resolution; all snippets use removed APIs (`NativeAsync.hpp`, `DoValueTask`, static `FindTypeByName`, `factory.Array`).

### Tutorials (6 Files)
- **6.6 `library-building/tutorials/your-first-shard-cpp-library.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Nonexistent headers (`ShardScriptLIB.hpp`, `MethodCallState.hpp`); removed `CallState`/`AddClass`/`TYPE_INT`; `add_struct` swaps `(linking, access)` order; standalone CMake missing `ShardScript/third-party/string-intern/include` and unnecessarily sets `WINDOWS_EXPORT_ALL_SYMBOLS`.
- **6.7 `library-building/tutorials/example-math-library.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Wrong path (`system/math.shard.cpp` -> `ShardScript.Framework/Mathlib/`), name (`shard.math` -> `shard.mathlib` v6.2.0), and scope (now 12 types); uses nonexistent `double`/`TYPE_DOUBLE` (`float`/`get_float_primitive()`); removed `CallState`/`GetArgs`/`AddClass` (now `wrap_native` or `FuncCallState`); mixes Reference template into `tutorials/`.
- **6.8 `library-building/tutorials/example-generic-collections.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Falsely claims `shard.collections` implements `Dictionary`/`Queue`/`Stack`/`KeyValuePair` (only `List<T>` + delegates exist in `ShardScript.Framework/Collections/`); wrong `List<T>` internals (`Length`/`ElementAt`/+1 realloc vs `Count`/doubling); removed `Frame->TypeArguments`/`AllocateGeneric`/`getInfo()`; invalid `foreach` syntax.
- **6.9 `library-building/tutorials/example-async-io.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Wrong paths/names/namespaces (`io` -> `streams`, `shard.io` -> `shard.filesystem`); nonexistent `ValueTask<T>` and `CancellationToken`; removed `NativeAsync.hpp`/`DoValueTask`/`RunOnThreadPool`/`FromNint`/`IsAbstract = true` (now `.get()->set_is_virtual(true)`)/`TYPE_BYTE.Array()`; invalid C# `using (stream: ...)` block instead of `defer`.
- **6.10 `library-building/tutorials/example-native-handle-wrapper.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** C++ syntax error at L75–78 (missing `{}` ctor body); removed headers/APIs (`MethodCallState.hpp`, `NativeAsync.hpp`, `SlotIndex`, `FaultedTask`, `DoValueTask`, `IsImplementationOf`, `CLASS_VALUETASK`); omits `drop` & `EscapeContract`; uses removed `using async;`, `ValueTask.Wait`, `.Result`.
- **6.11 `library-building/tutorials/example-http-client-server.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Wrong path (`system/http.shard.cpp` -> `ShardScript.Framework/HttpLib/`, commented out in CMake) and namespace (`net` -> `http`); completely false `HttpServer` architecture (real `HttpServer.Listen()` is async on VM's libuv loop via `AsyncToken`, not a blocking background `std::thread` pumping the loop, and uses `HttpHandler(HttpRequest) -> HttpResponse`); removed APIs (`CallState` copying, `DecrementReference`, `PushFrame`/`PopFrame`/`InvokeMethod`, `strings::WideToUtf8` -> `gmt::wide_to_utf8`); links external `find_package(libuv)` (forbidden — must share engine libuv via `USING_UV_SHARED`); invalid `defer client :=` & `lambda(...)`.

### How-To Guides (13 Files)
- **6.12 `library-building/how-to/library-build-setup.mdx` — `HEAVILY OUTDATED`:** Fabricates a `file(GLOB_RECURSE ... "*.shard.cpp")` `ShardScript.Framework/CMakeLists.txt` outputting to `bin/system/` (actual uses `add_subdirectory(...)` outputting to `bin/`); removed C++ APIs; standalone CMake missing `third-party/string-intern/include` and Windows `IMPORTED_IMPLIB`; unnecessary `WINDOWS_EXPORT_ALL_SYMBOLS`.
- **6.13 `library-building/how-to/reading-arguments.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed `context.Args`, `As*`, `GetArgs<T...>`, `NullInstance`; replaced by `FuncCallState::get_*_argument`, `borrow_argument`, nullable getters, `get_arguments<T...>()`. Uses invalid C-style ShardScript declarations (`double combined = ...`), `double`, and nonexistent `cinterop.Alloc`; misses open-generic `T` aliasing warning and `EscapeContract`.
- **6.14 `library-building/how-to/returning-values.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed `ObjectInstance*` return contract (`Collector.FromValue`/`FromNint`/`AllocateInstance`/`AllocateArray`/`SetElement`); replaced by void `FuncCallState` (`set_return_*`, `new_object_into` into `get_return_destination()`, `allocate_array` + `ArrayView`, `ScopedPin`). Invalid C-style ShardScript declarations; throws `std::runtime_error` instead of `state.throw_*`.
- **6.15 `library-building/how-to/working-with-objects.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed `NativeHelpers.hpp` (`NewObject`, `CallMethod`, `GetField`/`SetField`, `GetProperty`/`SetProperty`, `DecrementReference`), `AllocateGeneric`, `SlotIndex`, `getInfo()`, `Frame->TypeArguments`; replaced by `FuncCallState` methods, `FieldView`, `get_concrete_shape()`, `table.find_or_create_generic_type(...)`. Constructors return `void`, not `self`. Invalid C-style ShardScript syntax; leaked `&#123;' '&#125;` on L214.
- **6.16 `library-building/how-to/working-with-fields.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Nonexistent `FieldSymbol->SlotIndex` (use 0-based `std::uint32_t` slot enum + `state.field(slot)` or `ObjectInstance::get_field(FieldSymbol*)`); nonexistent `Collector.GetStaticField`/`SetStaticField`; invalid chaining `.AddGetter().SetCallback(...).AddSetter()` (doesn't compile); removed `CallState`/`FromNint`/`AddClass`.
- **6.17 `library-building/how-to/working-with-arrays.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed `AllocateArray`, `SetElement`/`GetElement(..., context.Frame)` (L158–162 Info callout is false), `GetArrayLength`, `SymbolFactory::Array`; replaced by `state.allocate_array`/`allocate_byte_array`, `ArrayView` (`length`, `at`, `set_at`, `clear_at`, `at_as<T>`, `bytes()`), `ArrayAdapter`, `ScopedPin`, `table.find_or_create_array_type`. Invalid C-style `for` & declarations in ShardScript.
- **6.18 `library-building/how-to/throwing-typed-exceptions.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed `<shard/runtime/RuntimeException.hpp>` and `shard::runtime_exception`; replaced by `state.throw_runtime`/`throw_argument_null`/`throw_argument_out_of_range` + `return;` and `state.propagate(customThrowableObj)` for custom `IThrowable` structs (which need `stack_trace` getter **and setter**); removed `TRAIT_THROWABLE*`, `IsImplementationOf`, `SetThrowsType`.
- **6.19 `library-building/how-to/generic-types-and-type-parameters.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** False runtime model (`Frame->TypeArguments`, `AllocateGeneric` do not exist; natives are never generic instantiations — read `self.get_concrete_shape()->get_generic_arguments()`); removed `SymbolFactory::GenericType`/`EnumerableOf`, `ClassSymbol`, `SlotIndex`; omits `ESC_BOUNDED`, `ScopedPin`, open-generic `T` aliasing; leaked JSX on L301.
- **6.20 `library-building/how-to/invoking-generic-methods.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Entire premise (`VirtualMachine::SetPendingTypeArguments`, `InvokeMethod`, `Frame->TypeArguments`) is removed! Replaced by `SymbolTable::find_or_create_generic_method` (for managed generics) + `state.try_invoke_{into,integer,boolean,method}`. Also passes capturing lambdas `[valueField]` to `SetCallback` (invalid for plain function pointer `FuncHandler`).
- **6.21 `library-building/how-to/inter-library-dependencies.mdx` — `HEAVILY OUTDATED`:** Outdated versions (`shard.collections`/`shard.streams` are `1.0.0`); omits strict `SemanticVersion` syntax (3-part required, no space after op, no `||`/`+build`); advises obsolete lazy `EnsureSymbols` on every callback instead of registration-time resolution (topologically sorted by `CompilationContext::add_libraries`); removed `CallState`/static `FindTypeByName`/`AllocateGeneric`; wrong `list.Length` (`Count`).
- **6.22 `library-building/how-to/reflection-style-lookups.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed static `SemanticModel::FindTypeByName` (now instance `find_type_by_name`), nonexistent `ClassSymbol::FindMethod`/`FindField`, nonexistent `SymbolRegistrationContext`; wrong `List` backing field `_array` (actual `_items`/`_size`); removed `CallState`/`Runtimer.InvokeMethod`/`TYPE_OBJECT`; outdated `bin/system/collections.dll` path.
- **6.23 `library-building/how-to/async-await-native.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Removed `NativeAsync.hpp`, `DoAsync`, `DoValueTask`, `AsyncScope`, `AsyncValueScope`, `CompletedTask`/`FaultedTask`, `RunOnThreadPool`, `CLASS_VALUETASK`, `ObjectRef`; replaced by `AsyncFuncCallState` (`set_async_handler`, `complete`, `fail`, `complete_sync`, `defer()` -> `AsyncToken`), `EventLoop::schedule_timer`/`get_native_loop()`, `NativeAsyncResource`, `Heaped<ObjectInstance>`, `AsyncMutex`. Also `catch (e: Exception)` should be `RuntimeException`/`IThrowable`.
- **6.24 `library-building/how-to/troubleshooting.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** All 9 cataloged problems/fixes reference removed v0.6 APIs (and L331–360 has C++ bug `g_pointClass.AddField` on pointer); completely misses real v0.7 pitfalls (`ScopedPin` + `--gc-stress`, `set_is_virtual(true)` on custom interfaces, indexator param ordering, default `ESC_GLOBAL`, open-generic aliasing, `Windows.h` include guard, `declare_native_layout` rules, `DelegateRef` rooting gap, `SemanticVersion` rules). Uses Reference template inside `how-to/`.

---

## 7. Library Building — Reference (17 Files)

*(All 17 pages describe the v0.6 PascalCase `SymbolBuilder` / `ClassSymbol` / `CallState` / deleted helper headers. See [Section 9D](#d-native-c-library-api--flat-c-abi) for the full undocumented v0.7.0 Reference API surface.)*

- **7.1 `library-building/reference/shardlib-entrypoint.mdx` — `HEAVILY OUTDATED`:** Cites deleted `<shard/ShardScriptLIB.hpp>` and broken source `<shard/runtime/NativeLibrary.hpp>` (actual: `<shard/LibraryMetadata.hpp>` & `<ShardScriptLibrary.h>`). Missing `ShardLib_GetMetadata` logs a warning & skips (not runtime error), unresolved deps report diagnostics & return `false` (don't throw); `ShardLibMetadata`/`ShardLibDependencyInfo` field names are still accurate, but examples use deleted `CallState`/`AddMethod`/static `FindTypeByName`.
- **7.2 `library-building/reference/headers-quick-reference.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Lists 4 deleted headers (`ShardScriptLIB.hpp`, `MethodCallState.hpp`, `NativeAsync.hpp`, `NativeHelpers.hpp`); falsely claims `<ShardScript.hpp>` omits `GenericTypeSymbol.hpp`/`SymbolFactory.hpp`/async/metadata (it's a full umbrella header — though `ScopedPin.hpp` and `ArrayAdapter.hpp` currently need explicit includes); omits hard `#error` if `<Windows.h>` precedes `<ShardScript.hpp>`.
- **7.3 `library-building/reference/accessibility-and-linking.mdx` — `HEAVILY OUTDATED`:** `ACS_PUBLIC`/`ACS_PRIVATE`/`LINK_STATIC`/`LINK_INSTANCE` and `SymbolAccesibility`/`SymbolLinking` still exist in `MemberSymbol.hpp` (wrong source link `SymbolBuilder.hpp`). Wrong arg order (`add_struct(name, linking, access)` has `linking` BEFORE `access`); `add_constructor` takes no `linking` and returns `void` (not `self`); missing callback causes VM panic (`CallingConvention::None`), not silent no-op.
- **7.4 `library-building/reference/namespace-symbol-builder.mdx` — `HEAVILY OUTDATED`:** Every method renamed to `snake_case`, lambda overloads removed, `AddClass` removed, `add_struct` swaps `(linking, access)`, `add_interface` drops `linking`, `add_enum` adds `isFlags`/`access`; all return `SymbolBuilder<T>` (not raw pointers); missing `add_delegate`, `SymbolTable` ctor overload, `parent` param; falsely claims duplicate namespace errors/overwrites (`lookup_or_create` reuses cleanly).
- **7.5 `library-building/reference/class-symbol-builder.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** `ClassSymbol` and `SymbolBuilder<ClassSymbol>` do **not exist** (unified into `SymbolBuilder<StructSymbol>`). Also documents removed `SetFullName`, `AddInit`, `AddIndexer`, `SlotIndex`, `TRAIT_DISPOSABLE`, `Frame->TypeArguments`, invalid `.AddGetter()...AddSetter()` chaining, and bogus ShardScript `Counter + (3, 4)`.
- **7.6 `library-building/reference/struct-symbol-builder.mdx` — `HEAVILY OUTDATED`:** Falsely describes `StructSymbol` as copy-by-value contrasted with removed `ClassSymbol`; all methods `snake_case` (`add_constructor`, `add_indexator`, `add_delegate`, `declare_global`, `implements` returns `Builder&`); examples assign `SymbolBuilder<StructSymbol>` to `StructSymbol*` and call `.AddField` on a pointer (won't compile); removed `CallState`/`SlotIndex`/`TYPE_DOUBLE`.
- **7.7 `library-building/reference/interface-symbol-builder.mdx` — `HEAVILY OUTDATED`:** All methods `snake_case` (`add_interface`, `add_method`, `add_property`, `add_indexator`, `add_type_parameter`, `implements`, `declare_global`, `get`, `std::wstring_view`, `StructSymbol*`); falsely cites `IsAbstract = true` (actual: `set_is_virtual(true)` — and `add_method` on `InterfaceSymbol` does NOT auto-set it!); CMake snippet has escaped `\${SOURCE_FILE}` artifacts.
- **7.8 `library-building/reference/enum-symbol-builder.mdx` — `HEAVILY OUTDATED` (with `FALSE CLAIMS`):** `add_enum`, `set_flags`, `add_value`, `get`; **FALSE Remarks** claiming `IsFlags` is display-only and every enum gets `|`, `&`, `HasFlag` — `ExpressionBinder_Binary.cpp:483-500` **forbids** bitwise ops on non-flags enums, `HasFlag` doesn't exist, and `IPrintable` isn't auto-bound.
- **7.9 `library-building/reference/constructor-symbol-builder.mdx` — `HEAVILY OUTDATED` (with `FALSE CLAIMS`):** `add_constructor` (not `AddInit`), `snake_case` methods + `EscapeContract`, `set_throws_type`, `set_instance_escape`, `promise_pure_function`; `AddTypeParameter` does NOT exist on constructor builder; **FALSE claim** that constructor callbacks must return `self` (actual: `void(FuncCallState&)`); stray unmatched `}` on L282.
- **7.10 `library-building/reference/method-symbol-builder.mdx` — `HEAVILY OUTDATED`:** `snake_case` methods + `set_handler`, `set_async_handler`, `set_callback(AsyncFuncHandler)`, `EscapeContract`, `set_instance_escape`, `promise_pure_function`; **`IsImplementationOf` REMOVED** (structural resolution); unset callback panics VM; broken `ToArray<T>` example registers `byte[]` return type for `T[]`.
- **7.11 `library-building/reference/property-symbol-builder.mdx` — `HEAVILY OUTDATED`:** `snake_case` (`add_property`, `add_backing_field`, `add_getter(access)`, `add_setter(access)`), `AccessorSymbol` builder methods; **broken `.AddGetter().SetCallback(...).AddSetter()` chaining** (won't compile — must call `add_getter`/`add_setter` on the `PropertySymbol` builder variable); obsolete `CallState` callbacks.
- **7.12 `library-building/reference/indexer-symbol-builder.mdx` — `HEAVILY OUTDATED`:** Renamed **`add_indexator`**; **`AddBackingField` DOES NOT EXIST** on `SymbolBuilder<IndexatorSymbol>` (entire example & warning are false!); misses `AccessorSymbol` effect/escape setters; obsolete `CallState`/`GetElement`/`Frame->TypeArguments`. *(Note: calling `add_parameter` before `add_getter`/`add_setter` IS still required!)*
- **7.13 `library-building/reference/operator-symbol-builder.mdx` — `HEAVILY OUTDATED`:** `add_operator`, `add_cast_operator`, `snake_case` + `EscapeContract`/`set_throws_type`/`set_instance_escape`/`promise_pure_function`; operator token table lists only 11 of **29** overloadable `TokenType`s in `SyntaxFacts.cpp:638-680`; obsolete `CallState`/`TYPE_DOUBLE`.
- **7.14 `library-building/reference/native-callback-helpers.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Deleted `<shard/runtime/NativeHelpers.hpp>` and `shard::GetArgs<T...>`; replaced by `FuncCallState::get_arguments<T...>()` (supports `std::wstring_view`/`gmt::wstring`/`gmt::string`/`ObjectInstance`/`T*`, NOT `const wchar_t*`/`std::wstring`/`ObjectInstance*`; throws `std::invalid_argument`; null string returns empty view) + individual typed/nullable getters + `wrap_native<Func>`. Leaked JS array syntax `['Copies ', ...]` on L37 & L39!
- **7.15 `library-building/reference/async-helpers-reference.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Deleted `<shard/runtime/NativeAsync.hpp>` and all 7 APIs (`DoAsync`, `DoValueTask`, `CompletedTask`, `CompletedValueTask`, `FaultedTask`, `FaultedValueTask`, `CreateRuntimeException`); replaced by `AsyncFuncCallState` + `AsyncToken` + `AsyncRuntime` + `EventLoop` + `AsyncMutex`.
- **7.16 `library-building/reference/native-helpers-reference.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Deleted `NativeHelpers.hpp` (`NewObject`, `CallMethod`, `GetField`/`SetField`, `GetProperty`/`SetProperty`) and nonexistent `Shard_GetStandardInterface`/`ShardStandardInterfaceKind` (plus wrong header path `shard/ShardScriptExtern.hpp` -> `ShardScriptExtern.hpp`); replaced by `FuncCallState`, `ObjectInstance`, `FieldView`, `ArrayView`, `SymbolTable::get_standard_type(StandardTypes::...)`; missing `{}` default args on L31, 37, 42, 48.
- **7.17 `library-building/reference/runtime-exception-reference.mdx` — `COMPLETELY OBSOLETE / REMOVED`:** Deleted `<shard/runtime/RuntimeException.hpp>` and `shard::runtime_exception`; replaced by `FuncCallState::throw_runtime`/`throw_argument_null`/`throw_argument_out_of_range`/`propagate(ObjectInstance)` and `VirtualMachine::raise_runtime_exception`/`raise_exception` + built-in `RuntimeException` and `UndefinedBehaviour`. Also uses `auto [left, right]` violating `AGENTS.md`.

---

## 8. Repository Meta Files & Site-Wide Formatting Defects

- **`docs.json`:** Links to ~22 deleted/obsolete pages (see Executive Summary) and lacks navigation entries for all new v0.7 features (`Linq`, Nullability, `drop`/`weak`, Pragmatic Placement, `libframework`, C ABI, etc.).
- **`AGENTS.md`:**
  - L31 cites deleted source path pattern `ShardScript.Framework/system/<name>.shard.cpp` (should be `ShardScript.Framework/<LibraryName>/src/<File>.cpp`).
  - L61 mentions `.shard.cpp` native library code (no longer used in `ShardScript.Framework`).
  - Numerous existing pages violate `AGENTS.md` rules: missing `description` front matter, missing required closing sections (`See also`/`Source`/`Related articles`), mixing Reference template into `tutorials/` and `how-to/`, raw HTML/Tailwind/React JSX leakage (`<div className=...>`, `<h3 className=...>`, `<ol className=...>`, `<li>`, `&#123;`, `{['...'].map(...)}`, `*[Table conversion failed]*`), double-escaped backslashes (`\\\\n`), unclosed code fences (`stream-interfaces.mdx`, `process-and-processstartinfo.mdx`, `subprocess-io-and-lifecycle.mdx`), and `auto`/braceless `if` in snippets.
- **`README.md`:** Still contains the unmodified Mintlify Starter Kit boilerplate (`# Mintlify Starter Kit`).

---

## 9. Master Inventory of Undocumented v0.7.0 Features

### A. Language Syntax & Semantics
1. **Nullability & Flow Analysis (`T?`):** Non-null by default, `T?`, `nil` alias, `??` coalescing, definite non-null narrowing on locals/params and member paths (`a.B.C != null`), lifted operators on nullable value types, nullable casts, nullable generics (`Box<int?>`), nullable interface widening, nullable `defer` (`tests/semantic/nullable_*.shard`).
2. **`default` & `default(T)` expressions** (`tests/semantic/nullable_default.shard`).
3. **Unified Reference-Semantic `struct` Model:** No `class`, `new(...)` constructors, `->` properties & indexers, expression-bodied members (`=>`), property initializers, static `field` keyword, lowercase `self` alias, strict interface contract rules.
4. **`drop` Placement-Aware Finalizers & `weak` Fields** (`tests/semantic/drop_finalizer.shard`, `weak_fields.shard`).
5. **Checked Exception Effects & `try <expr>` Propagation:** Compile-error checking for unhandled throws, `try <expr>`, 3 parentheseless `catch` forms, `IThrowable.stack_trace` setter, `UndefinedBehaviour`.
6. **Pipe Lambdas (`|x| => expr`) & `CaptureBox` Closures:** Parameter/return inference, shallow by-value capture, stack-placed `CaptureBox`, explicit `this`/generic capture restrictions.
7. **Structured Concurrency & Modern Async:** Unwrapped `async func -> T`, `await` in sync functions, auto-awaiting child tasks, unobserved fault propagation, abandonment on unwind, root-namespace `Task`/`Task<T>`/`TaskCompletionSource<T>` (`.task`)/`ContinueWith`/`Action`.
8. **Other Syntax Additions:** Working `if` expressions, `defer { ... }` blocks & `defer v := expr;`, checked integer overflow (`OverflowException`), 4-way `for x in expr` (`Array`, `RangeEnumerable`, `IEnumerable<T>`, `IIndexable<T>`), implicit numeric/enum widening, primitive `IHashable`/`IComparable<T>`/`Equals`, Unicode identifiers (`tests/semantic/unicode_identifiers.shard`), qualified namespace paths (`tests/semantic/qualified_namespace*.shard`), `: int` & bodyless enums.

### B. Compiler, Runtime, CLI & Tooling
1. **Pragmatic Compiler Phase (`ShardScript/include/shard/pragmatic/`):** `PragmaticAnalyzer`, `PragmaticModel`, `SinkAnalyzer` (`SinkSet`, `SinkSummary`), `PlacementAnalyzer` (`Stack`, `ReturnSlot`/NRVO, `Heap`), `LayoutGenerator`, `FrameLayout`, `TypeShape`, `TypeShapeCache`, `declare_native_layout`.
2. **Deferred-RC + Slab GC (`GarbageCollector`, `ObjectHeader`, `FrameBlockPool`):** 16-byte header, 24-bit RC + flags, `SlabAllocator` + mimalloc, ZCT + Young Table + `reconcile()`, `m_weakSlots`, string interning, specialized write-barrier & placement opcodes (`CALL_METHOD_INTO`, `RETURN_PLACED`, `LOAD_SLOT_ADDR`, `SET_FIELD_*`, `FINALIZE`, `AWAIT`, `IS_NOT_NULL`, `ASSERT_NONNULL`).
3. **CLI Flags & Interactive REPL (`ShardScript.Interpreter`):** `-i`/`--interactive`, `-r`/`--repl` (`InteractiveConsole`), `--stats`, `--gc-stress`, `--lint`, `-d`/`--decompiled`, `--no-std`/`--exclude-std`, `-l`/`--library`, glob expansion, plus bundled `cppdap` (planned DAP).
4. **Build System (`CMakePresets.json`, `build_*.bat/.sh`):** CMake 3.30+, `x64-clang-{debug,release,pgo}`, AVX2, ThinLTO, PGO, `ENABLE_ASAN`.

### C. Standard Library & `ShardScript.Framework`
1. **`ShardScript.Framework/Linq` (`shard.linq`, namespace `linq` — COMPLETELY UNDOCUMENTED):** `Indexed<T>`, `Pair<T, U>`, 7 delegates, 28 lazy enumerable combinators (`as_enumerable`, `map`, `filter`, `flat_map`, `take`, `skip`, `step_by`, `chunks`, `windows`, `zip`, `chain`, `distinct`, `sort`, `reverse`, `inspect`, etc.), 16 terminal operations (`collect`, `partition`, `fold`, `reduce`, `sum`, `average`, `min`/`max`, `count`, `any`, `all`, `first`, `find`, `position`, etc.), and 10 in-place array mutations (`for_each`, `fill`, `shuffle`, `retain`, `rotate`, `sort_in_place`, etc.).
2. **`ShardScript.Framework/Mathlib` (`shard.mathlib`, namespace `math` — 10 UNDOCUMENTED TYPES):** `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Matrix3x3`, `Matrix4x4`, `Complex`, `Noise` (Perlin/Simplex/Fbm/Cellular), `Statistics`, `Easing` (31 curves), plus expanded `Math` (17 constants, 65+ methods) and xoshiro256\*\* seedable `Random`.
3. **`ShardScript.Framework/Streams` (`shard.streams`, namespace `streams`):** Channels (`Channel`, `ChannelImpl<T>`, `IChannel<T>`, `IChannelReader<T>`, `IChannelWriter<T>`, `ChannelReadResult<T>`), `MemoryView`, `BufferPool`, `ReadOnlyMemoryStream`, `SliceStream`, `NullStream`, `TextReader`/`TextWriter` + async extensions, `ByteOrder` + `BinaryReader`/`BinaryWriter` async methods.
4. **`ShardScript.Framework/FileSystem` (`shard.filesystem`, working tree):** `FileInfo`, `FileStream`, `FileMode`, `FileAccess`, `snake_case`/`camelCase` `File`/`Path`/`Directory`/`DirectoryInfo`/`SpecialDirectories`.
5. **`ShardScript.Framework/Sockets` & `HttpLib` (currently commented out in CMake):** `IPAddress`, `IPEndPoint`, `Dns`, `TcpClient`, `TcpListener`, `UdpClient`, `UdpReceiveResult`, `NetworkStream`, `Socket` enums/options; `HttpQuickRequest`, `HttpMethod`, `HttpRequest`, `HttpHandler`, full `HttpClient`/`HttpServer`/`HttpResponse`.
6. **Interpreter `stdio`:** `parse_int(string) -> int?`, `sum(IEnumerable<int>) -> int`, nullable `print`/`println` overloads.

### D. Native C++ Library API & Flat C ABI
1. **`libframework` (`ShardScript/include/shard/libframework/`):** `NativeHandlers.hpp` (`FuncHandler`, `AsyncFuncHandler`), `FuncCallState.hpp` (`InvokeResult`, `InvokeScratch`, `DelegateRef`, typed/nullable getters, `new_object_into`, tiered `try_invoke_*`, `throw_*`/`propagate`), `AsyncFuncCallState.hpp` (`AsyncToken`), `Sink.hpp` (`Borrowed`/`Bounded`/`Heaped`, `sink_upcast`), `ScopedPin.hpp` (`ScopedPin`, `PinBatch`), `FieldView.hpp`, `ArrayView.hpp`, `NativeWrapper.hpp` (`wrap_native`), `AsyncMutex.hpp` (`AsyncMutex`, `RecursiveAsyncMutex`), `adapters/{ArrayAdapter,EnumerableAdapter}.hpp`.
2. **Registration & Contracts:** `ReferenceContract.hpp` (`EscapeContract`: `ESC_BORROW`, `ESC_BOUNDED`, `ESC_GLOBAL`), `MethodEffectSummary` + `promise_pure_function`, `SymbolBuilder` specializations (`DelegateTypeSymbol`, `FieldSymbol`, `AccessorSymbol`, `TypeParameterSymbol`, `StructSymbol`, `InterfaceSymbol`, `EnumSymbol`, `ConstructorSymbol`, `MethodSymbol`, `PropertySymbol`, `IndexatorSymbol`, `OperatorSymbol`), `StandardTypes.hpp`, `SymbolFactory.hpp`, `SymbolTable.hpp`.
3. **Runtime & Pragmatic APIs:** `ObjectInstance` value handle, `GarbageCollector`, `AsyncRuntime` & `NativeAsyncResource`, `EventLoop`, `VirtualMachine`, `PragmaticModel::declare_native_layout`, `TypeShape`.
4. **Generated Flat C ABI & `capigen`:** `ShardScript/include/ShardScriptLibrary.h`, `ShardScriptExtern.h`, `ShardScriptExtern.hpp`, `tools/capi/` (`capigen`), `capiparity.toml`.
