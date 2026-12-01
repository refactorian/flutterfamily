---
sidebar_position: 3
title: Operators
description: Arithmetic, comparison, logical, bitwise, null-aware, cascade, and spread operators in Dart.
---

Dart has a rich set of operators — the familiar arithmetic and logical ones, plus Dart-specific ones such as `~/` (integer division), `??` / `?.` / `!` (null safety), `..` (cascades), `...` (spread), and `?` (null-aware collection elements). Most can be overloaded in your own classes.

---

## Arithmetic Operators

```dart
int a = 10, b = 3;

print(a + b);   // 13   addition
print(a - b);   // 7    subtraction
print(a * b);   // 30   multiplication
print(a / b);   // 3.3333... double division
print(a ~/ b);  // 3    integer division (truncates)
print(a % b);   // 1    modulo (remainder)
print(-a);      // -10  unary negation

// Integer division (~/) truncates toward zero
print(10 ~/ 3);   // 3
print(-10 ~/ 3);  // -3  (not -4 — it truncates, it doesn't floor)
print(7 ~/ 2);    // 3

// % always returns a non-negative result for a positive divisor
print(-7 % 3);              // 2
print((-7).remainder(3));   // -1 — sign follows the dividend (like C/Java %)

// Double arithmetic
double x = 5.0;
print(x / 2);   // 2.5
print(x ~/ 2);  // 2 — integer division works on doubles too
```

---

## Assignment Operators

```dart
var x = 10;

x += 5;   // x = x + 5   → 15
x -= 3;   // x = x - 3   → 12
x *= 2;   // x = x * 2   → 24
x ~/= 5;  // x = x ~/ 5  → 4
x %= 3;   // x = x % 3   → 1
// x /= 2; // ❌ compile error — `/` always returns double, and x is int

double d = 24;
d /= 4;   // d = d / 4   → 6.0 ✅

// Bitwise compound assignments work too: &=  |=  ^=  <<=  >>=  >>>=

// Null-aware assignment — only assign if currently null
String? name;
name ??= 'Default';  // name is null, so assign 'Default'
name ??= 'Other';    // name is 'Default', so skip
print(name);         // Default
```

---

## Comparison Operators

```dart
print(5 == 5);   // true   equality
print(5 != 3);   // true   inequality
print(5 > 3);    // true   greater than
print(5 < 3);    // false  less than
print(5 >= 5);   // true   greater than or equal
print(5 <= 4);   // false  less than or equal

// == calls the left operand's operator ==. By default (Object) that is
// identity, but String, num, bool, records, and many classes override it.
var s1 = 'hello';
var s2 = 'hello';
print(s1 == s2);          // true  — String compares by value
print(identical(s1, s2)); // true  — identical constant literals are canonicalized

var list1 = [1, 2, 3];
var list2 = [1, 2, 3];
print(list1 == list2);          // false — List doesn't override ==
print(identical(list1, list2)); // false
// Use package:collection or listEquals() from Flutter for deep equality

// Records compare structurally
print((1, 'a') == (1, 'a'));    // true
```

---

## Logical Operators

```dart
bool a = true, b = false;

print(a && b);  // false  AND (short-circuits)
print(a || b);  // true   OR  (short-circuits)
print(!a);      // false  NOT

// Short-circuit evaluation
bool checkA() { print('A checked'); return true; }
bool checkB() { print('B checked'); return false; }

checkA() || checkB();  // prints "A checked" only (B skipped — already true)
checkB() && checkA();  // prints "B checked" only (A skipped — already false)
```

---

## Bitwise Operators

```dart
int a = 12;  // binary 1100 (Dart has no 0b literal — use int.parse('1100', radix: 2))
int b = 10;  // binary 1010

print(a & b);    // 8   (1000)   AND
print(a | b);    // 14  (1110)   OR
print(a ^ b);    // 6   (0110)   XOR
print(~a);       // -13          NOT (two's complement)
print(a << 2);   // 48  (110000) left shift
print(a >> 1);   // 6   (0110)   arithmetic right shift (keeps the sign)
print(-16 >> 2); // -4
print(-16 >>> 60); // 15         logical (unsigned) right shift — fills with 0s
print(a.toRadixString(2)); // '1100' — inspect bits
```

---

## Type Test Operators

```dart
Object obj = 'Hello';

print(obj is String);    // true
print(obj is int);       // false
print(obj is! int);      // true  (NOT int)

// After is, Dart promotes the type automatically
if (obj is String) {
  print(obj.length);  // no cast needed!
}

// as — explicit cast (throws if wrong)
String str = obj as String;  // safe here
// int n = obj as int;       // throws TypeError at runtime

// Prefer `is` checks or patterns over `as` — they can't throw
if (obj case String s when s.isNotEmpty) print(s);
```

---

## Null-Aware Operators ⚡

These are some of Dart's most useful operators:

```dart
String? lookup(String key) => key == 'user' ? 'Alice' : null;

// ?? — if-null operator
String display = lookup('guest') ?? 'Guest';  // 'Guest'
String display2 = lookup('user') ?? 'Guest';  // 'Alice'

// ??= — null-aware assignment
String? config;
config ??= 'default';  // assigns because config is null
config ??= 'other';    // skips because config is now 'default'

// ?. — null-safe method/property call
String? text = lookup('missing');
print(text?.length);        // null (instead of throwing)
print(text?.toUpperCase()); // null

// ?. short-circuits the REST of the chain, so no second ?. is needed
// after a non-nullable member: text?.trim().length is fine.
print(text?.trim().length); // null

// ?[] — null-safe index access
List<int>? nums;
print(nums?[0]);  // null

// ! — null assertion: "I know this isn't null" (throws if it is)
String sure = lookup('user')!;     // 'Alice'
// lookup('x')!;                   // ❌ throws TypeError at runtime

// Chaining null-aware operators
class User {
  Address? address;
}
class Address {
  String? city;
}

User? user = null;
print(user?.address?.city ?? 'Unknown'); // 'Unknown'
```

---

### Null-Aware Collection Elements `?` (Dart 3.8+)

Prefix an element with `?` inside a list, set, or map literal to include it **only if it isn't null**:

```dart
String? nickname;            // null
int? age = 30;

var tags = ['user', ?nickname, ?age?.toString()];
print(tags); // [user, 30]   — the null nickname was skipped

// In maps, ? works on keys and/or values
var query = {
  'q': 'dart',
  'page': ?age,              // entry omitted when age is null
};
print(query); // {q: dart, page: 30}

// Before Dart 3.8 you had to write:
var oldTags = ['user', if (nickname != null) nickname];
```

---

## Conditional (Ternary) Operator

```dart
int score = 85;
String grade = score >= 90 ? 'A' : (score >= 80 ? 'B' : 'C');
print(grade);  // B

// Same as:
String grade2;
if (score >= 90) {
  grade2 = 'A';
} else if (score >= 80) {
  grade2 = 'B';
} else {
  grade2 = 'C';
}

// For more than two branches, a switch expression reads better (Dart 3):
String grade3 = switch (score) {
  >= 90 => 'A',
  >= 80 => 'B',
  _     => 'C',
};
```

---

## Cascade Operator `..`

Cascade lets you chain multiple calls on the same object without repeating the variable:

```dart
// Flutter example — without cascade:
var paint = Paint();
paint.color = Colors.blue;
paint.strokeWidth = 2.0;
paint.style = PaintingStyle.stroke;

// With cascade:
var paint2 = Paint()
  ..color = Colors.blue
  ..strokeWidth = 2.0
  ..style = PaintingStyle.stroke;

// Works with method calls too
var buffer = StringBuffer()
  ..write('Hello')
  ..write(', ')
  ..writeln('World!');

// Null-aware cascade: ?..
// Only cascades if the object is non-null
StringBuffer? maybeBuffer = null;
maybeBuffer?..write('hello')..write(' world');  // nothing happens

// Cascade returns the original object
var list = <int>[]
  ..add(1)
  ..add(2)
  ..add(3);
print(list); // [1, 2, 3]
```

---

## Spread Operator `...`

```dart
// Spread in lists
var first = [1, 2, 3];
var second = [4, 5, 6];
var combined = [...first, ...second];
print(combined); // [1, 2, 3, 4, 5, 6]

// Null-aware spread: ...?
List<int>? maybe = null;
var safe = [1, 2, ...?maybe, 3];
print(safe); // [1, 2, 3]

// Spread in maps
var defaults = {'color': 'blue', 'size': 10};
var overrides = {'color': 'red'};
var merged = {...defaults, ...overrides};
print(merged); // {color: red, size: 10}  (override wins)

// Spread in sets
var a = {1, 2, 3};
var b = {3, 4, 5};
var union = {...a, ...b};
print(union); // {1, 2, 3, 4, 5}
```

---

## Increment & Decrement

```dart
var i = 5;

// Prefix — increment then return
print(++i);  // 6 (i is now 6)
print(--i);  // 5 (i is now 5)

// Postfix — return then increment
print(i++);  // 5 (returns 5, then i becomes 6)
print(i--);  // 6 (returns 6, then i becomes 5)
print(i);    // 5
```

---

## Operator Overloading

You can define custom behavior for operators in your classes:

```dart
class Vector {
  final double x, y;
  const Vector(this.x, this.y);

  // Overload +
  Vector operator +(Vector other) => Vector(x + other.x, y + other.y);

  // Overload -
  Vector operator -(Vector other) => Vector(x - other.x, y - other.y);

  // Overload *
  Vector operator *(double scalar) => Vector(x * scalar, y * scalar);

  // Overload == (must also override hashCode)
  @override
  bool operator ==(Object other) =>
      other is Vector && x == other.x && y == other.y;

  @override
  int get hashCode => Object.hash(x, y);

  // Overload [] for index access
  double operator [](int index) {
    if (index == 0) return x;
    if (index == 1) return y;
    throw RangeError.index(index, this);
  }

  @override
  String toString() => 'Vector($x, $y)';
}

void main() {
  var v1 = Vector(1, 2);
  var v2 = Vector(3, 4);
  print(v1 + v2);   // Vector(4.0, 6.0)
  print(v1 * 3);    // Vector(3.0, 6.0)
  print(v1 == v2);  // false
  print(v1[0]);     // 1.0
}
```

### Overloadable Operators

```
<    >    <=   >=
+    -    *    /    ~/    %
|    ^    &    <<   >>   >>>
==   []   []=  ~    unary-
```

`!=` is not overloadable — `a != b` is always `!(a == b)`. Operators such as `&&`, `||`, `??`, `?.`, `is`, and `as` can't be overloaded either. For a unary minus, declare `operator -()` with no parameters.

---

## Operator Precedence (High → Low)

```
Unary postfix   e.  e?.  e!  e++  e--  e()  e[]
Unary prefix    -e  !e   ~e  ++e  --e  await
Multiplicative  *  /  ~/  %
Additive        +  -
Shift           <<  >>  >>>
Bitwise AND     &
Bitwise XOR     ^
Bitwise OR      |
Relational      <  >  <=  >=  as  is  is!
Equality        ==  !=
Logical AND     &&
Logical OR      ||
If-null         ??
Conditional     ?:
Cascade         ..  ?..
Assignment      =  *=  /=  +=  -=  etc.
```

---

## Summary

| Category | Operators |
|----------|-----------|
| Arithmetic | `+  -  *  /  ~/  %` |
| Assignment | `=  +=  -=  *=  /=  ~/=  %=  ??=` (and bitwise forms) |
| Comparison | `==  !=  <  >  <=  >=` |
| Logical | `&&  \|\|  !` |
| Bitwise | `&  \|  ^  ~  <<  >>  >>>` |
| Type test | `is  is!  as` |
| Null-aware | `??  ??=  ?.  ?[]  !  ?..  ...?` |
| Null-aware element (3.8+) | `[?x]`, `{?k: ?v}` |
| Cascade | `..  ?..` |
| Spread | `...  ...?` |
| Conditional | `? :` |
