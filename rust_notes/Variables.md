# Variables

## Note

The underscore (`_`) can be used as a digit separator to improve readability. It does **not** affect the value of the number.

For example:

```rust
let x = 1_000_000;
```

is exactly the same as:

```rust
let x = 1000000;
```

---

# Integers

Rust provides both **signed** and **unsigned** integer types.

## Signed Integers

Signed integers can represent both positive and negative numbers.

//Signs lol cos its both positive and negative DUHHH//

They are prefixed with `i` followed by their bit size:

```rust
i8
i16
i32
i64
i128
isize
```

Example:

```rust
let x: i32 = -42;
```

---

## Unsigned Integers

Unsigned integers can only represent non-negative values.

//No signs lol cos its positive//

They are prefixed with `u` followed by their bit size:

```rust
u8
u16
u32
u64
u128
usize
```

Example:

```rust
let x: u32 = 42;
```

---

# Fun Fact: How Negative Numbers Are Stored

Modern computers typically store signed integers using **two's complement**.

Let's take `42` as an example.

Binary representation of `42`:

```text
00101010
```

### Step 1: Invert all bits

```text
11010101
```

### Step 2: Add 1

```text
11010101
+      1
---------
11010110
```

The result:

```text
11010110
```

represents `-42` in an 8-bit signed integer.

This representation allows addition and subtraction hardware to work efficiently for both positive and negative numbers.

---

# Type Casting

Rust allows explicit conversion between numeric types.

You can either use a suffix on a literal or use the `as` keyword.

Example:

```rust
fn main() {
    let x: i32 = 36_i64 as i32;

    println!("Does it work?");
}
```

Here:

1. `36_i64` creates a 64-bit integer.
2. `as i32` converts it into a 32-bit integer.
3. The result is stored in `x`.

---

# Checked Arithmetic

Rust provides safe arithmetic methods that detect overflow.

One such method is `checked_add()`.

```rust
fn main() {
    let y = i16::checked_add(251, 8).unwrap();

    assert_eq!(y, 259);
}
```

### How It Works

```rust
i16::checked_add(a, b)
```

returns:

* `Some(result)` if the addition succeeds.
* `None` if the operation would overflow.

Because `251 + 8 = 259` fits inside an `i16`, the result is:

```rust
Some(259)
```

Calling `.unwrap()` extracts the value.

---

# Number Literals

Rust supports several number systems directly in code.

| Format      | Prefix | Example      |
| ----------- | ------ | ------------ |
| Decimal     | None   | `255`        |
| Hexadecimal | `0x`   | `0xff`       |
| Octal       | `0o`   | `0o77`       |
| Binary      | `0b`   | `0b11111111` |

Example:

```rust
fn main() {
    let v = 1_024 + 0xff + 0o77 + 0b1111_1111;

    assert!(v == 1597);
}
```

Breakdown:

```text
1_024      = 1024
0xff       = 255
0o77       = 63
0b11111111 = 255
```

Therefore:

```text
1024 + 255 + 63 + 255 = 1597
```

The assertion succeeds because the value of `v` is indeed `1597`.
