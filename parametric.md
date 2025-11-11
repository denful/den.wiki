# Parametric aspects. _Functions_ into aspects.

The second type are **functions** that return an aspect. Very much akin to a Nix `module` also being a function-to-module.

This where Den configurations start becoming truly generic and re-usable.

Functional (**parametric**) aspects can be defined as let-bindings for short one-shot usage or be part of an `<aspect>.provides` attribute-set.

Here's a simplified version of our [user-shell](modules/aspects/provides/user-shell.nix) included battery:

```nix
den.aspects.utils.provides.myShell = shell: {
  nixos.programs.${shell}.enable = true;
  homeManager.programs.${shell}.enable = true;
};

den.aspects.vic.includes = [
  (den.aspects.utils._.myShell "fish")
];
```

We will continue exploring more advanced parametric, functional aspects in next sections.