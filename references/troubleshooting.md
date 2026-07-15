# GitHub SSH Troubleshooting

## Host key verification failed

Run:

```bash
mkdir -p ~/.ssh
ssh-keyscan github.com >> ~/.ssh/known_hosts
```

Then test again:

```bash
ssh -T git@github.com
```

## Permission denied publickey

The public key is not added to GitHub, or the wrong key is loaded.

Check:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the full line into GitHub SSH keys.

## HTTPS push hangs or fails

Switch to SSH:

```bash
git remote set-url origin git@github.com:OWNER/REPO.git
```
