<!-- owner: Automata | zone: technical | purpose: devlib module layout and flake export surface -->
# Devlib — Architecture

Single-flake Nix repository. `flake.nix` wires devenv, flake-parts, and
git-hooks inputs and exports everything through `modules/`.

## Exports

- `devenvModule` — enables all integrated generators, including gitignore
  and sops
- `devenvModules.<name>` — composable devenv profiles: `docker`, `elixir`,
  `git`, `go`, `javascript`, `nix`, `ocaml`, `opentofu`, `python`, `rust`,
  `skaffold`, `shell` and `texlive`
- `homeModule` / `homeModules.<name>` — Home Manager modules for tooling and
  shell config, including `yaml` (formatting tools)
- `flakeModule` — flake-parts module routing `treefmt` and `pre-commit` from a
  chosen `devenv.shell`

## Layout

- `modules/devenv/profiles/` — one module per devenv profile; `base.nix`
  carries the shared formatting, hooks and generator wiring every profile
  imports, and `git.nix` wires the `gitlint` commit hook to the rules in
  `pkgs/gitlint-shikanime`
- `modules/devenv/integrations/` — generators plugged into devenv:
  `gitignore`, `sops`, plus tool integrations (`air`, `buf`, `ghstack`)
- `modules/home/` — Home Manager modules: `base`, `nix`, `shell`, `vcs`,
  `unix`, `k8s`, `docker`, `go`, `javascript`, `python`, `rust`, `elixir`,
  `typst`, `default`, the aggregator
- `modules/flake/default.nix` — the flake-parts `flakeModule`
