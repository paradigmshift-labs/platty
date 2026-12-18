# Platty Search

This plugin contains one English skill: `platty-search`, with nine reference
files. It investigates screens, APIs, services, SQL, data definitions, batch
source, and change impact through a configured Platty MCP connection:
**`platty`** for `yugabyted-ui` or **`platty-yba`** for YugabyteDB Anywhere
(`YBA PoC`). It checks that the project matches the connection's notes before
retrieving project content. Design drafts require an explicit request.

Follow the [installation guide](../../GETTING_STARTED.md) or the
[HTML manual](../../guide/en/platty-demo.html). MCP authentication is separate
from plugin installation. No access token or automatic updater is included.

In Codex, select the `platty-search` skill or use:

```text
$platty:platty-search Which API does the Slow Queries screen call, and which database views does the backend query? Use only platty, answer in English, and cite the source.
```

In Claude Code, use `/platty:platty-search` with the same question.

- [Skill instructions](skills/platty-search/SKILL.md)
- [Platty project reference: yugabyted-ui](skills/platty-search/references/project-notes.md)
- [Platty project reference: YugabyteDB Anywhere](skills/platty-search/references/project-notes-yba.md)

The nine reference documents support this one skill; they are not separate skills.
