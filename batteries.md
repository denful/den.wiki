# Included and Replaceable Batteries

Den includes several opt-in [`batteries`](https://github.com/vic/den/blob/main/modules/aspects/provides), which are generic aspects that serve as both examples and integrations:

| Battery | Description | Working Example |
|---------|-------------|----------------|
| `home-manager` | Integrates Home-Manager into hosts | [home-managed.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/home-managed.nix) |
| `unfree` | Enables unfree packages by name | [unfree.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/unfree.nix) |
| `import-tree` | Imports trees of Nix files (useful for migration) | [import-tree.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/import-tree.nix) |
| `define-user` | Defines a user at OS and HM levels | [define-user.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/define-user.nix) |
| `primary-user` | Makes a user an administrator | [primary-user.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/primary-user.nix) |
| `user-shell` | Sets a user's default shell | [user-shell.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/user-shell.nix) |
| `inputs'` | Access to flake-parts' per-system-selected inputs | [special-args.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/special-args.nix) |
| `self'` | Access to flake-parts' per-system-selected self | [special-args.nix](https://github.com/vic/den/blob/main/templates/examples/modules/_example/ci/special-args.nix) |

All batteries are [CI tested](https://github.com/vic/den/tree/main/templates/examples/modules/_example/ci).

Other, more powerful batteries are available via [`denful`](https://github.com/vic/denful).