# Obsolete.  Crux no longer curries functions.  This is left here for historical reference only.

It would be nice if Crux generated uncurried functions.  JavaScript VMs handle them much more smoothly and they read more nicely.

This is tricky.

## Super easy: Saturation

A saturated call is a function call that passes exactly the right number of arguments.  eg

```
let add = fun x y { x + y; };
let ten = add 7 3;
```

It's easy to see that `add` has type `Number -> Number -> Number` and that the application passes exactly the right number of arguments.  We can thus directly generate the desired JS function call `add(7, 3)`.

## Easy: Undersaturation

Consider this code
```
let add = fun x y { x + y; };
let b = add 7;
```

Now we know that `add` has been generated as a two-argument JS function, and we also know that `b` is a partial application.  We can thus generate the code `(function (y) { return add(7, y); })` for `b`.

## Hard: Oversaturation

```
data Operation = { Add; Subtract; };
let compute = fun op {
    match op {
        Add => fun x y { x + y; };
        Subtract => fun x y { x - y; };
    }
};
let result = compute Add 2 4;
```

The signature of `compute` is `Operation -> Number -> Number -> Number`, but the `fun` block only accepts a single argument.  The function then conditionally returns another function.  As a result, the call to `result` has "too many" arguments.

I think what we must do is for `compute` to generate as a 3-arity function along the lines of

```js
function compute(op, _1, _2) {
    if (op[0] == 'Add') {
        return (function (x, y) { return x + y; })(_1, _2);
    } else if (op[0] == 'Subtract') {
        return (function (x, y) { return x - y; })(_1, _2);
    }
}
```

Basically, we generate a 3-arity function that immediately calls into the anonymous functions returned in the original code.

This does mean we'll pay a bit of a performance hit if `compute` is routinely partially applied. :(