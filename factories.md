# Custom factories for any Nix class

Den natively support `nixos`, `darwin`, `nixos` configurations. But any `host` can use a custom `instantiate` function to [build](modules/config.nix) their configuration. It is also possible to customize the `intoAttr` attribute to specify where the configuration should be placed.