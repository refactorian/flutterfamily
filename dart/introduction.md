---
sidebar_position: 1
title: Introduction to Dart
description: What is Dart, why use it, how to set it up, and your first program.
---

> Dart is an approachable, portable, and productive language for building fast apps on any platform — mobile, desktop, web, server, and the command line.

---

## What Is Dart?

Dart is a **statically typed, object-oriented** programming language created by Google (announced in 2011, 1.0 in 2013, sound null safety since 2.12, and Dart 3 since 2023). It compiles to native machine code (mobile, desktop, server, CLI), to JavaScript **and WebAssembly** (web), and runs on the Dart VM with a JIT compiler during development.

### Why Dart?

| Feature | Benefit |
|---------|---------|
| **Sound null safety** | Eliminates entire classes of null-pointer bugs |
| **AOT + JIT compilation** | Fast startup (AOT) + hot reload during development (JIT) |
| **Many targets, one codebase** | Native ARM/x64, JavaScript, and WebAssembly from the same source |
| **Strong typing + inference** | Safety without verbosity |
| **Async-first design** | `async`/`await` built into the language |
| **Modern language features** | Records, pattern matching, sealed classes, extension types, dot shorthands, primary constructors |
| **Flutter's language** | Required for Flutter — one of the most popular cross-platform UI frameworks |
| **Familiar syntax** | Feels like Java/Kotlin/Swift/TypeScript — easy to pick up |

---

## Dart vs Other Languages

```
If you know...     Dart will feel like...
──────────────────────────────────────────
Java               Cleaner Java with modern features
Kotlin             Very similar — Dart is simpler in some ways
Swift              Close cousin — similar null safety model
JavaScript         Structured JS with types (and much safer)
Python             More verbose but catches errors at compile time
```

---

## Setting Up

### Option 1 — Install Dart SDK (standalone)

```bash
# macOS (Homebrew)
brew tap dart-lang/dart
brew install dart

# Windows (Chocolatey)
choco install dart-sdk

# Linux (apt) — add Google's package repository once, then install
sudo apt-get update && sudo apt-get install apt-transport-https
wget -qO- https://dl-ssl.google.com/linux/linux_signing_key.pub \
  | sudo gpg --dearmor -o /usr/share/keyrings/dart.gpg
echo 'deb [signed-by=/usr/share/keyrings/dart.gpg arch=amd64] https://storage.googleapis.com/download.dartlang.org/linux/debian stable main' \
  | sudo tee /etc/apt/sources.list.d/dart_stable.list
sudo apt-get update && sudo apt-get install dart

# Verify
dart --version
# Dart SDK version: 3.14.x (stable)
```

### Option 2 — Install Flutter (includes Dart)

```bash
# Flutter includes the Dart SDK
# https://docs.flutter.dev/get-started/install
flutter --version
dart --version  # works after installing Flutter
```

### Editor Setup

- **VS Code**: Install the [Dart extension](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) (add the Flutter extension for Flutter work)
- **IntelliJ / Android Studio**: Install the Dart plugin (bundled with the Flutter plugin)
- **Online**: [dartpad.dev](https://dartpad.dev) — no install needed!

:::tip Keep your SDK current
Dart ships a new stable release roughly every quarter. Run `dart --version` to see what you have, and upgrade with your package manager (or `flutter upgrade` if you use the Flutter SDK). This tutorial targets **Dart 3.14**; features newer than Dart 3.0 are marked with the version that introduced them.
:::

---

## Your First Dart Program

```dart
// hello.dart

void main() {
  print('Hello, Dart! 🎯');
}
```

```bash
dart run hello.dart
# Hello, Dart! 🎯
```

### A More Interesting Example

```dart
// greet.dart

void main() {
  var name = 'Flutter Developer';
  var year = DateTime.now().year;

  print('Hello, $name!');
  print('Welcome to Dart in $year.');
  print('2 + 2 = ${2 + 2}');

  // Call a function
  greet(name: 'World', loud: true);
}

void greet({required String name, bool loud = false}) {
  var message = 'Hello, $name!';
  print(loud ? message.toUpperCase() : message);
}
```

---

## Creating a Dart Project

```bash
# Create a new CLI app
dart create my_app
cd my_app

# Project structure:
# my_app/
# ├── bin/
# │   └── my_app.dart          ← entry point
# ├── lib/
# │   └── my_app.dart          ← library code
# ├── test/
# │   └── my_app_test.dart
# ├── analysis_options.yaml    ← lint rules
# └── pubspec.yaml             ← project config & dependencies

# Other templates: dart create -t <template>
#   console (default) | cli | package | server-shelf | web
```

### pubspec.yaml

```yaml
name: my_app
description: My first Dart app
version: 1.0.0

environment:
  sdk: ^3.14.0        # the lower bound sets your language version

dependencies:
  http: ^1.6.0        # add packages here (or: dart pub add http)

dev_dependencies:
  lints: ^6.1.0
  test: ^1.33.0
```

```bash
# Install dependencies
dart pub get

# Run the app
dart run

# Run tests
dart test

# Format code
dart format .

# Analyze for issues
dart analyze
```

---

## How Dart Compiles

```
Source (.dart)
     │
     ├──► JIT (Dart VM)          ← Development: hot reload, fast edit-run cycle
     │         dart run app.dart
     │
     ├──► AOT (native binary)    ← Production: fast startup, no VM install needed
     │         dart compile exe app.dart
     │
     ├──► JavaScript             ← Web: runs in every browser
     │         dart compile js app.dart
     │
     └──► WebAssembly (WasmGC)   ← Web: faster, more predictable performance
               dart compile wasm app.dart
```

:::info
The SDK constraint in `pubspec.yaml` also picks your **language version**. A package with `sdk: ^3.10.0` can use dot shorthands, but one with `sdk: ^3.0.0` can't, even on a newer SDK. Raise the lower bound to opt in to new language features.
:::

---

## Key Language Concepts at a Glance

```dart
// Every value is an object (even int, bool, functions, and null)
int x = 42;
x.toString();   // '42'
x.runtimeType;  // int

// Strong type inference
var name = 'Dart';        // inferred as String
var count = 0;            // inferred as int
var ratio = 3.14;         // inferred as double
var active = true;        // inferred as bool

// Sound null safety — nulls must be explicit
String nonNullable = 'hello';   // can NEVER be null
String? nullable = null;        // explicitly nullable

// Functions are first-class objects
var twice = (int x) => x * 2;
print(twice(5));  // 10

// Async built-in
Future<String> fetchData() async {
  await Future.delayed(Duration(seconds: 1));
  return 'Data loaded!';
}
```

---

## Dart's Type Hierarchy

```
Object?                     ← top type (dynamic and void are also "top")
├── Object                  ← every non-null value
│   ├── num
│   │   ├── int
│   │   └── double
│   ├── String
│   ├── bool
│   ├── Iterable<E>
│   │   ├── List<E>
│   │   └── Set<E>
│   ├── Map<K, V>
│   ├── Function
│   ├── Record
│   ├── Enum
│   ├── Symbol
│   └── ...your classes
└── Null                    ← only the value null
                              (Null is NOT a subtype of Object)

Never                       ← bottom type: an expression that never completes
                              (e.g. a function that always throws)
```

> In Dart, **every value is an object** — even `null`, `42`, and `true`. With sound null safety, every class except `Null` is a subtype of `Object`, so a variable of type `Object` can never hold `null` — use `Object?` for that.

---

## Comments

```dart
// Single-line comment

/*
  Multi-line comment
  spans multiple lines
*/

/// Documentation comment (shown in IDE tooltips)
/// Supports [markdown] and references to [ClassName.method].
///
/// Example:
/// ```dart
/// var result = add(1, 2); // 3
/// ```
int add(int a, int b) => a + b;
```

---

## Summary

- Dart is **statically typed**, **null-safe**, and **object-oriented**
- It compiles to native code, JavaScript, or WebAssembly, and runs on the VM during development
- The SDK constraint in `pubspec.yaml` controls which language features you can use
- It's the language of **Flutter** — learning Dart = learning Flutter
- The `main()` function is the entry point of every program
- Use `dartpad.dev` to experiment without installing anything
