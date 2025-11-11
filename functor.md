# The `__functor` pattern.

In Nix, any attribute-set that has a `__functor` attribute can be applied as if it was a function with internal state.

```nix
let 
dup = {
  by = 2;
  __functor = self: num: self.by * num;
};
in dup 3 # => 6
```

## Using `<aspect>.__functor` as a __context-aware__ router.

All aspects in `flake-aspects` have a default `__functor` attribute that looks like:

```nix
{
  nixos = { a = 1; };
  __functor = aspect: context: aspect; # ignores context
}
```

The default `__functor` just ignores its given argument and always returns the aspect that is being applied itself.

This means that you can provide another `__functor` that instead of ignoring `context`, it is able to inspect it along with its own internal state, and as a retult return a different aspect that will ultimately provide settings.


```nix
{
  nixos.foo = 24;
  __functor = aspect: context:
    if context.venus_in_aquarius then aspect
    else { includes = [ den.aspects.other-stuff ] };
}
```