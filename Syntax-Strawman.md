
# Guiding Principles

Marriage between rock-solid PL ideas and familiar, accessible syntax.

Offer extreme expressive power in a simple, accessable package.

No questionable features that introduce bugs at the cost of "looking nicer". (eg CoffeeScript's absurd whitespace rules)  Pretty-looking code is important, but precision is crucial.

Compile to fast, small, and readable JS.

When a human mistakenly writes incorrect code, it should be a compile error.  It should not be a valid program.  Avoid situations where common human errors produce well-formed but incorrect code.

Whitespace sensitivity is ok, but there should be a way to opt out eg to simplify machine-generated code.

Traditions are to be ignored if and only if there is benefit to doing so.

No ornery features that introduce lots of dissonant corner cases, even if "everyone else does that." (eg TDNR)

# Strawmen

## Whitespace (unimplemented, and maybe a terrible idea!)

* Constructs requiring a block may express that block either by writing a `{` or a `:` followed by a newline and an indent.  These are equivalent.
* If at any time, the innermost block was created by indenting and not `{`, `(`, or `[`, a newline will be treated identically to a semicolon.

## Comments (unimplemented)

Use `//` and `/*`.  There's no benefit to deviating from C++.

## Binding Values

```ocaml
let x = 22;
```

### Mutable Values (unimplemented)

```ocaml
let mutable x = 22;
```

## Defining functions

```ocaml
let pythagoras = fun(x, y) {
    sqrt (x * x + y * y);
};
```

There is also shorthand:

```ocaml
fun pythagoras(x, y) {
    sqrt(x * x + y * y);
};
```

### Nullary functions

```ocaml
fun fire_missles() {
   ...
};
```

## Expressions

Function application is as in C and friends.

```ocaml
f(x, y, z);
```

### Let expressions

`let` is an expression which introduces a symbol for the rest of the current block.  Its own value is that of the bound symbol.

If you want an expression-local definition, you can use parens and the semicolon operator.

```ocaml
f (let x = 22 ; x);
```

## Sums

Type names must start with an uppercase letter.  Type variable names must start with a lowercase letter.

```rust
data Maybe a {
    Nothing;
    Just a;
};
```

## Type aliases (unimplemented)

```haskell
type Distance = Number;
```

## Records

Crux records are row-polymorphic bags of typed fields.  Crux record types are written as `name:Type` pairs within curly braces.

```rust
type Point = {
    x : Number,
    y : Number
};
```

Types and values live in different namespaces.

```rust
type Envelope payload body = {
    payload : payload,
    body : body
};
```

## Pattern matching

```rust
match some(expr) {
    None => thing;
    Some p => other_thing p;
};
```

## Conditionals (unimplemented)

```rust
if something {
    stuff;
} else {
    other_stuff;
};
```

## Loops (unimplemented)

```rust
while something {
    stuff;
}
```

# Tuples (unimplemented)

```
let v = (5, "Hello");     // value of type (Number, String)
let w = (5,); // Value of type (Number,)
```

# Hard Stuff

## Objects

[Go here!](https://github.com/andyfriesen/Crux/blob/master/design/objects.md)

# Monads (unimplemented)

I hope I get a chance to implement this someday, because I think it's atypically clever.

Introduce a new syntactic form `let pattern = do expr;` which mechanically desugars to
```c
bind expr (fun pattern { /* rest of block goes here */ })
```
Where `bind` is monadic bind.

The strength of this form is that it's a very small, extremely simple little syntax feature that permits most of the cool Haskell stuff to be written cleanly:
* Async programming a la `async`/`await` in C#/Dart/etc
* Error propagation via `Maybe` or `Either`
* Parsers