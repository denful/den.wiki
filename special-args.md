# Context data instead of specialArgs

Since parametric (functions) aspects can take Host/User/Home data via their context (arguments). There's no need for using things like `specialArgs` in configurations.

```nix
{ user, host }: {
  nixos = ...; # use host data
  homeManager = ...; # use user data
}
```

However, at times you might have no option, for example if you want an standalone-HM to have access to `osConfig` of a particular host, you can [achieve it](https://github.com/vic/den/discussions/32) by specifying a custom `initialize` attribute on the `home` object. Be warned that using `specialArgs` is an anti-pattern in Dendritic and should be avoided unless absolutely necessary.

