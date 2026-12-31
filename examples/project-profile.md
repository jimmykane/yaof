# YAOF project profile template

Copy this Markdown template into your own private configuration and fill it in for one project. Use a separate profile or an explicitly verified scope mapping for every other project. The template describes desired setup; permissions come from the owner, native Orca access controls and project rules.

## Project

| Setting | Owner-approved value |
|---|---|
| Repository and immutable repository ID | `PROJECT_REPOSITORY`, `REPOSITORY_ID` |
| Eligible feature target branches | `APPROVED_BASES` |
| Trusted project instructions and revision | `TRUSTED_INSTRUCTIONS` |
| Required CI, signatures and merge requirements | `PROJECT_RULES` |
| Owner decision destination | `PRIVATE_OWNER_DESTINATION` |
| Acceptance criteria source and approved test environment | `CRITERIA_AND_TEST_ENVIRONMENT` |
| Authorized monitoring sources and time windows | `MONITORING_SCOPE` |
| Release eligibility, note style and registry requirements | `RELEASE_RULES` |

Use trusted references to the project's existing rules and configuration. Store credentials in the native approved credential mechanism. Keep actual customer data, incident evidence and endpoint credentials outside this profile.

## Bot record

Repeat this record for each selected [independent bot](../README.md#choose-your-bots).

- Role and exact source file from YAOF — `ROLE_FILE`
- Approved YAOF revision — `YAOF_COMMIT`
- Native bot identity, host and agent — `BOT_ID`, `HOST`, `AGENT`
- Reviewed installed instruction text or private snapshot reference — `APPROVED_INSTRUCTIONS`
- Approved local customization and its rationale, if any — `CUSTOMIZATIONS`
- Target repository ID and eligible bases — `BOT_REPOSITORY_SCOPE`
- Connection status and authorized publishing identity, if enabled — disconnected, `PUBLISHING_IDENTITY`
- Native event filters or schedule — disabled
- Permitted external effects and destination — none until approved
- Private result destination — `PRIVATE_RESULT_DESTINATION`
- Setup verification and latest exercised case — pending
- Previous instruction revision and configuration snapshot for rollback — `ROLLBACK_REFERENCE`

## Use the profile

Give each manual request or native event binding the trusted private profile reference for the intended project and role. Verify the repository, role, current revision and applicable permission before an effect. Keep the versioned shared role instructions in their bot's `SOUL.md`. Record a new approved instruction snapshot when adopting an update.

For example, the fictional Lantern project enables only its independent reviewer. Its first exercise uses synthetic inputs with project connectors disabled. A later owner-approved GitHub review capability would need a verified repository, eligible base, approved publishing identity and exact permitted effect.
