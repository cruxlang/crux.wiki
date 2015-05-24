
# Guiding Principles

When a human mistakenly writes incorrect code, it should be a compile error.  It should not be a valid program.

Whitespace sensitivity is ok, but there should be a way to opt out eg to simplify machine-generated code.

Traditions are to be ignored if and only if there is benefit to doing so.

# Strawmen

## Whitespace

* `{` is equivalent to indenting.
* `}` is equivalent to unindenting.
* `;` is equivalent to a newline.

## Comments

Use `//` and `/*`.  There's no benefit to deviating from C++.

## Binding Values

```ocaml
let x = 22;
```

### Mutable Values

```ocaml
let mutable x = 22;
```

## Defining functions

```ocaml
let pythagoras = fun x y {
    sqrt (x * x + y * y);
};
```

### Nullary functions

Nullary functions technically do not exist.  Pass "unit"

```ocaml
let fire_missles = fun () {
   ...
};
```

## Expressions

Function application is as in OCaml and Haskell.  Separate the function from its arguments by a space.

```ocaml
f x y z
```

### Let expressions

`let` is an expression which introduces a symbol for the rest of the current block.  Its own value is that of the bound symbol.

If you want an expression-local definition, use parens and the semicolon operator.

```ocaml
f (let x = 22 ; x)
```

## Sums

Type names must start with an uppercase letter.  Type variable names must start with a lowercase letter.

```rust
data Maybe a {
    Nothing;
    Just a;
}
```

## Records

`:` preceeds type annotations.

```rust
struct Point {
    x : Int;
    y : Int;
}
```

Types and values live in different namespaces.

```rust
struct Envelope payload body {
    payload : payload;
    body : body;
}
```

## Pattern matching

```rust
match some expr {
    None => thing;
    Some p => other_thing p;
}
```

## Conditionals

```rust
if something {
    stuff;
} else {
    other_stuff;
}
```

Is sugar for

```rust
match something {
    true => {
        stuff;
    };
    false => {
        other_stuff;
    };
}
```
