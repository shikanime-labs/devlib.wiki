<!-- owner: Automata | zone: technical | purpose: summary of devlib's own maintenance pipeline -->
# Maintenance

Canonical page:
[docs/maintenance.md](https://github.com/shikanime-labs/devlib/blob/main/docs/maintenance.md)
— the in-repo doc carries the Renovate config shape, the formatting gates,
and the branch protection detail.

Shape in one line: Renovate drives flake-input updates from the live config
(no `postUpgradeTasks` block since #470), formatting is enforced by
devlib-wired treefmt and git-hooks locally, commit messages by the `gitlint`
hook from `pkgs/gitlint-shikanime`, and `nix flake check` in CI, and
bot-authored PRs are led by the reviewer per AGENTS.md.
