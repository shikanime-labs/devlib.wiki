<!-- owner: Automata | zone: technical | purpose: devlib module layout and flake export surface -->
# Devlib — Architecture

Single-flake Nix repository. `flake.nix` wires devenv, flake-parts, and
git-hooks inputs and exports everything through `modules/`.

## Exports

- `devenvModule` — enables all integrated generators, including gitignore,
  GitHub workflows, and sops
- `devenvModules.<name>` — composable devenv profiles: `docker`, `elixir`,
  `git`, `go`, `javascript`, `nix`, `ocaml`, `opentofu`, `python`, `rust`,
  `shell`, `texlive`, `yaml`, plus preconfigured shells `shikanime` and
  `shikanime-studio`
- `homeModule` / `homeModules.<name>` — Home Manager modules for tooling and
  shell config
- `flakeModule` — flake-parts module routing `treefmt` and `pre-commit` from a
  chosen `devenv.shell`

## Layout

- `modules/home/` — Home Manager modules: `base`, `nix`, `shell`, `vcs`,
  `unix`, `k8s`, `docker`, `go`, `javascript`, `python`, `rust`, `elixir`,
  `typst`, `default`, the aggregator
- `modules/flake/default.nix` — the flake-parts `flakeModule`
