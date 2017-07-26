# Goals

- CLI and SDK source code are in the same repo
  - TBD whether that repo is named `sdk`, `cli`, or possibly something else
- Going forward, the same branches should be used for development and there shouldn't be any integration between CLI & SDK
  - Initially, code from SDK and CLI will live in separate top-level folders of the merged repo and will maintain their separate build systems
- CI, Build, integrations, etc should work with merged repos
- Open issues should be merged

# Choose repo names

# Merge code

- Merge each branch that we want to keep
- Or just merge master, and keep 2.0 and previous releases in separate, unrelated branches (ie release/cli/2.0.0 and release/sdk/2.0.0), and have integrations/dependencies between them via NuGet, etc