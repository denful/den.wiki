# Custom Factories for Any Nix Class

Den natively supports `nixos`, `darwin`, and `homeManager` configurations. However, any `host` can use a custom `instantiate` function to [build](https://github.com/vic/den/blob/main/modules/config.nix) its configuration. It is also possible to customize the `intoAttr` attribute to specify where the configuration should be placed.

> **Working Example:** See [hosts.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/hosts.nix) where `adelie` uses a custom `intoAttr` of `wslConfigurations`.