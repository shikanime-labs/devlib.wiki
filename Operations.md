<!-- owner: Automata | zone: technical | purpose: devlib usage: shell composition, generator tasks, and repo conventions -->

# Devlib — Operations

## Compose a shell

Import profiles into a devenv shell from a consumer flake:

```nix
devenv.shells.default.imports = [
  inputs.devlib.devenvModules.git
  inputs.devlib.devenvModules.nix
  inputs.devlib.devenvModules.shell
];
```

Enter with `nix develop` or `direnv allow` (the repo ships `.envrc`).

## Generators

Most profiles import a shared base enabling formatting, Git hooks, and
generators. Example: enable GitHub workflow generation under a shell:

```nix
github = {
  enable = true;
  workflows = {
    commands.enable = true;
    cleanup.enable = true;
    integration.enable = true;
    release.enable = true;
  };
};
```

Then write the generated YAML:

```bash
devenv tasks run devlib:github:workflows:install
```

## flakeModule

Add `inputs.devlib.flakeModule` to imports, then configure the `devlib`
options to select the source shell and route formatting and Git hooks settings
into top-level `treefmt` and `pre-commit` outputs.

## Repo conventions

- Commit: plain-text capitalized title, no conventional-commit prefix
- Nix: dotted assignment for a single leaf under a shared parent key; record
  literal once two or more keys share the parent, keys sorted
- Markdown wrapped at 80 columns; run `nix fmt` before shipping
- Validate with `nix flake check`
