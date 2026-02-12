# Debugging Tips

## use `builtins.trace` or `builtins.break`

Use `trace` to print values while debugging or `break` to enter a repl
at some particular evaluation part.

```nix
den.aspects.foo = { user, ... }@context:
(builtins.trace context { 
  nixos = { ... };
})
```

## repl is your friend

Use the `nix repl` command to load your flake and be able to interatively
inspect produced outputs.

```shell
nix repl
> :lf . # load flake
> nixosConfigurations.igloo.config # inspect values
```

## inspect den tree

temporarely expose `den` as flake output so you can inspect `den.aspects.<foo>`

```nix
{ den, ... }:
{
  flake.den = den; # remove this once you are done debugging.
}
```

## trace context keys

Adding the following parametric include will give you traces of how context is applied.

```nix
den.default.includes = [
  (context: builtins.trace (builtins.attrNames context) { })
];
```

## manually resolve some aspect

at repl:

```nix
# if foo is parametric, use `(den.aspects.foo { params... }).resolve ...`
> module = den.aspects.foo.resolve { class = "homeManager"; aspect-chain = [ ]; }
> config = (lib.evalModules { modules = [ module ]; }).config
```

## obtain a host main module

at repl:

```nix
> module = den.hosts.x86_64-linux.igloo.mainModule
> config = (lib.evalModules { modules = [ module ]; }).config
```