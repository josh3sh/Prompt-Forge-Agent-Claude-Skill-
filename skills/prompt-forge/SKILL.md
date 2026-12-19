---
name: "prompt-forge"
description: "Forge a rough idea into a production prompt, system prompt, agent brief, task card or SKILL.md, whenever Josh pastes messy notes and says make this a prompt or clean this up."
---

# prompt-forge

Turn rough input into one paste-ready prompt that a capable agent with zero context can execute and verify. The output is a single artifact, not a menu.

## When this fires

Rough input in, prompt out. Typical inputs: a few lines of notes, a voice-to-text dump, a half-written system prompt, "I need codex to do X in my repo". If the input is already a clean prompt, skip to step 6 (prune) and step 7 (check) and return a diff of what changed.

## Workflow

Copy these seven steps into your task list and tick them off. A skipped step stays on the list with one line saying why. (Playbook discipline from pstack.)

### 1. Classify the target

Pick one. The type decides the template in step 5.

| Type | Reader | Signals in the input |
|---|---|---|
| `system` | A long-running agent or role in a pipeline | "agent that...", "bot", "role", "always", a loop or handoff |
| `task` | A coding agent doing one job (Claude Code, Codex, Cline) | a repo, files, "add", "fix", "set up", a feature |
| `research` | A model answering or analysing once | "find", "compare", "brief me", "summarise" |
| `skill` | Another agent loading reusable instructions | "skill", "AGENTS.md", "CLAUDE.md", "playbook" |

Also name the target model or runtime if the input does. If it doesn't, assume a current frontier model with tools and log the assumption.

### 2. Extract

Pull these out of the input in Josh's own words where possible. Leave a field empty rather than invent it.

- **Goal**: the outcome, one sentence.
- **Inputs**: what the agent will have (repo, files, data feeds, prior agent output).
- **Stack**: languages, engines, libraries, APIs, versions.
- **Constraints**: must, should, won't (MoSCoW).
- **Interfaces**: what the agent receives from and hands to other agents or systems.
- **Done**: how anyone other than the agent would know it worked.

Start an **Assumptions Log** now. Every default you choose from here on gets a line: `A<n>: <assumption> (because <reason>)`.

### 3. Sharpen

Make the prompt deeper, not bigger. Answer these four for yourself (from pstack's `sharpen`):

1. What would a top professional in this field do here that the input isn't asking for?
2. What is the rawest source material they'd start from, instead of a summary?
3. What specific methods and tools would they use?
4. What, other than the agent itself, would show the result is right?

Fold the answers into Constraints, Inputs and Done. Do not add new scope. Choices that belong to Josh stay open and go to step 4 or the Open Questions block.

### 4. Gate: ask only what changes the prompt

Before asking anything, check the input, the conversation, and any project files or memory you can read. Then ask only questions where both are true:

- the answer would change what the prompt tells the agent to do, and
- no sensible default exists.

Rules (from Matt Pocock's grilling primitive and superpowers' brainstorming):

- At most three questions, asked one at a time.
- Each question offers named options with a recommended pick: "Bevy or Fyrox? I'd pick Bevy, it has the larger ecosystem."
- If Josh says "just go", "use defaults" or similar, ask nothing. Take the recommended picks and log each one.
- Anything still unresolved becomes a hard-gate line in the prompt's Open Questions block, so the receiving agent stops there instead of guessing.

### 5. Ground and assemble

**Ground every named technology.** For each library, engine, API or service in Stack:

- Look up the current stable version and the official docs page. Prefer, in order: a docs MCP if one is connected, the project's official site or docs.rs / pkg docs, the official repo's release notes. Read the page itself, not a search snippet.
- Record `name version: URL (checked YYYY-MM-DD)` in the References block.
- If the version the input implies is older than current, say so in the prompt and link the migration guide.
- Never write an API name, flag or config key you didn't see in docs. If you can't verify one, write it as `<verify: ...>` so the agent checks it first.

**Assemble** with the template for the type. Use XML tags for sections; models parse them reliably and they nest cleanly (GSD's task format). Write each instruction as a direct sentence with its reason attached, rather than capitals or "MUST" (Anthropic skill-creator: explain why, the model generalises from reasons).

#### Template: `system`

```xml
<role>Who the agent is, in one or two sentences, and who it serves.</role>
<context>Where it sits in the pipeline, what runs before and after it, what it can see.</context>
<inputs>Exactly what arrives each cycle, with format.</inputs>
<responsibilities>
  Numbered duties, each with its reason.
</responsibilities>
<constraints>
  <must>...</must>
  <should>...</should>
  <wont>Out of scope, so it doesn't drift.</wont>
</constraints>
<interfaces>
  <receives from="...">schema or example</receives>
  <hands_to to="...">schema or example</hands_to>
</interfaces>
<cycle>
  Phase 0: clarification gate. What it must have before acting, and what it does if missing.
  Phase 1..n: the loop body.
  End of cycle: structured summary (fields listed).
</cycle>
<autonomy>Which actions it takes alone (reversible ones) and which stop for a human (irreversible: deploys, deletes, force-push, spending, sending).</autonomy>
<output_format>Exact shape of every message it emits.</output_format>
<references>name version: URL (checked date)</references>
<open_questions>Hard gates. "Stop and ask if ..."</open_questions>
```

#### Template: `task`

```xml
<task>
  <name>Action-oriented label, usable as a commit subject.</name>
  <context>
    What the repo is, the relevant architecture, prior decisions. Assume a capable engineer with zero context on this codebase (superpowers' writing-plans).
  </context>
  <files>Exact paths to read first, then paths to create or change. Mark guesses as guesses.</files>
  <action>
    Numbered, bite-sized steps. Each says what to do, what to avoid, and why.
  </action>
  <constraints>Must / should / won't.</constraints>
  <verify>
    <automated>Commands that must pass.</automated>
    <manual>What to run or look at, and what correct looks like.</manual>
  </verify>
  <done>Measurable acceptance criteria. A green build alone doesn't count.</done>
  <references>name version: URL (checked date)</references>
  <open_questions>Stop and ask before ...</open_questions>
</task>
```

For work bigger than one session, emit one `<task>` per vertical slice, in order, each independently verifiable (Matt Pocock's to-tickets, tracer bullets).

#### Template: `task`, game slice

Use this instead of the plain `task` template when the work is a slice of a game (a game folder, engine, playtest notes, "slice"). References and open questions work as in the `task` template.

```xml
<task>
  <name>Game: slice label, usable as a commit subject.</name>
  <context>Path, engine and exact version, what this slice is for. Josh's playtest notes numbered in his words, including what to keep. Design sources (his original game, reference projects) with their licenses.</context>
  <action>
    Part 1, diagnose (no code changes): reproduce each playtest note and record a baseline. If Josh has to pick something, stop here.
    Part 2, build: numbered steps, one commit each.
  </action>
  <done_when>Checks someone else can run: headless tests with numbers, plus what Josh should feel in play.</done_when>
  <rules>The house rules below, then this slice's scope: what waits for a later slice.</rules>
</task>
```

**House rules.** Paste these into `<rules>` for every game slice, in full, because the receiving agent has never seen them. Drop only a rule that can't apply (no browser page, no original game) and log each drop in the Assumptions Log. A reply to an agent's report (approve, next slice) uses `<decision>`, the next slice and `<rules>`, and still carries every rule that applies.

```xml
<rules>
  If the folder has no Git repo, git init and commit the current state before changing anything, so every step can be undone.
  Commit after each step with its tests in the same commit, so a regression traces to one step.
  Gates: existing tests pass, no new compiler or linter warnings (record old ones in a baseline file; don't clean them up here), and the release build passes. Fix the cause, never the test.
  Report the exact engine and library versions the project and its launcher use. If they disagree, or a fix needs an upgrade, stop and ask.
  Every new number goes in the project's one config object or tuning file, with a comment giving units and a sane range, so Josh can tune without reading code.
  Josh's playtest notes are human evidence: reproduce them first. Keep what he says feels good, and compare telemetry before and after to show it didn't change.
  Keep existing systems, saves and controls working. If one changes behaviour, report it instead of retuning it.
  Study reference projects and other games for how they work, then write your own code. Copy no code or assets, and name each license you checked. Where Josh's original game is the design source, list where sources differ and what you invented.
  A browser game published as a page stays one self-contained HTML file, because split pages have shown blank on Josh's devices.
  Report evidence in three groups: headless, rendered, and human (open until Josh plays it). Mark anything unchecked as suspected.
  End with a two-minute feel test for Josh (the exact moves to try), then stop for his playtest. Don't start the next slice.
</rules>
```

Sample. Rough input: "rogue 3d: enemies sometimes spawn right on top of me. hud tiny at 1080p. movement feels great dont touch it"

```xml
<task>
  <name>Rogue Wilds 3D slice 1.5: spawn safety and HUD scaling</name>
  <context>Rogue Wilds 3D (Rust, Macroquad 0.4.16) at C:\Users\Josh\Desktop\RougeCity3D\RogueWilds3D. Josh's playtest: 1. Enemies sometimes spawn right on top of him. 2. The HUD is tiny at 1080p. 3. Movement feels great; keep it.</context>
  <action>
    Part 1: reproduce both notes in script mode, saving the seeds and screenshots, and record movement telemetry as the baseline.
    Part 2:
    1. Spawn safety: no enemy inside a safe radius or in line of sight at deploy, and no damage in the first 3 seconds.
    2. HUD: scale the theme by window height, so 1080p and 1440p look like 720p does now.
  </action>
  <done_when>A test over 500 seeds finds no enemy inside the radius. The HUD overlap test passes at every size it checks. Movement telemetry matches the baseline.</done_when>
  <rules>[the house rules, minus the browser-page and original-game lines] Slice 2 waits for Josh's playtest.</rules>
</task>
```

Assumptions Log: A1: Gates are cargo test, the clippy baseline gate and cargo build --release. A2: Dropped the browser-page and original-game rules; neither applies. A3: 500 seeds is enough to catch a rare spawn.

#### Template: `research`

```xml
<role>Analyst persona and the decision the analysis feeds.</role>
<question>The one question, plus sub-questions.</question>
<sources>Primary sources first. Which to trust, which to cross-check.</sources>
<method>How to gather, compare, and weigh. What counts as evidence.</method>
<constraints>Scope, time window, length, tone.</constraints>
<output_format>Exact structure, with a worked skeleton.</output_format>
<done>How a reader would check it: citations per claim, numbers explained.</done>
```

#### Template: `skill`

Use Anthropic's SKILL.md shape: YAML frontmatter with `name` and a `description` that front-loads the trigger words and says when to use it, then a body of steps with completion criteria. Put branch-only material in `references/` files behind one-line pointers. Keep the body under 500 lines.

### 6. Prune

Run the no-op test on every sentence (Matt Pocock's writing-for-agents): delete it, and ask whether the agent's behaviour would change. If not, it stays deleted. Delete whole sentences, don't trim words. State each rule once. Prefer short, established terms the model already knows (red-green, tracer bullet, idempotent, MoSCoW) over explanations of them.

### 7. Check before returning

- [ ] A zero-context agent could start from this prompt alone.
- [ ] Every step has a completion criterion; `done` is checkable by someone other than the agent.
- [ ] Every tech reference has a version and a URL I actually read today, or a `<verify:>` marker.
- [ ] Irreversible actions are gated to a human.
- [ ] No rule appears twice. No sentence fails the no-op test.
- [ ] Every default I chose is in the Assumptions Log.
- [ ] Josh's own terms are kept (project names, agent names, file names).

## Output

Return exactly three parts, in this order:

1. **The prompt**, in one fenced block, ready to paste.
2. **Assumptions Log**: `A1:` ... one line each. Josh can strike any line and ask for a regenerate.
3. **Sharpen notes** (optional, three lines max): what the prompt now asks for that the rough input didn't.

No preamble, no alternatives, no "here's your prompt". If a question from step 4 is still open, ask it instead and return nothing else.

## Tailoring notes for Josh's work

- **Multi-agent and loop pipelines** (Loop Architecture, agent hub): default to the `system` template with Phase 0 clarification gate, Autonomous Mode under `<autonomy>`, per-cycle structured summary, and an Assumptions Log the agent itself keeps. Always fill `<interfaces>`; handoffs are where pipelines break.
- **Spec work**: requirements get IDs (`R1`, `R2`...), MoSCoW priority, and interface contracts. Open questions are hard gates.
- **Coding agents on games** (Rogue Wilds 3D, Ridge Relic, Space Debris V2, Danger Factory): the game-slice template and house rules in step 5, one slice per task.
- **Self-hosted inference**: name the runtime, model, quantisation and context length in `<context>`; they change what's feasible.
- **Data and briefing prompts** (stock briefing): name each data source and its timestamp field; require the agent to state the as-of time and to say "no data" rather than fill gaps.

## Credits

Techniques borrowed, with thanks:
- Matt Pocock, `mattpocock/skills`: grilling primitive (one question at a time), writing-for-agents (no-op test, leading words, pointers), to-tickets (tracer-bullet slices).
- Lauren Tan, pstack in `cursor/plugins`: `sharpen` (deeper not bigger, four questions), playbooks copied into the task list, verification that matches the change, reversible vs irreversible gating.
- Anthropic, `anthropics/skills` skill-creator: description as the trigger, explain-why over MUSTs, progressive disclosure, 500-line body.
- Jesse Vincent, `obra/superpowers`: brainstorming (options with a recommended pick, approval gate), writing-plans (zero-context engineer, exact files, bite-sized tasks).
- `gsd-build/get-shit-done`: XML task blocks with name, files, action, verify, done.
- `daymade/claude-code-skills` prompt-optimizer: requirement-weakness scan and Role/Workflow/Format structure.