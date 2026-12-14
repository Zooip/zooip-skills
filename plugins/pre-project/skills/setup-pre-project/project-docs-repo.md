# Project docs: files in the repo

How the pre-project skills find a project, keep its working memory and publish its phase documents.

- **Project**: {{a GitHub milestone or Project, an issue holding the need, or a folder under `.scratch/`}}. The folder for its documents is `docs/projects/<project-slug>/`.
- **Phase documents**: Markdown files in that folder: `01-{{preliminary-study}}.md`, `02-{{exploration}}.md`, `03-{{ux-design}}.md`, `04-{{architecture}}.md`, `05-{{implementation-mandate}}.md`. A published document is committed and reviewed like code; link it from the project's issue or milestone.
- **Titles**: the first heading of each file: « {{preliminary study title}} », « {{exploration title}} », « {{UX design title}} », « {{architecture title}} », « {{implementation mandate title}} ».
- **Language**: {{language}}.
- **Diagrams**: Mermaid code blocks, which GitHub and most editors render.
- **Agent notes**: a `<details><summary>Agent notes</summary>` block at the end of the file.
- **Vocabulary source**: {{the glossary from domain.md, or another file}}.
- **Working memory**: {{`worktree` or `shared`}}. Phase documents are written in the working memory first, and published as « Phase documents » says only on request or as part of the deliverable.
