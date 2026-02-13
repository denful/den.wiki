# Getting Started

The quickest way to get started is by using our [`default`](https://github.com/vic/den/tree/main/templates/default) template.


```console
mkdir my-den && cd my-den
nix flake init -t github:vic/den
nix flake update den
```

After initializing it, edit the annotated [`modules/den.nix`](https://github.com/vic/den/blob/main/templates/default/modules/den.nix) file. We have made the `den.nix` file self-explanatory and interesting. You can also read about Den basics or other advanced topics.

Your new `den` includes a runnable virtual machine, so you can edit the configuration and run the VM to test if things work, instead of having to reboot constantly.

Run the vm with:

```console
nix run .#vm
```

It also includes a GitHub action. We will soon provide an easy way to integrate scheduled updates using your own cachix cache. This way you won't need to re-build locally things that can be built on your CI.

## Available Templates

| Template | Description |
|----------|-------------|
| `default` | Batteries included, recommended for most users |
| `minimal` | Minimalistic setup with just the essentials |
| `examples` | API examples and CI tests for all features |
| `noflake` | Usage without Nix flakes nor flake-parts and nix-maid in place of home-manager |

## Next Steps

1. Read [Declarative Systems](declarative.md) to understand host/user declarations
2. Explore [Aspects](aspects.md) to learn about configuration composition
3. Check the [Batteries](batteries.md) for built-in features
4. See our [Migration](migration.md) guide to [slowly](https://github.com/vic/den/discussions/151#discussioncomment-15797741) adopt into existing flakes.
5. Take a look at [Debugging Tips](debugging.md)
6. [Reach](https://github.com/vic/den/discussions/116) other people using Den. [GH discussions](https://github.com/vic/den/discussions), [Zulip chat](https://oeiuwq.zulipchat.com/#narrow/channel/548534-den), [Matrix channel](https://matrix.to/#/#den-lib:matrix.org)

