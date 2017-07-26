# Goals

- CLI and SDK source code are in the same repo
  - TBD whether that repo is named `sdk`, `cli`, or possibly something else
- Going forward, the same branches should be used for development and there shouldn't be any integration between CLI & SDK
  - Initially, code from SDK and CLI will live in separate top-level folders of the merged repo and will maintain their separate build systems
- CI, Build, integrations, etc should work with merged repos
- Open issues should be merged

# Merged repo name

- Merge CLI into SDK
- CLI repo will still exist for servicing
- Issues from CLI will be moved to the SDK repo (ie via GitHub issue mover).  So there won't be broken links, but there will be links to closed issues that have a link in the last comment to the migrated issue in the SDK
- Eventually, a separate "integration" repo (e.g. sdksetup) will be used to assemble the .NET Core SDK
  - Having the integration repo be dotnet/sdk would mean replacing one repo with another one, which would be problematic for existing links, servicing out of the old repo, etc.

# Servicing branches

- (?) Don't merge servicing branches, continue to service 1.x and 2.0 out of separate repos
- Or, we can consider merging servicing branches into one repo, but that adds risk to being able to service