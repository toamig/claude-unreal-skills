# Claude Unreal Skills

A small suite of [Claude Code](https://claude.com/claude-code) Agent Skills that give Claude focused, opinionated judgment for Unreal Engine 5 C++ architecture work.

They are design lenses, not textbooks. Each one biases Claude toward idiomatic Unreal choices, names the smell to watch for, and carries a "when not to" counterweight so it does not over-engineer. The model already knows the engine and the theory; these add the judgment, the right default, and the restraint.

## Skills

| Skill | What it does |
|---|---|
| **unreal-solid** | The SOLID principles translated into real Unreal constructs (components, interfaces, data assets, subsystems), with the UE-native realization of each and a restraint section so it does not abstract speculatively. |
| **unreal-design-patterns** | The Gang of Four and game-programming patterns mapped to Unreal. Recognizes when the engine already implements a pattern (delegates = Observer, Subsystems = Service Locator, GameplayTags = Type Object) so you use that instead of reinventing it, and shows the few worth hand-rolling. |
| **unreal-replication** | Server-authoritative multiplayer design: who is authoritative, where networked state lives (GameState vs PlayerState vs PlayerController), which replication primitive fits each need, ownership and RPC routing, relevancy and bandwidth at scale, and the Gameplay Ability System replication model. |

Each skill is a lean `SKILL.md` (the working guidance, loaded whenever the skill triggers) plus a `references/` file (the full catalogs and recipes, loaded only on demand). That keeps Claude's context lean while putting the depth one hop away.

## Install

These are standard Claude Code Agent Skills. Copy the folders into your skills directory.

Global, available in every project:

    cp -r skills/* ~/.claude/skills/

On Windows, copy the folders under `skills\` into `%USERPROFILE%\.claude\skills\`.

Per project:

    cp -r skills/* /path/to/project/.claude/skills/

Start a new Claude Code session and the skills register automatically. Each triggers on its own when you do relevant work (designing a system, asking which pattern fits, working on multiplayer), or invoke one explicitly with `/unreal-solid`, `/unreal-design-patterns`, or `/unreal-replication`.

## Philosophy

- Lens, not textbook. These add judgment, not a re-teaching of what the model already knows.
- Recognize the engine's version first. Most patterns Unreal already ships; the skills steer you to use them before hand-rolling.
- Generic by design. Examples use plain Unreal type prefixes (U, A, F, I, E) with no studio prefix, so they apply to any project.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

Not affiliated with Epic Games or Anthropic. Unreal Engine is a trademark of Epic Games. These are community skills for use with Claude Code.
