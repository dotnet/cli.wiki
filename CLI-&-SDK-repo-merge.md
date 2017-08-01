# Goals

- CLI and SDK source code are in the same repo
  - POR is that the merged repo be the `sdk` repo, but it could also be `cli`, or possibly something else
- Merge master (2.1) branches into the same repo
  - Going forward, the same branches should be used for development and there shouldn't be any integration between CLI & SDK
  - Servicing branches (2.0 and prior) will not be merged
  - We can also consider merging servicing branches into one repo, but that adds risk to being able to service
- Build
  - Initially, code from SDK and CLI will live in separate top-level folders of the merged repo and will maintain their separate build systems
  - Top level build script will build the SDK and then the CLI repo
  - CLI should be updated to pick up locally built version of the SDK instead of obtaining it via NuGet package
  - Merge stage 0 for SDK and CLI (don't download twice)
  - Future (possibly near future): merge build systems
- Setup CI (Jenkins) and build definitions (TFS) for merged repo
  - SDK build definitions will no longer be needed, as they only serve to produce artifacts consumed by the CLI
- Open issues from old repo should be moved to the new one
- Integration instructions


# Merged repo name

- Merge CLI into SDK
- CLI repo will still exist for servicing
- Issues from CLI will be moved to the SDK repo (ie via GitHub issue mover).  So there won't be broken links, but there will be links to closed issues that have a link in the last comment to the migrated issue in the SDK
- Eventually, a separate "integration" repo (e.g. sdksetup) will be used to assemble the .NET Core SDK
  - Having the integration repo be dotnet/sdk would mean replacing one repo with another one, which would be problematic for existing links, servicing out of the old repo, etc.