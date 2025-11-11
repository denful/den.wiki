# One Aspect to [define](modules/aspects/definition.nix) them all, and in [`dependencies.nix`](modules/aspects/dependencies.nix) bind them!

Den uses the `den.default` aspect as a backbone for providing **shared** values, since **each** Host / User/ Home automatically includes it.

## Global settings

You can use it to define things that will never change.

```nix
den.default.nixos.system.stateVersion = "25.11";
den.default.darwin.system.stateVersion = 6;
den.default.homeManager.programs.vim.enable = true;
```

## Default dependencies

`den.default` also serves as the main router for context-aware aspects, but we will explore this topic in later sections.


## `default.includes`

As with any aspect you can also make _default_ depend on other aspects, making them be included in all Homes/Users/Homes. This topic is also explored incrementally on next sections.

You can also make any aspect to include `den.default`, just make sure you avoid recursions.