## Welcome to the vault

This is an Obsidian vault. It is a collection of .md files.

### Guidelines

- Rule 0: keep this vault fresh
- Include standard properties in notes, except README and AGENTS files.
- README and AGENTS files at any depth must not contain properties (YAML frontmatter), including `AGENTS.md.md`.
- Folder structure: every folder contains either subfolders or only files—no mixing of subfolders and note files (except `README.md`, folder-level `AGENTS.md`/`AGENTS.md.md`, and `wiki-compiler`-generated `_index.md`).

### Git workflow

- Work directly on `main` in this repository, including development and release preparation.
- Do not create feature branches, release branches, or pull requests.

### Lower-level instructions

Follow the applicable instructions when working in these folders:

- [AI Memory](<991 AI Memory/AGENTS.md>)
- [AI Memory procedures](<991 AI Memory/Procedures/AGENTS.md>)
- [Technical vocabulary](<001 Knowledge Base/Tech/Vocabs/AGENTS.md.md>)

### Format

- First line of the body is a headline, `##` for major sections, skip `#` as Obsidian uses filenames as titles.
- Use 1 empty line after each title and text paragraph.
- For tabular data, stick to Markdown tables and avoid embedded HTML unless required.

## Style

Favor clear sentence structure and instructional tone to make this vault as easy to read and understand as possible. Favor information-dense wording without compromising ease of interpretation. 

## Graph

We're intentionally improving the graph-structure of this vault:
- connect related notes directly through body links and the `connections` property
- avoid synthetic map files as an artificial graph layer

## Testing Guidelines

- Manually review links: follow internal wikilinks inside Obsidian and confirm external URLs resolve. 
- If using markdownlint or spell-check extensions, resolve warnings before requesting review.

