# Aspect-oriented configurations

Den [creates an aspect](modules/aspects/definition.nix) for each Host/User/Home that you previously defined. The aspect can be used via its aspect name `den.aspects.<name>`.

For our previous example, the User vic has an aspect `den.aspects.vic`. If desired, it is possible for many hosts, users or homes to share the same aspect name. For example, you can have the same `vic` aspect in a NixOS-Home-managed instance and as a standalone-Home-manager in Darwin.

Any file inside `modules/` can contribute to any aspect. Because of this we say that in a Dendritic setup, features are [**incremental**](https://vic.github.io/dendrix/Dendritic.html#incremental-features)

## Aspect structure

Aspects come from the [`flake-aspects`](https://github.com/vic/flake-aspects) library, so you might want to read its documentation to learn more about them. We will also provide more information about how Den takes advantage of `flake-aspects` features in later sections.

For now, it is enough to mention that aspects have three fundamental kinds of attributes.

### Owned Nix configuration modules

_Owned_ modules are those assigned directly into an aspect. Each under the name of a different Nix configuration **class**.

```nix
den.aspects.my-laptop = {
  nixos = { pkgs, ... }: {
    # Anything that is possible in any NixOS module.
    environment.systemPackages = [ pkgs.hello ];
  };
  darwin = { 
    # same for nix-darwin options.
  };
  nixvim = { };
  # or any other possible nix class.
};
```

### Provides

The `provides` attibute is a way to allow aspects to form a nested tree structure. This is the recommended way to organize your related aspects. You decide how to organize them.

`flake-aspects` defines `_` as an alias for `provides` and you will likely find many examples using `._.` faces.

```nix
den.aspects.gaming = {
  description = "Games";
  nixos = { };
  provides = {
    emulation = {
      description = "Old is still good";
      nixos = { };
    };
  };
};
```


### Includes

The `includes` attribute is how `flake-aspects` lets you define a dependency graph between aspects.

```nix
den.aspects.vic = {
  homeManager = { };
  includes = [ den.aspects.gaming._.emulation ];
};
```

When the `vic.homeManager` module is retrieved, all `homeManager` modules from its transitive dependencies (`includes`) will be also imported in a single module.