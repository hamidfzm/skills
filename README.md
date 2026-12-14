# skills

Agent skills, packaged as a plugin marketplace.

## Install

Installed `trust-issues@hamidfzm` before? Remove it and the old marketplace first, then run the two commands below: `/plugin uninstall trust-issues@hamidfzm` and `/plugin marketplace remove hamidfzm`.

```
/plugin marketplace add hamidfzm/skills
/plugin install hamidfzm@skills
```

That installs every skill below. Run one by name (`/trust-issues`) or with the plugin prefix (`/hamidfzm:trust-issues`); the agent also loads each skill on its own when its description matches the task.

Each skill is a plain `SKILL.md` in the open Agent Skills format, so for other agents you can copy `plugins/hamidfzm/skills/<name>/` into that agent's skills folder.

## Skills

| Skill | What it does |
|---|---|
| [trust-issues](plugins/hamidfzm/skills/trust-issues/SKILL.md) | Nothing is done until it is proven. Name the receipt before building, use the work like its user, have a fresh reader grade it, stop at one-way doors, and turn every repeated mistake into a check the machine enforces. |

Background for trust-issues: [the blog post it is based on](https://blog.hamidfzm.com/2026/12/09/AI-Verification-Rules.html) (Persian).

## Releases

Releases are tagged `hamidfzm--v<version>`. Bumping `version` in `plugins/hamidfzm/.claude-plugin/plugin.json` and merging releases it. PR titles follow [Conventional Commits](https://www.conventionalcommits.org/) and become the squash commit.

## License

[MIT](LICENSE)
