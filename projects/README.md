# Projects

Each project lives in its own folder, `projects/<name>/`, with its own `Cargo.toml` and `Cargo.lock`.

- A project is imported with its Git history, through one pull request that is merged by rebase so the history stays.
- All other pull requests are squash merged.
- Add the project's owner to `.github/CODEOWNERS` in the import pull request.
- Checks run only for the project folders a pull request changes.
