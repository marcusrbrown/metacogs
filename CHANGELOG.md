# metacogs

## 0.4.2

### Patch Changes

- 2af7c23: The OpenCode v2 adapter now closes a skill's frontmatter only at a `---` line by itself. A line such as `---x` no longer ends the block early.

## 0.4.1

### Patch Changes

- 2741d28: Bare `/feel` and `/drugs` now steer the model toward a concrete target: `/feel` picks the unverified claim, file or step it is about to rely on, and `/drugs` names the current approach and its premise before choosing a substance that tests it. Evidence comes from scripted replays of real sessions on OpenCode only; the Claude Code and Codex skill renders follow the same text.

## 0.4.0

### Minor Changes

- 2045618: The OpenCode plugin now loads on OpenCode v2 (2.2.0 and later) from the same package, with the same tools, skills, slash commands and guidance block; v1 (1.19.4 and later) is unchanged. The built plugin imports neither OpenCode package, and both are optional peers. The named `createServer` export was removed from the entry, which now has only a default export.

## 0.3.1

### Patch Changes

- 04756e0: The `feel` and `drugs` tool descriptions now say when to use each tool, with the same observable triggers as the guidance: a failure that persists after different attempts, constraints that conflict, a hypothesis already exhausted, or exploration stalled on the same few alternatives. The `drugs` `substance` field now asks for a real drug or neurotransmitter used as a metaphorical handle, not a fictional substance, person or character. Field names, the other field descriptions and the returned text are unchanged.

## 0.3.0

### Minor Changes

- 4cc391f: metacogs now ships a Claude Code plugin and an experimental Codex plugin, installable from this repository's marketplaces. Both add the `feel` and `drugs` tools and the four skills. The Claude Code plugin also adds a session-start note that can be switched off; the Codex plugin has no note, because Codex discards hooks from this plugin format. Neither has been installed and run on a real host yet.
- b210d39: On Claude Code and Codex, `synthesis` and `counterfactual` now record their decision through the plugin's `record` tool instead of a shell helper, so recording works unattended once the tool is allowed. The plugins no longer ship `scripts/record.mjs`; OpenCode and copied skills keep it.

## 0.2.2

### Patch Changes

- 4f8b5db: The plugin bundle no longer includes the unused upstream tool text.

## 0.2.1

### Patch Changes

- 01551a7: The `feel` and `drugs` tool text now describes a pause on an unnamed tension and a deliberate change of approach, without claims about changing how the model processes. The tools' fields are unchanged.

## 0.2.0

### Minor Changes

- ca8c123: Add an OpenCode plugin and publish the package to npm. Install it with `"plugin": ["metacogs"]` in `opencode.json`. It adds the `feel` and `drugs` tools, four skills (`feel` and `drugs`, available as `/feel` and `/drugs`, plus `synthesis` and `counterfactual`), which load from the package without a copy in `.agents/skills`. A short guidance block is added to the system prompt; turn it off with `["metacogs", {"guidance": false}]`.
- 7a6774b: Security update for npm dependency `@modelcontextprotocol/sdk` from `1.25.2` to `1.32.0`

### Patch Changes

- 0867b19: Update GitHub Actions workflow dependency `fro-bot/agent` from `0.125.3` to `0.125.5`

## 0.1.2

### Patch Changes

- dca08b9: Minify the generated `scripts/record.mjs` helper and stamp its version in a banner marker line

## 0.1.1

### Patch Changes

- 9688839: Group update for npm dependencies: `@changesets/cli`, `@types/bun`, `typescript`
