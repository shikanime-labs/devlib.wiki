<!-- owner: Automata | zone: technical | purpose: devlib usage: shell composition, generator tasks, and repo conventions -->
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

Most profiles import a shared base enabling formatting, Git hooks, and
generators. Example: enable GitHub workflow generation under a shell:

```nix
github = {
  enable = true;
  workflows = {
    integration.enable = true;
    release.enable = true;
    skaffold.enable = true;
  };
};
```

Then write the generated YAML:

```bash
devenv tasks run devlib:github:workflows:install
```

The generated Skaffold workflow is callable (`workflow_call`) and manually
dispatchable (`workflow_dispatch`); both accept a `push` boolean and an
`otel-endpoint` string input for OTLP tracing, and the call path requires the
`OPERATOR_PRIVATE_KEY` secret. Its Build & Render job is guarded on the presence
of a `skaffold.yaml` in the consuming repo. The `skaffold` devenv profile enables
this workflow and provides `skaffold` plus `fluxcd`, with local and remote cache
directories under `DEVENV_STATE`.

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
