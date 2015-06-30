
# Guiding Principles

When a human mistakenly writes incorrect code, it should be a compile error.  It should not be a valid program.

Whitespace sensitivity is ok, but there should be a way to opt out eg to simplify machine-generated code.

Traditions are to be ignored if and only if there is benefit to doing so.

No ornery features that introduce lots of dissonant corner cases. (eg TDNR)

# Strawmen

## Whitespace (unimplemented, and maybe a terrible idea!)

* Constructs requiring a block may express that block either by writing a `{` or a `:` followed by a newline and an indent.  These are equivalent.
* If at any time, the innermost block was created by indenting and not `{`, `(`, or `[`, a newline will be treated identically to a semicolon.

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
# Tuples

```
let v = (5, "Hello")     // value of type (Number, String)
let w = (5,) // Value of type (Number,)
let x = () // unit is the empty tuple.  Its type is also written ()
```

# Hard Stuff

## Objects

JS has objects and thus Crux absolutely must be able to access properties and methods of objects.

Complication: Type-directed name dispatch and type inference do not play particularly nicely with one another.

### Row Polymorphism

Crux admits the introduction of an interface type:

```
interface Point {
    x : Number;
    y : Number;
}
```

And a `JSMethod` type.  This type is parameterized across a tuple and a type: the arguments and return type

```
interface JQuery {
    find : JSMethod (String,) JQuery // JS method taking a single string and returning a JQuery
}
```

Interfaces can optionally be "open", which indicates that instances of the type may have additional properties.

```
interface DOMElement {
    querySelector : JSMethod (String,) DOMElement;
    ...
}
```

# Monads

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