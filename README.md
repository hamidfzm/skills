# skills

Agent skills, packaged as a plugin marketplace.

## Install

```
/plugin marketplace add hamidfzm/skills
/plugin install trust-issues@hamidfzm
```

Each skill is a plain `SKILL.md` in the open Agent Skills format, so for other agents you can copy `plugins/<name>/skills/<name>/` into that agent's skills folder.

## Skills

| Skill | What it does |
|---|---|
| [trust-issues](plugins/trust-issues/skills/trust-issues/SKILL.md) | Nothing is done until it is proven. Name the receipt before building, use the work like its user, have a fresh reader grade it, stop at one-way doors, and turn every repeated mistake into a check the machine enforces. |

Background for trust-issues: [the blog post it is based on](https://blog.hamidfzm.com/2026/12/09/AI-Verification-Rules.html) (Persian).

## Releases

Each plugin is released on its own, tagged `<name>--v<version>`. Bumping `version` in a plugin's `plugin.json` and merging releases it. PR titles follow [Conventional Commits](https://www.conventionalcommits.org/) and become the squash commit.

## License

[MIT](LICENSE)
