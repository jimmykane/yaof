# YAOF maintainer instructions

The active reference starts at README.md, BOOTSTRAP.md, docs/quickstart.md, docs/installation.md, docs/workflows.md and the independent roles linked from the README. Keep it generic, short and portable. The historical design is indexed in docs/legacy.md. Its manager, policies, workflow rules, bindings and profile are educational only; do not load them into active bots. Do not include consumer identities, private evidence, credentials, or executable runtime helpers.

Use native Orca and project-authorized GitHub tools. The consumer controls permissions, signing, review identities, and deployment/release authority. Never grant operating authority in an example. Use a short synthetic case for each changed role and check Markdown links and `git diff --check` before publishing. Sign every new commit and verify its signature and reviewed tree. Verify any authorized publication. Keep private data outside the checkout.
