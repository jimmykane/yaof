# Contributing

Keep active instructions short and independent. A change should address a demonstrated need. Use a fictional case to check the changed behavior and document the expected outcome. Verify links, `git diff --check`, and the configured commit signature before publishing.

Do not create a new worker, state machine, polling loop, or workflow for a problem that the existing GitHub or Orca feature handles. Historical design materials remain available as reference only.

## Releases

Use manual semantic versioning. Choose a patch version for compatible corrections and clarifications and a minor version for new role or workflow capabilities. During 0.x, changes to workflow contracts can use a minor version. After 1.0, incompatible changes require a major version.

Update the changelog for the selected version. Obtain the owner's explicit review and publication decision, then sign an annotated Git tag on the reviewed main commit and publish the corresponding GitHub release. Verify the tag, its signature, the source revision and release notes.
