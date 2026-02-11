# OS HomeManaged Configuration Dependencies

When [home-manager integration](modules/aspects/provides/home-manager/hm-integration.nix) has been enabled on a Host, the following happens to resolve the complete `homeManager` class configuration for a User.

The first step is, given an `{ OS, host }` context, Den [detects](modules/aspects/provides/home-manager/hm-os-host.nix) if the host has any home-managed user and if the host class is supported by the home-managed project (`nixos` and `darwin`).

If so, a new context is produced: `{ HM-OS-HOST }` that captures the previous arguments and serves to signal that home-manager is being used.

The [`hm-dependencies`](https://github.com/vic/den/blob/main/modules/aspects/provides/home-manager/hm-dependencies.nix) system does the following steps:

- Obtains _owned_-configurations and _static_-includes from `den.default`.

- Obtains _owned_-configurations and _static_-includes from `userAspect`.

- Obtains the result of applying `hostAspect` to the context `{ OS, user, host }`. This is the oportunity of a Host aspect to provide **parametric** `homeManager`-class configuration to its users.

- Obtains the result of applying `userAspect` to the context `{ HM, user, host }`. This is the oportunity of a User aspect to provide **parametric** `homeManager`-class configuration.

The `homeManager` modules from these transitive dependencies conform the User's home-manager module.