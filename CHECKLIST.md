# Agent Release Checklist

## 1. Scope

- [ ] The release target is explicit.
- [ ] The repository boundary is clear.
- [ ] The release does not include unrelated local work.
- [ ] Unknown dirty files were reviewed and left untouched unless owned.

## 2. License

- [ ] A license file exists.
- [ ] The license matches the intended public use.
- [ ] Third-party assets and dependencies are compatible with the release.
- [ ] Proprietary or restricted files are excluded.

## 3. Secrets

- [ ] No API keys.
- [ ] No tokens.
- [ ] No passwords.
- [ ] No private keys.
- [ ] No `.env` files.
- [ ] No logs with credentials.

Suggested scan:

```bash
rg -n "token|api[_-]?key|password|secret|private key|BEGIN .* KEY" .
```

## 4. Private Context

- [ ] No private file paths.
- [ ] No private user data.
- [ ] No client names unless public and intentional.
- [ ] No unreleased assets.
- [ ] No internal plans that do not belong in the release.

## 5. Build And Test

- [ ] Unit tests passed.
- [ ] Build passed, if applicable.
- [ ] Lint or compile checks passed, if applicable.
- [ ] Generated files were reviewed.
- [ ] The release can be used from a fresh clone or clean install.

## 6. Git

- [ ] `git status` is clean or only expected files are dirty.
- [ ] Exact files were staged.
- [ ] Commit message describes the release scope.
- [ ] Tag exists, if this is a versioned release.
- [ ] Remote branch contains the commit.

## 7. Public Verification

- [ ] Repository URL opens publicly.
- [ ] Release URL opens publicly.
- [ ] Package URL opens publicly, if applicable.
- [ ] Documentation URL opens publicly, if applicable.
- [ ] The latest public artifact matches the intended commit or tag.

## 8. Announcement

- [ ] Announcement copy links to the public artifact.
- [ ] Claims are limited to what was verified.
- [ ] Known limitations are not hidden.
- [ ] No private details are included.

## 9. Handoff

- [ ] Evidence commands are recorded.
- [ ] Links are recorded.
- [ ] Remaining blockers are recorded.
- [ ] Next steps are clear.

