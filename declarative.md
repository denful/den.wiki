# Declarative systems

The first step for using Den is to declare the hosts/homes that exist on your infra.

This is intentionally done via a concise syntax that for the most common use is a one-liner. Usage is up to you, some people prefer having a single `hosts.nix` file and one line per host. Urgently decomissioning a host takes a single one-line change in your repo.

## Hosts and Users

In our next example `my-laptop` is the name of the host and `vic` the name of a user.

```nix
den.hosts.x86_64-linux.my-laptop.users.vic = { };
```

You can however, also nest several hosts per platform or create several users on a single host.

You can change whatever attribute of them that you want. See the [schema](modules/_types.nix) for reference.

If you do expand the attribute set, we recommend having a single module per host definition.

```nix
den.hosts.x86_64-linux = {
  my-laptop = {
    hostName = "yavanna"; # default was my-laptop
    description = "lover of all things that grow on earth";
    class = "nixos"; # default is guessed from platform
    aspect = "workstation"; # default was my-laptop
    users = {
      vic = {
        description = "Victor Borja";
        userName = "vborja"; # default was vic 
        aspect = "oeiuwq"; # default was vic
        class = "homeManager"; # default is homeManager
      };
    };
  };
};
```

## Standalone Home-Manager

Similarly, Homes declaration is simple.

```nix
den.homes.aarch64-darwin.vic = { };
```

## Hosts, Users and Homes are `freeform` types.

You can add custom arbitrary attributes to your Host/User/Home attribute-sets. This is very handy for adding metadata, that can be used later by aspects for configuration.

For example, our [`primary-user.nix`](modules/aspects/provides/primary-user.nix) aspect, can set `wsl.defaultUser` if it finds that its `{ host }` has an `wsl` attribute.

Host/User/Home are also submodules, you can go beyond freeform types and add new options that will be type-checked by the Nix module evaluation.

## Next Step

After you have some system definitions, you can attach configurations via aspects.