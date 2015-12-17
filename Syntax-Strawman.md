# Guiding Principles

Reject ideas that make particular use cases slightly more convenient at the cost of increasing overall complexity. eg implicit type coercion, implementation inheritance.

Typed FP is brilliant.

Compile to fast, small, and readable JS.

Errors made by programmers should result in failed compiles instead of programs that run but misbehave.

Crux's biggest contribution to the state of the art is the blending of old, good CS ideas with modern programmer culture.  We aim to follow conventions set by other languages and tools unless doing so would compromise the underlying semantics.

## Comments

Use `//` and `/* */`.  Same as C++.

## Binding Values

```ocaml
let x = 22;
```

### Mutable Values

```ocaml
let mutable x = 22;
```

## Functions

The last expression in a function is automatically the return result.

```ocaml
fun pythagoras(x, y) {
    sqrt(x * x + y * y);
};
```

A `return` expression is also available.  It works like you expect.

```ocaml
fun id(b) {
    return b;
};
```

Anonymous functions are also available:

```ocaml
let pythagoras = fun(x, y) {
    sqrt(x * x + y * y);
};
```

## Expressions

Function application is as in C and friends.

```ocaml
f(x, y, z);
```

### Expressions

Crux does not have "statements."  Everything is an expression.

Crux applies global type inference to all expressions.

### `let` Expressions

`let` is an expression which introduces a symbol for the rest of the current block.  Its own value is `Unit`.

You can ascribe a type annotation to the symbol created with a `let` binding.  This is not a cast.  It is more like an extra constraint placed upon the type solver.  Type checking will fail if this extra constraint is inconsistent with normal type inference.

```
let pi : Number = 3.141592;
```

In the unusual situation that you want an expression-local definition, you can use parens and the semicolon operator.

```ocaml
f(let x = 22 ; x);
```

### `if` Expressions

```
if some_bool then true_val else false_val;
```
or
```
if b { t }
```
or
```
if b { t } else { f }
```

`if` is an expression, so it can be used where you'd use a ternary in C-like languages.

## Sums

Type names must start with an uppercase letter.  Type variable names must start with a lowercase letter.  Type variables are separated from type names via simple whitespace.

```
data Maybe a {
    Nothing;
    Just a;
};
```

## Type aliases

```
type Distance = Number;
```

Type aliases can themselves have type parameters

```
type Promise a b = {
    resolve: ((a) -> ()) -> ()
};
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

```
type Envelope payload body = {
    payload : payload,
    body : body
};
```

## Pattern matching

```
match some(expr) {
    None => thing;
    Some p => other_thing p;
};
```

## Loops

```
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

[Go here!](https://github.com/andyfriesen/crux/blob/master/design/objects.md)

# Monads (unimplemented)

I hope I get a chance to implement this someday, because I think it's atypically clever.

Introduce a new syntactic form `let pattern = do expr;` which mechanically desugars to
```
bind(expr, (fun pattern { /* rest of block goes here */ }));
```
Where `bind` is monadic bind.

The strength of this form is that it's a very small, extremely simple little syntax feature that permits the cool Haskell stuff to be written cleanly:
* Async programming a la `async`/`await` in C#/Dart/etc
* Error propagation via `Maybe` or `Either`
* Parsers