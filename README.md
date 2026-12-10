# Agent Skills

Skills that help coding agents design, write and review code, packaged as a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces).

## Install

In Claude Code, add the marketplace and then install a plugin from it:

```
/plugin marketplace add jcmosc/agent-skills
/plugin install swift@jcmosc-agent-skills
```

Claude loads a skill when it's relevant to your task. You can also run one yourself, for example with `/swift:swift-conventions`.

## Plugins

### swift

| Skill                                                                  | Use it for                                |
| ---------------------------------------------------------------------- | ----------------------------------------- |
| [`swift-conventions`](plugins/swift/skills/swift-conventions/SKILL.md) | Writing, editing and reviewing Swift code |
| [`swift-feedback`](plugins/swift/skills/swift-feedback/SKILL.md) | Turning feedback on Swift code into rules in the other skills |

## Use with other agents

Each skill is a folder with a `SKILL.md` file, in the [Agent Skills](https://agentskills.io) format. To use one with another agent that supports the format, copy its folder from `plugins/<plugin>/skills/` into that agent's skills folder.

## License

[MIT](LICENSE)
