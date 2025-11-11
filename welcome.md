# Welcome to Den

Den is part of [vic's dendritic libs](https://vic.github.io/dendrix/Dendritic-Ecosystem.html#vics-dendritic-libraries). Its goal is to enable you to create powerful Dendritic Nix modules that are composable and re-usable in your own infra and by other people.

Den is focused on declaration of Dendritic Nix configurations. This normally means NixOS / nix-Darwin / Home-Manager setups. But Den is not limited to them nor any particular Nix configuration `class`.

Den is powered by the [`flake-aspects`](https://github.com/vic/flake-aspects) library. Den extends it by providing a dependency system suited for host/user configurations and provides helpers for context-aware parametric aspects.

Den includes an small set of batteries that serve as generic aspect examples and as opt-in for integrations like Home-Manager or helpers to aid migration from non-dendritic setups.


