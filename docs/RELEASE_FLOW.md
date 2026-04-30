# Release Flow

Use this flow before publishing a project built or modified by coding agents.

## 1. Freeze Scope

State what is being released.

Do not add features during release verification unless the release is blocked by a defect.

## 2. Inspect The Tree

```bash
git status --short
git diff --stat
```

Review every changed file. Unknown changes should not be staged.

## 3. Run Public-Safety Checks

Search for secrets and private context.

```bash
rg -n "token|api[_-]?key|password|secret|private key|BEGIN .* KEY" .
rg -n "/Users/|/home/|Downloads" .
```

Adapt these commands for your operating system and project.

## 4. Validate

Run the smallest commands that prove the release:

- tests
- build
- package validation
- documentation render
- public route check

Record exact commands and outcomes.

## 5. Commit And Tag

Stage exact paths.

```bash
git add -- path/to/file path/to/other-file
git commit -m "Release package"
git tag v0.1.0
```

## 6. Publish

Push the branch and tag.

```bash
git push origin main
git push origin v0.1.0
```

Create a release or package only after the commit and tag are correct.

## 7. Verify From The Outside

Open or fetch the public URLs:

- repository
- release
- package
- docs

Do not rely only on local command success.

## 8. Record Evidence

Use `templates/RELEASE_EVIDENCE.md`.
