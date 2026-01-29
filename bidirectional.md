# Bidirectional Dependencies

Den's [dependency](dependencies.md) system allows you to have Hosts that provide configuration to all their users and users that provide configuration to the hosts they live on.

> **Working Examples:**
> - [host-configures-users.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/host-configures-users.nix) - Hosts providing config to users
> - [user-configures-hosts.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/user-configures-hosts.nix) - Users providing config to hosts
> - [one-os-package-per-user.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/one-os-package-per-user.nix) - Per-user OS packages
> - [host-user-conditional-hm.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/host-user-conditional-hm.nix) - Conditional HM config
> - [user-host-conditional-os.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/user-host-conditional-os.nix) - Conditional OS config