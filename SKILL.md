---
name: github-ssh-publish-helper
description: "GitHub SSH publishing helper for beginners. Use when the user wants step-by-step help creating SSH keys, adding public keys to GitHub, testing SSH access, changing remotes from HTTPS to SSH, pushing local repositories, creating version tags, and preparing GitHub releases for Codex skills or other local projects."
---

# GitHub SSH 发布助手

Use this skill when a non-technical user needs to publish a local project or Codex skill to GitHub.

## Beginner Explanation

Explain SSH keys as:

- Private key: stays on the user's computer and must not be shared.
- Public key: copied to GitHub so GitHub recognizes the computer.
- `ssh-ed25519 ... email` line: the public key GitHub asks for.

## Workflow

1. Check whether `~/.ssh/id_ed25519.pub` exists.
2. If missing, guide the user to generate it:

```bash
ssh-keygen -t ed25519 -C "username@users.noreply.github.com"
```

3. Show how to print the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

4. Tell the user to paste the full line into GitHub SSH keys.
5. Add GitHub to known hosts when needed:

```bash
ssh-keyscan github.com >> ~/.ssh/known_hosts
```

6. Test:

```bash
ssh -T git@github.com
```

7. Switch remote:

```bash
git remote set-url origin git@github.com:OWNER/REPO.git
```

8. Push:

```bash
git push -u origin main
```

9. Tag a release:

```bash
git tag -a v1.0.0 -m "v1.0.0"
git push origin v1.0.0
```

## Safety Rules

- Never ask the user to paste a private key.
- Never store GitHub tokens in README files or repository configs.
- Prefer SSH for long-term local publishing.
- Use token only as a temporary fallback.
