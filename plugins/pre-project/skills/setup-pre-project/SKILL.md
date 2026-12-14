---
name: setup-pre-project
description: Configure this repo for the pre-project skills: what a project is, where its phase documents live, their language, and the UX setup the UX design phase needs. Run once before the first /pre-project.
disable-model-invocation: true
metadata:
  author: zooip
  plugin: pre-project
---

Scaffold the per-repo configuration the pre-project skills assume, next to the one `setup-matt-pocock-skills` writes:

- **Project docs** (`docs/agents/project-docs.md`): what a project is in this team's tools, where the phase documents are published, their language and titles, how diagrams and collapsible agent notes are written there, and where the working memory lives;
- **UX** (`docs/agents/ux.md`): who the end users are and how to test with them, the success criteria, the design system, and the inputs for friction comparisons, prototypes and mockups when selected. The UX design phase reads it, and so can any interface review.

Where used, tracker configuration and the glossary stay with `setup-matt-pocock-skills`. This is a prompt-driven skill: explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

First check the dependencies listed in [../pre-project/references/conventions.md](../pre-project/references/conventions.md) (section « Dependencies »), and stop there if one is missing.

Then read whatever exists; don't assume:

- `docs/agents/`: `issue-tracker.md`, `domain.md`, a previous `project-docs.md` or `ux.md`;
- the `## Agent skills` block in `CLAUDE.md` or `AGENTS.md`;
- the connectors and CLIs available to you: an MCP server or CLI for Linear, Jira, Confluence, GitHub (`gh`);
- folders that already hold specs or design docs (`docs/`, `docs/projects/`, `doc/`, `specs/`);
- a vocabulary file other than `GLOSSARY.md` (a rule file, a wiki page) that the team already maintains;
- whether `candor` is among your available skills, or its « Holding a recommendation » rule is in `CLAUDE.md` or `AGENTS.md`;
- the interface stack: the component library (from the dependency files), a tokens or theme file, a component catalogue (Storybook, Lookbook), interface review skills among your available skills, and the product's principles or success criteria if a doc states them.

When there is no tracker, offer the local Markdown seed.

### 2. Present findings and ask

One section, one answer, then the next. Lead each with the recommended answer so the user can accept it in a word.

**Section A: Project container and documentation system.** Recommend the pairing that matches the tracker:

| Tracker | Project container | Phase documents | Seed |
| -- | -- | -- | -- |
| Linear | Linear project | Documents attached to the project | [project-docs-linear.md](project-docs-linear.md) |
| Jira | Epic | Confluence pages linked from the epic | [project-docs-confluence.md](project-docs-confluence.md) |
| GitHub | Milestone or GitHub Project | Markdown files in the repo | [project-docs-repo.md](project-docs-repo.md) |
| Local markdown | Folder under `.scratch/` | Markdown files in the repo | [project-docs-repo.md](project-docs-repo.md) |

A team may keep documents somewhere else than its tracker suggests (Linear tickets with Confluence pages); ask only when exploration hints at it. For any other system, have the user describe it in a paragraph and write the file from that description, covering the same fields as the seeds.

**Section B: Language.** Recommend the language the user writes to you in. It applies to phase documents and the mandate.

**Section C: Vocabulary source.** Skip it when `domain.md` points to a glossary that exists. Otherwise, propose a vocabulary source the team already maintains. If there is none, record that settled terms will live in the project documents.

**Section D: UX.** Skip it when the repo has no end-user interface (a library, an API alone), and say so: the UX design phase is « not applicable » for projects that change no end-user interaction. When `ux.md` exists, review it with the user instead. Otherwise fill the seed [ux.md](ux.md) one part at a time, proposing what exploration found and asking only for what it could not:

Agree the end users, success criteria, design system and accessibility requirements first. Use existing information for optional methods. Defer missing settings for tests, friction comparisons, prototypes and mockup storage until a plan selects the corresponding method.

- **End users**: who they are and which contexts matter.
- **Testing**: how a test is run (who organises it, who can take part and how many per round, how long, where, on which device). Recommend about five participants per round when the population allows; with one or two end users, all of them, in more short rounds.
- **Success criteria**: what makes the product succeed for them, beyond each feature's spec, each with how a design is checked against it. Propose the ones a doc already states; otherwise ask for two or three.
- **Friction baseline**: the tools they use today for tasks worth comparing, and where the agent can see them (a sample file, screenshots, a person to watch). Record unavailable baseline evidence as such.
- **Design system**: components, tokens, interface review skills, the heuristic grid (recommend Nielsen's ten), the accessibility target (recommend WCAG 2.2 AA) and what checks it in the app, the usage contexts (pointer or touch, target sizes, screen widths).
- **Prototypes**: the default medium. Recommend an artifact when the agent can publish one and the design system can be approximated by tokens or a stylesheet; in the app when its components cannot be imitated. Note what an artifact can reproduce.
- **Where mockups live**: recommend storing the options page and the prototype next to the UX design document, linked from it.

**Section E: Working memory.** Ask where the working memory of each pre-project lives ([../pre-project/references/working-memory.md](../pre-project/references/working-memory.md), « Opening the memory »). Ask first whether a pre-project may move between worktrees, or outlive the worktree it starts in: on yes, recommend `shared`, otherwise `worktree`. Present both options with their risk, in plain words:

- **`worktree`** (default): `.pre-project/<project>/` in the worktree, nothing to clean up. Losing the worktree (deleting it, `git clean -fdx`, a worktree tool's cleanup) loses **the whole pre-project up to the delivery**, phase documents included, and nothing can be imported back since nothing was published.
- **`shared`**: `${XDG_STATE_HOME:-~/.local/state}/pre-project/<repo>/<project>/`, outside the worktree. It survives the worktree and lets the pre-project resume from another worktree of this machine, one at a time; its folder is cleaned up at the closing. Under Codex, writing outside the workspace may need an authorization.

When the user picks `shared`, check that `${XDG_STATE_HOME:-~/.local/state}/pre-project/<repo>/` is writable now (create it, write and remove a probe file); on failure, show the path and ask again.

**Section F: Candor.** Skip it when exploration found `candor`. Otherwise recommend installing the `candor` plugin: it keeps the agent's recommendations steady through the grillings when the user questions one, counters it with an idea or decides against it, where agents were measured caving. It is optional; installing it is the user's step. Give the line for the way this repo is set up:

- `CLAUDE.md` and `AGENTS.md` generated by rulesync: add `{ "source": "Zooip/zooip-skills", "path": "plugins/candor/skills", "skills": ["*"], "rules": ["*"], "rulesPath": "plugins/candor/rules" }` to `sources` in `rulesync.jsonc`, then run `rulesync install && rulesync generate`. This installs the always-loaded rule, the form that was measured;
- otherwise: `/plugin install candor@zooip` in Claude Code, `codex plugin add candor` in Codex. This installs the skill alone, which loads only when its description matches.

### 3. Confirm and write

Show the drafts, let the user edit, then write:

- `docs/agents/project-docs.md`, from the seed of Section A filled with the answers; when it already exists, keep it and add what it lacks against the seed (titles for the UX design and mandate, the « Working memory » field, written before they existed);
- with the `worktree` storage, a `.pre-project/` line in `.gitignore`;
- `docs/agents/ux.md`, from the seed filled with Section D, only if it ran;
- when `CLAUDE.md` or `AGENTS.md` has an `## Agent skills` block, a `### Project docs` sub-block in it, same shape as its siblings: one line on where phase documents live, then « See `docs/agents/project-docs.md`. »; and, when `ux.md` was written, a `### UX` sub-block: one line naming the end users and the design system, then « See `docs/agents/ux.md`. »

### 4. Done

Tell the user the pre-project skills can now run, starting with `/pre-project <project>`. They can edit `docs/agents/project-docs.md` and `docs/agents/ux.md` directly later.
