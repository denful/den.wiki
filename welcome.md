# Welcome to Den

Den is part of [vic's dendritic libs](https://vic.github.io/dendrix/Dendritic-Ecosystem.html#vics-dendritic-libraries). Its goal is to enable you to create powerful Dendritic Nix modules that are composable and reusable in your own infrastructure and by other people.

Den focuses on declaring Dendritic Nix configurations. This typically involves NixOS, nix-Darwin, and Home-Manager setups, but Den is not limited to any particular Nix configuration `class`.

Den is powered by the [`flake-aspects`](https://github.com/vic/flake-aspects) library, extending it with a dependency system for host/user configurations and providing helpers for context-aware, parametric aspects.

Den includes a small set of batteries that serve as generic aspect examples and as opt-in integrations for tools like Home-Manager or to aid migration from non-dendritic setups.

## Quick Links

- [Getting Started](start.md) - Initialize your first Den project
- [Batteries Included](batteries.md) - Built-in reusable aspects
- [All CI Tests](https://github.com/vic/den/tree/main/templates/examples/modules/_example/ci) - Working examples for every feature

## Feature Overview

| Feature | Description | Example |
|---------|-------------|---------|
| Declarative hosts/homes | Simple one-liner syntax | [hosts.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/hosts.nix) |
| Aspect-oriented configs | Compose configurations via aspects | [aspects.md](aspects.md) |
| Parametric aspects | Context-aware dynamic configuration | [parametric-with-owned.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/parametric-with-owned.nix) |
| Home-Manager integration | Seamless HM integration | [home-managed.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/home-managed.nix) |
| Bidirectional deps | Hosts configure users and vice versa | [bidirectional.md](bidirectional.md) |
| Namespaces | Share aspects across flakes | [namespace.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/namespace.nix) |
| WSL support | Windows Subsystem for Linux | [enable-wsl-host.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/enable-wsl-host.nix) |


