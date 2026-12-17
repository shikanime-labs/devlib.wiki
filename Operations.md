<!-- owner: Automata | zone: technical | purpose: devlib usage: shell composition, generator options, and repo conventions -->
# Devlib — Operations

## Compose a Shell

Import profiles into a devenv shell from a consumer flake:

```nix
devenv.shells.default.imports = [
  inputs.devlib.devenvModules.git
  inputs.devlib.devenvModules.nix
  inputs.devlib.devenvModules.shell
];
```

Enter with `nix develop` or `direnv allow`. The repo ships an `.envrc`.

## Generators

Most profiles import a shared base that enables formatting, Git hooks, and the
generator integrations: `air`, `buf`, `ghstack`, `gitignore`, `sops`. The `git`
profile adds the `gitlint` commit hook, whose rules come from
`pkgs/gitlint-shikanime`.

GitHub workflows are hand-authored in `.github/workflows/`; devlib ships no
workflow generator and no install task for them.

The `skaffold` devenv profile provides `skaffold` plus `fluxcd`, with local and
remote cache directories under `DEVENV_STATE`.

## Flake Module

Add `inputs.devlib.flakeModule` to imports, then configure the `devlib`
options to select the source shell and route formatting and Git hooks settings
into top-level `treefmt` and `pre-commit` outputs.

## Repo Conventions

- Commit: plain-text capitalized title, no conventional-commit prefix
- Nix: use dotted assignment for a single leaf under a shared parent key.
  Use a record literal once two or more keys share the parent. Sort the keys.
- Markdown: wrap at 80 columns. Run `nix fmt` before shipping.
- Validate with `nix flake check`.
