# Different input channels per system

At times you need to restric certain hosts to specific nixpkgs channels, for example a WSL system might want to use `stable` channel for Nixpkgs, Home-Manager and NixOS-WSL. 

Once again it is possible by using `instantiate` attribute. See examples [here](templates/examples/modules/_example/hosts.nix#L21).