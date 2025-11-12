# Context-Aware Functional Aspects

Functors are how Den achieves context adaptation and configuration parameterization.

A **Parametric** aspect is one whose sole purpose is to dispatch to other aspects based on an existing context.

## The `parametric.exactly` Functor

For example:

```nix
let
  a = { x, ... }: { nixos.foo = x; };
  b = { x, y }: { nixos.foo = y; };
  c = { z }: { nixos.foo = z; };

  F = {
    includes = [ a b c ];
    __functor = den.lib.parametric.exactly;
  };
in F
```

When the `F` aspect is applied like `F { x = 0; y = 1; }`, it will only invoke the `b` function, since it is the ONLY function that takes exactly the named arguments `{ x, y }`, no more, no less.

## The `parametric.atLeast` Functor

Using the same example as before:

```nix
let
  a = { x, ... }: { nixos.foo = x; };
  b = { x, y }: { nixos.foo = y; };
  c = { z }: { nixos.foo = z; };

  F = {
    includes = [ a b c ];
    __functor = den.lib.parametric.atLeast;
  };
in F
```

Calling `F { x = 1; y = 2; }` will invoke `a` and `b`, including both of their results. In this example, this causes different values of `nixos.foo` to be set.

## The Definition of `den.default`

The [complete definition](modules/aspects/defaults.nix) of `den.default` is as follows:

```nix
den.default.__functor = den.lib.parametric.atLeast;
```

This means that the `den.default` aspect is nothing more than a router that will include results from its `.includes` functions according to the current context.

## Fixed-Context Aspects and Context Adaptation

Context adaptation refers to changing the context of an existing aspect, making it provide a different set of modules.

An aspect calling `parametric` with an attribute set becomes a fixed or known-context aspect and can be included as if it were a static aspect without having to call it as a function.

This example adapts an aspect by replacing its inner `__functor` twice:

```nix
let
  a = { x, ... }: { nixos.foo = x; };
  b = { x, y, ... }: { nixos.foo = y; };

  original = { 
    includes = [ a b ];
    __functor = den.lib.parametric { x = 0; };
  };

  incremented = den.lib.parametric { x = 1; } original;

  adapted = den.lib.parametric { x = 0; y = 1; } incremented;

in adapted
```

## Incremental Contexts

The `den.lib.parametric.expands` functor allows you to append an attribute set to whatever context is received at the call.

```nix
# will merge { y = 1; } with whatever context is given
adapted = den.lib.parametric.expands { y = 1; } incremented;
```

## Advanced Context Handling

You can either provide your own `__functor` or use `den.lib.parametric (fn)`, where `fn` is `apply -> aspect -> ctx -> aspect`. This takes an `apply` (`ctx -> include -> aspect`) function that will apply the context to each of the original aspect's includes and return all results as includes of a new aspect.

The [code](nix/lib.nix) for this is probably clearer than my explanation.