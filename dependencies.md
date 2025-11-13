# Dependency System

Den implements its [dependency](modules/aspects/dependencies.nix) system between Hosts, Users, and Homes by using **contexts**.


## The Initial `OS` _Intent_ Context

When configuring an OS, like NixOS or nix-darwin, Den starts with the arguments (context) `{ OS }` and applies them to a `hostAspect`. It is then [expanded](modules/aspects/dependencies.nix) to provide the entire OS configuration by including:

- `host.class` from `hostAspect { host }` includes the host owned and static imports.
- `host.class` from `hostAspect { OS, fromHost, host }` parametric imports from host
- and for each host user, it also includes:
- `host.class` from `userAspect { user }` includes the user owned and static imports.
- `host.class` from `userAspect { OS, fromUser, user, host }` parametric imports from user
- `host.class` from `hostAspect { OS, fromHost, user, host }` parametric imports from host

## The `HM` _Intent_ Context

Similarly, when resolving a Home-managed configuration, [home-manager.nix](modules/aspects/provides/home-manager.nix) starts with an initial intent context `{ HM }`, which is later expanded to include:

- `user.class` from `hostAspect { host }` includes the host owned and static imports
- `user.class` from `hostAspect { HM, fromHost, host, user }` parametric imports from host
- `user.class` from `userAspect { user }` includes the user owned and static imports
- `user.class` from `userAspect { HM, fromUser, user, host }` parametric imports from user

## How This Relates to `den.default.includes` or any `parametric.atLeast` functor.

Remember that `den.default` is just an aspect with functor `den.lib.parametric.atLeast`.

If you add a function like this:

```nix
den.default.includes = [
  ({ host, ... }: { nixos.x = 1; })
];
```

This function, when an `OS` context expands, will produce may different includes according to the table above. This is because `den.default` is `parametric.atLeast` and the `{ host, ...}` context is too loose and applies multiple times on the host and for each user. To prevent this, you need to make the arguments more explicit by requesting a larger context or by using `den.lib.takes.exactly`:

```nix
den.default.includes = [
  (den.lib.takes.exactly ({ host }: { nixos.x = 1; }))
];
```

This will only be included once, when the context is exactly `{ host }`.

## With Great Power Comes Great Responsibility

Given the flexibility of `den.default`, it is recommended to either use precise contexts or install parametric aspects specifically at the host, user, or home aspects instead of abusing `den.default`.

> To learn more about the why of Den contexts, read this [discussion](https://github.com/vic/den/discussions/81).

As an example of creating your own routers, see the default-template's [routes.nix](templates/default/modules/aspects/eg/routes.nix)

## Creating Your Own Intent Context

A context is nothing more than a set of arguments. You can create your own that dispatches and includes differently than our built-in `OS` and `HM` contexts.