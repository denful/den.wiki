# Dependency System

Den implements its [dependency](modules/aspects/dependencies.nix) system between Hosts, Users, and Homes by using **contexts**.

## The Initial `OS` _Intent_ Context

When configuring an OS, like NixOS or nix-darwin, Den starts with the arguments (context) `{ OS }` and applies them to a `hostAspect`. It is then [expanded](modules/aspects/dependencies.nix) to provide the entire OS configuration by including:

- `hostAspect { host }`
- `hostAspect { OS, fromHost, host }`
- and for each host user, it also includes:
- `userAspect { user }`
- `userAspect { OS, fromUser, user, host }`
- `hostAspect { OS, fromHost, user, host }`

## The `HM` _Intent_ Context

Similarly, when resolving a Home-managed configuration, [home-manager.nix](modules/aspects/provides/home-manager.nix) starts with an initial intent context `{ HM }`, which is later expanded to include:

- `hostAspect { host }`
- `hostAspect { HM, fromHost, host, user }`
- `userAspect { user }`
- `userAspect { HM, fromUser, user, host }`

## How This Relates to `den.default.includes`

Remember that `den.default` is just a dispatcher with the functor `den.lib.parametric.atLeast`.

If you add a function like this:

```nix
den.default.includes = [
  ({ host, ... }: { nixos.x = 1; })
];
```

An `OS` context will produce four different includes according to the table above. This is because the `{ host, ...}` context is too loose and applies multiple times on the host and for each user. To prevent this, you need to make the arguments more explicit by requesting a larger context or by using `den.lib.takes.exactly`:

```nix
den.default.includes = [
  (den.lib.takes.exactly ({ host }: { nixos.x = 1; }))
];
```

This will only be included once, when the context is exactly `{ host }`.

## With Great Power Comes Great Responsibility

Given the flexibility of `den.default`, it is recommended to either use precise contexts or install parametric aspects specifically at the host, user, or home aspects instead of `den.default`.

## Creating Your Own Intent Context

A context is nothing more than a set of arguments. You can create your own that dispatches and includes differently than our built-in `OS` and `HM` contexts.