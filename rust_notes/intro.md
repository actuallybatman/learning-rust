# Rust Basics

Rust follows the same execution model as most programming languages: every program starts from the `main` function.

```rust
fn main() {
    // Code goes here
}
```

The `main()` function serves as the entry point of the program.

Functions in Rust are declared using the `fn` keyword.

---

# Printing Statements

Rust uses the `println!` macro to print text to the standard output stream.

```rust
println!("Hello, World!");
```

The `!` indicates that `println!` is a macro rather than a regular function.

---

# Variables

Variables are declared using the `let` keyword.

```rust
let x = 5;
```

A variable's scope is determined by the block (`{}`) in which it is declared.

Rust also supports **shadowing**, which allows a variable to be redeclared with the same name within the same scope.

## Type Inference

Rust can usually infer a variable's type automatically:

```rust
let x = 5;
```

Here, Rust determines that `x` is an integer.

You can also explicitly specify a type:

```rust
let x: i32 = 5;
```

This tells Rust that `x` is a 32-bit signed integer (`i32`).

### Examples

```rust
let x: i32 = 5;
```

This means that the variable `x` is of type `i32` and has the value `5`.

```rust
let y: i32;
```

This declares a variable without assigning it a value.

To suppress warnings for intentionally unused variables, prefix the name with an underscore:

```rust
let _y: i32;
```

---

# Mutable Variables

Variables are immutable by default. To allow modification, prepend the variable declaration with the `mut` keyword.

```rust
fn main() {
    let mut x = 1;

    x += 2;

    println!("{}", x);
}
```

Output:

```text
3
```

---

# Scope

A scope is the region of a program where a variable or item is valid.

Scopes are typically defined using curly braces (`{}`).

## Example

```rust
fn main() {
    let x: i32 = 5;

    {
        let y: i32 = 10;

        println!("Value of X is {} and Y is {}", x, y);
    }

    println!("Value of X is {} and Y is {}", x, y);
}
```

The above program will fail to compile because `y` only exists inside the inner scope:

```rust
{
    let y: i32 = 10;
}
```

Once execution leaves that block, `y` is dropped and can no longer be accessed.

---

# Shadowing

Shadowing occurs when a new variable is declared with the same name as an existing variable. The newer variable temporarily or permanently replaces access to the older one.

## Example

```rust
fn main() {
    let x: i32 = 5;

    {
        let x = 12;

        assert_eq!(x, 12);
    }

    let x: i32 = 42;

    assert_eq!(x, 42);

    println!("Success");
}
```

### `assert_eq!`

The `assert_eq!(a, b)` macro checks whether `a == b`.

* If the condition is true, the program continues.
* If the condition is false, the program panics and terminates.

In the example above:

1. `x` is initially `5`.
2. Inside the inner scope, a new `x` with value `12` shadows the outer variable.
3. After leaving the inner scope, that shadowed variable is dropped.
4. `x` is then redeclared with the value `42`, shadowing the original `x`.

---

# Destructuring

Destructuring allows multiple values to be unpacked into individual variables.

## Example

```rust
fn main() {
    let (mut x, y) = (1, 2);

    x += 2;

    println!("X is {}", x);
    println!("Y is {}", y);
}
```

Output:

```text
X is 3
Y is 2
```

This is called **destructuring** because the tuple `(1, 2)` is broken apart and its values are assigned to separate variables.

```rust
let (x, y) = (1, 2);
```

is equivalent to:

```rust
let x = 1;
let y = 2;
```

but is often cleaner and more concise.
