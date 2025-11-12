# Den Angle-Brackets syntax.

Angle brackets is an experimental, opt-in feature.

To enable it, have a module with:

```nix
{ den, ... }:
{
  _module.args.__findFile = den.lib.__findFile;
}
```

Then, bring `__findFile` into scope from module args:

```nix
{ __findFile, ... }:
  den.default.includes = [ <den/home-manager> ];
}
```

When Den's `__findFile` is in scope, you can do:

```nix
   <pro/foo/bar> # and it will resolve to:
   den.aspects.pro.provides.foo.provides.bar

   <pro/foo.includes> # resolves to:
   den.aspects.pro.provides.foo.includes

   <den/import-tree/home> # resolves to:
   den.provides.import-tree.provides.home

   <den.default> # resolves to
   den.default

   # When the vix remote namespace is enabled
   <vix/foo/bar> # resolves to
   den.ful.vix.foo.provides.bar
```
