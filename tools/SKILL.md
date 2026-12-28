---
index: false
---

# Obsidian Vault Organization

Use this skill to keep Markdown note metadata and the generated master directory consistent.

## Study note metadata

Study notes indexed in the vault must start with YAML frontmatter:

```yaml
---
index: true
course: "Course or Independent study"
chapter: "Chapter or topic"
concept: "Concept"
---
```

- Set `index: false` for notes that should not appear in the master directory.
- Use `index: true` for notes that should be listed.
- `course`, `chapter`, and `concept` are required when `index: true`.
- Keep the first Markdown heading as the note title.
- Use relative Obsidian links from the vault root when adding links manually.
- Excluded areas include `.git`, `.obsidian`, `Excalidraw`, `attachements`, and `Templates`.

## Generate the master directory

From the vault root, validate metadata and generated output:

```bash
python3 tools/generate_master_directory.py --check
```

If the check reports stale or missing metadata, fix the reported notes and then regenerate:

```bash
python3 tools/generate_master_directory.py --write
```

Review `Master Directory.md` for broken or unintended links after generation.
