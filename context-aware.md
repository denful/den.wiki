# Context-Aware Functional Aspects

Functors are how Den achieves context adaptation and configuration parameterization.

Be sure to read the section about [Functors](functor.html).

> A **Parametric** aspect is one whose sole purpose is to dispatch to its `.includes` _functions_ based on an existing context.

You create a parametric aspect by using one of the `den.lib.parametric` combinators detailed below.

The most common and frequenly used is the `den.lib.parametric` function itself, it expects an **attribute-set** and creates a parametric aspect from it.

```nix
den.aspects.foo = den.lib.parametric {
  nixos.foo = 1;
  includes = [ den.aspects.bar ];
};
```

The `foo` aspect will be able to take any type of context (argument), for example it can be applied with `foo { x = 1; }` and `foo` will **forward** the same context `{ x }` to `bar` or any other of its `.includes` as long as they can take `atLeast` the same argument names.

> IMPORTANT: The `parametric` function is an alias for the `parametric.withOwn` combinator. All other combinators focus **only** on applying context to functions from their includes list. However, `parametric.withOwn` is an `parametric.atLeast` that **also** includes the aspect's owned modules and static imports in its result. This is to aid creating chains of parametric aspects conveniently.


## The `parametric.exactly` Functor

For example:

```nix
let
  a = { x, ... }: { nixos.foo = x; };
  b = { x, y }: { nixos.foo = y; };
  c = { z }: { nixos.foo = z; };

  F = parametric.exactly {
    includes = [ a b c ];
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

  F = parametric.atLeast {
    includes = [ a b c ];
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

An aspect calling `parametric.fixedTo` with an attribute set becomes a fixed or known-context aspect and can be included as if it were a static aspect without having to call it as a function.

The `parametric.expands` functor allows you to append an attribute set to whatever context is received at the call.

This example adapts an aspect by replacing its inner `__functor` twice:

```nix
let
  a = { x, ... }: { nixos.foo = x; };
  b = { x, y, ... }: { nixos.foo = y; };

  # when original is used, it will only call a since b needs more context
  original = parametric.fixedTo { x = 0; } { 
    includes = [ a b ];
  };

  # replaces the context, but updated will still only invoke a.
  updated = parametric.fixedTo { x = 1; } original;

  # when adapted is used, it will call both a and b, { x = 0, y = 2 }
  adapted = parametric.expands { y = 2; } original;

in adapted
```

## Advanced Context Handling

You can either provide your own `__functor` or use `den.lib.parametric (fn)`, where `fn` is `apply -> aspect -> ctx -> aspect`. This takes an `apply` (`ctx -> include -> aspect`) function that will apply the context to each of the original aspect's includes and return all results as includes of a new aspect.

The [code](nix/lib.nix) for this is probably clearer than my explanation.


Also, note that since all parmetric combinators are themselves functors, the following two are exactly the same:

```nix
# constructor style
parametric.atLeast {
  includes = [ a b ];
};

# setting __functor attribute
{
  includes = [ a b ];
  __functor = parametric.atLeast;
}
```

The first is more idiomatic and does not surfaces the internal `__functor` unless more advanced stuff are needed.