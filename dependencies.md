# Dependency System

Den implements its [dependency](modules/aspects/dependencies.nix) system between Hosts / Users / Homes by using **contexts**.


## The initial `OS` _Intent_ Context.

When configuring an OS, like NixOS or nix-darwin, Den starts with the arguments (context) `{ OS }` and applies it to a hostAspect. It is then [expanded](modules/aspects/dependencies.nix) to provide the whole OS configuration by including:


- `hostAspect { host }`
- `hostAspect { OS, fromHost, host }`
- and for each host user it also includes:
- `userAspect { user }`
- `userAspect { OS, fromUser, user, host }`
- `hostAspect { OS, fromHost, user, host }`

## The `HM` _Intent_ Context.

Similarly when resolving an home-managed configuration, [home-manager.nix](modules/aspects/provides/home-manager.nix) starts with an initial intent context `{ HM }` which is later expanded to include:

- `hostAspect { host }`
- `hostAspect { HM fromHost host user }`
- `userAspect { user }`
- `userAspect { HM fromUser user host }`

## How this relates to `den.default.includes`

Remember that `den.default` is just a dispatcher with functor `den.lib.parametric.atLeast`.

If you add a function like:

```nix
den.default.includes = [
  ({ user, ... }: { nixos.x = 1; })
];
```

An `OS` context will produce four different includes according to the table above, that is because `{ user, ...}` context is too loose and applies many times on host and for each user. To prevent this, you need to make the arguments either more explicit by asking for a bigger context, or use `den.lib.takes.exactly`:

```nix
den.default.includes = [
  (den.lib.takes.exactly ({ host }: { nixos.x = 1; }))
];
```

This will only be included once, when the context is exactly `{ host }`.

## With great power comes great responsability

Given the flexibility of `den.default` it is recommended to either use precise contexts or install parametric aspects specifically at host/user/home aspects instead of `den.default`.

## Creating your own Intent context.

A context is nothing more than a set of arguments, you can create your own, that dispatch and include differently than our builtin `OS` and `HM` does.