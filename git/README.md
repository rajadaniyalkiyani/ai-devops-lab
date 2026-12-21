# Git Notes

**Topics covered**

- `ssh-keygen` (private and public key)
- clone, pull, push
- git branch system

## SSH key setup

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub        # copy this public key to GitHub → Settings → SSH keys
ssh -T git@github.com            # test the connection
```

- **Private key** stays on your machine. Never share it.
- **Public key** is added to GitHub.

## Everyday commands

```bash
git clone git@github.com:USER/REPO.git
git status
git add .
git commit -m "message"
git push origin main
git pull origin main
```

## Branching

```bash
git branch                    # list branches
git branch feature-x          # create branch
git checkout feature-x        # switch (or: git switch feature-x)
git checkout -b feature-x     # create and switch
git merge feature-x           # merge into the current branch
git branch -d feature-x       # delete branch
git push origin feature-x     # push branch to remote
```

[⬅ Back to main README](../README.md)
