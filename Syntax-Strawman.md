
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

## Sums

Type names must start with an uppercase letter.  Type variable names must start with a lowercase letter.

```haskell
data Maybe a {
    Nothing;
    Just a;
}
```

## Records

`:` preceeds type annotations.

```haskell
struct Point {
    x : Int;
    y : Int;
}
```

Types and values live in different namespaces.

```haskell
struct Envelope payload body {
    payload : payload;
    body : body;
}
```
