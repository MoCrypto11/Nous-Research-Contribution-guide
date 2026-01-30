<p align="center">
  <img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/d11c3dae-fa72-4bfb-a647-265c0e9d9a3d" />
  
  # Nous Contribution Guide (Unofficial)
## Prerequisites
- GitHub account
- VS Code
- Git
- Python 3
- Windows users: WSL2 + Ubuntu (recommended)

---

## Windows (WSL) setup (recommended)

### 1) Install WSL2 + Ubuntu
Open PowerShell as Administrator and run:

```powershell
wsl --install
```

Restart your PC, then open Ubuntu from the Start menu.

### 2) Install tools inside Ubuntu
Run these inside the Ubuntu terminal:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git python3 python3-venv python3-pip build-essential
```

### 3) Check versions

```bash
git --version
python3 --version
pip3 --version
```

---

## Quick start (fork → PR)

### 1) Fork the repo
Go to the target repo on GitHub and click Fork.

### 2) Clone your fork
Replace `<your-username>` and `<repo>`:

```bash
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
```

### 3) Add upstream (official repo)

```bash
git remote add upstream https://github.com/NousResearch/<repo>.git
git remote -v
```

### 4) Create a new branch

```bash
git checkout -b docs/quickstart-fix
```

---

## Python setup (only if the repo needs it)

### Create + activate venv (POSIX-safe)

```bash
python3 -m venv .venv
. .venv/bin/activate
```

### Add .gitignore (recommended before first commit)

```bash
printf ".venv/\n__pycache__/\n*.pyc\n" >> .gitignore
```

### Upgrade pip (needs internet)

```bash
pip install -U pip
```

### If requirements exist

```bash
pip install -r requirements.txt
```

### If there is pyproject.toml

```bash
pip install -e .
```

---

## Make your change (first PR ideas)
- Fix README steps / missing dependencies
- Add a working Quickstart command
- Fix broken links / typos
- Improve error messages
- Add a minimal example

---

## Run checks (recommended for code PRs)
Run whatever the repo uses (check `CONTRIBUTING.md` or `.github/workflows/`). Examples:

```bash
python3 -m compileall .
```

```bash
pytest -q
```

---

## Commit + push

### Check status

```bash
git status
```

### Stage changes

```bash
git add -A
```

### Commit

```bash
git commit -m "docs: improve quickstart"
```

### Push your branch

```bash
git push -u origin docs/quickstart-fix
```

If Git asks for a password: GitHub does not accept account passwords for `git push` over HTTPS. Use a Personal Access Token (PAT) or SSH.

---

## Open the Pull Request
Go to your fork on GitHub → click Compare & pull request → open PR into the official repo.

PR template:
- What changed?
- Why?
- How to test? (if relevant)

---

## Keep your fork updated (optional)

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```
