# Secure Commit Checklist

- [ ] Run `git status --short`.
- [ ] Review modified files.
- [ ] Review untracked files.
- [ ] Run `git diff` for relevant files.
- [ ] Search for secrets, tokens, hashes, private data, logs, dumps, and backups.
- [ ] Do not use `git add .` when the tree contains unreviewed files.
- [ ] Stage only reviewed files.
- [ ] Use a focused commit message.
- [ ] Do not push unless explicitly authorized.
