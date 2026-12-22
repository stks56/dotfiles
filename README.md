# dotfiles

# usage

## elmin(wslnix)

1. clone this

```sh
git clone https://github.com/stks56/dotfiles.git && cd dotfiles
```

2. run
```sh
nix run home-manager/master -- switch --flake .#elmin
```

3. everytime
```sh
home-manager switch --flake .#elmin
```

## unizm(darwin)

1. install home-manager

```sh
sh <(curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install)u
```

2. clone this

```sh
git clone https://github.com/stks56/dotfiles.git && cd dotfiles
```

3. run
```sh
nix run home-manager/master -- switch --flake .#unizm --impure
```

usually...

```sh
home-manager switch --flake .#unizm --impure
```

## binary cache (all hosts)

Fetch prebuilt [llm-agents.nix](https://github.com/numtide/llm-agents.nix) packages (codex, codex-acp, omp, ...) instead of building them from source.
`nixConfig` in `flake.nix` is ignored by nix-daemon unless you are a trusted user, so add the cache to the system config once per host after installing nix.

```sh
sudo tee -a /etc/nix/nix.conf <<'EOF'
extra-substituters = https://cache.numtide.com
extra-trusted-public-keys = niks3.numtide.com-1:DTx8wZduET09hRmMtKdQDxNNthLQETkc/yaX7M4qK0g=
EOF
```

restart nix-daemon

```sh
# darwin
sudo launchctl kickstart -k system/org.nixos.nix-daemon
# linux
sudo systemctl restart nix-daemon
```

On NixOS, set the same values in `nix.settings` of the system configuration instead.

