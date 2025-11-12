# Included and replaceable Batteries

Den includes several opt-in [`batteries`](modules/aspects/provided). Generic aspects that serve both as examples and integrations like:

- `home-manager` - Integrates Home-Manager into `host`s.
- `unfree` - Enable unfree packages by name.
- `import-tree` - Import trees of nix files, particularly useful for loading non-dendritic modules and aid in migration.
- `define-user` - Defines a user at OS and HM levels.
- `primary-user` - Make a user admin.
- `user-shell` - Set a user default shell.

All of them are currently being [CI tested](templates/examples/modules/_example/ci) and you can look at examples of their use.

Other, more powerful batteries are available via [`denful`](https://github.com/vic/denful).