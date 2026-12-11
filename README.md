# RunLocal agent plugins

Use Codex or Claude Code with the RunLocal platform to port and optimize your
Physical AI stack for edge compute. Sign in and follow the RunLocal guide to
prepare and review a Request Package locally. See
[what data goes to RunLocal](plugins/runlocal/README.md#what-data-goes-to-runlocal).

## Install

For Codex, run in your terminal:

```sh
codex plugin marketplace add neuralize-ai/runlocal-agent-plugins
codex plugin add runlocal@runlocal
```

For Claude Code, run inside Claude:

```text
/plugin marketplace add neuralize-ai/runlocal-agent-plugins
/plugin install runlocal@runlocal
```

Start a new agent session in your ML project and ask for a Request Package.

> Help me prepare and review a RunLocal Request Package for this workload. Ask before sending project data.

You can also invoke `$runlocal` in Codex or `/runlocal:runlocal` in Claude Code.
The skill tells the agent how to sign in, find the API, and use the optional
`rlx` CLI. The RunLocal guide provides the workflow after sign-in.

See the [RunLocal docs](https://www.runlocal.ai/docs/agents).

## Update

```sh
codex plugin marketplace upgrade
codex plugin add runlocal@runlocal
```

In Claude Code, use `/plugin marketplace update runlocal`, then
`/plugin update runlocal@runlocal`. Start a new session after an update.

## Structure

```text
.agents/plugins/marketplace.json  --> Codex catalog
.claude-plugin/marketplace.json   --> Claude catalog
plugins/runlocal/
  .codex-plugin/plugin.json      --> Codex metadata
  .claude-plugin/plugin.json     --> Claude metadata
  assets/runlocal-mark.svg       --> shared listing icon
  README.md                      --> listing and data handling
  skills/runlocal/SKILL.md       --> sign-in and API discovery
```

Keep the skill to the sign-in, the keys, and API discovery. Everything else
comes from the API after the sign-in. Both manifests and the Claude catalog
entry use the same plugin version.

## Validate a change

```sh
python3 scripts/check.py
claude plugin validate --strict plugins/runlocal
claude plugin validate --strict .claude-plugin/marketplace.json
```
