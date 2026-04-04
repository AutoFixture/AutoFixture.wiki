# About

This guide documents some internal project processes, so they are shared across all the AutoFixture project members.

# Version update

Currently the repository state is used to calculate the current product version. Later during the build this version is applied to all the projects (e.g. `AssemblyInfo` files are patched), so the produced artifacts are of the resolved version. This means that manual version update is not required.

The version calculation logic is based on last tag and number of commits since last tag. If number of commits is zero (meaning that current commit is tagged), only tag information is used. Only SemVer tags participate in version calculation. A SemVer tag has the following format: `v[Major][Minor][Revision][Optional pre-release suffix]` (e.g. `v3.50.2`, `v4.0.0-beta1`, `v4.0.0-rc2`). All other tags are ignored by the version calculation logic.

__Warning!__ In order to not break the version resolution logic, it's recommended to not create non-SemVer tags which might be mistakenly matched as SemVer ones. Therefore, avoid creation of tags starting with `v` character. If it appeared that non-SemVer tag is required, validate that version calculation logic is still not broken.

When you create a pre-release tag, _always_ end it with a number (__valid__: `v4.0.0-beta1`, invalid: `v4.0.0-beta`).

# Release process

Deployment of new versions was automated and happens automatically as soon as a new tag was pushed. It's possible to create a tag using the GitHub UI, therefore the following steps are suggested:

1. Review all the changes since the last SemVer tag and evaluate the next version in accordance with [SemVer 2.0.0](http://semver.org/spec/v2.0.0.html).
2. [Draft a new release](https://github.com/AutoFixture/AutoFixture/releases/new) using GitHub UI:
    1. fill the "Tag version" field with a new SemVer tag describing a new version. Example: `v3.53.1`;
    1. pick up the branch or commit that should be tagged. Usually, that is the `master` branch;
    1. fill the title with `Version VERSION`, where `VERSION` is a new version without the `v` prefix (example: `Version 3.53.1`);
    1. describe changes in the body;
    1. set the "pre-release" mark if new tag contains a pre-release suffix (e.g. `-beta1`).

3. Press the "Publish Release" button.
4. Wait for the CI build to finish. Ensure that build finished successfully, so everything was pushed.
5. [Verify](https://www.nuget.org/profiles/AutoFixture) that new packages were pushed to NuGet.
6. Make a tweet about new release on our [Twitter account](https://twitter.com/autofixture).

----
Internally, when you push a SemVer tag, the sequence is following:

- Tag is pushed.
- AppVeyor starts a new build with a `tag` trigger.
- Version calculation logic pick up that tag and use it to calculate the current version.
- The `PublishNuGetPublic` FAKE target is activated and it pushes all the necessary artifacts to the public NuGet feed.

# Pull Request review

Pull Requests are reviewed by the @AutoFixture/core team members.

Pull Request may be merged __only if__:
- It is approved. To consider PR approved it should either:
    - has at least 2 approvals from the core team members;
    - has a single approval from any core team member and at least a week of lifetime.
- It doesn't have pending reviews.

This approach should allow all core team members to be aware of a PR and put their opinions before it's merged. On other hand, if most of the maintainers are busy, project will be alive if at least a single maintainer is active.

# Monorepo approach

Mono repository approach brings both advantages and drawbacks.

Pros:
- easier to maintain and track dependencies
- easier release management
- easier to verify that changes are non-breaking, as we run all the tests on build

Cons:
- noisy releases when we publish versions without changes due to the edits in other projects
- if repository is not in a releasable state (e.g. we work on `vNext`), we cannot release quick fixes to libraries
- not all the project are following mono-repo design, so it brings confusion to the overall picture

Therefore, our choice is basically a trade-off and is primarily driven by the preferences and agreements between the active maintainers.

Current choice is that we keep all the core product and actively maintained components in the main AutoFixture repo for convenience. By having the project in the main repository we implicitly commit to the higher level of support and compatibility, as we test the whole setup on each build.

We however could have projects in the standalone repos:
- old decommissioned project we don't actively support anymore
- new non-stable or experimental integration. Those could be later migrated into main repo
- projects which require special versioning due to the nature of their dependencies
    An example could be a glue library for Entity Framework, ASP.NET Core, Microsoft Logging.
    Those projects are deeply tied to the dependency version which is updated frequently, so it makes sense
    to keep them in a separate repo and e.g. have versioning aligned with .NET version (like [Z.EntityFramework.Extensions.EFCore](https://www.nuget.org/packages/Z.EntityFramework.Extensions.EFCore)).

There is no strict policy around it, rather it shall be a pragmatic choice which makes sense.