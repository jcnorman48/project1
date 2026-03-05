# GitHub repo and PR setup

Your branch `feature/hello-cowsay` is ready. Follow these steps to create the repo and open a PR.

## Option A: Using GitHub CLI (`gh`)

If you have [GitHub CLI](https://cli.github.com/) installed and logged in:

```bash
# Create the repo on your GitHub and add it as origin (replace YOUR_USERNAME with your GitHub username)
gh repo create project1 --public --source=. --remote=origin --push

# Create a PR from this branch into main
gh pr create --base main --head feature/hello-cowsay --title "Add Python hello world with cowsay" --body "Initial commit: Python venv, cowsay, and hello world script."
```

## Option B: Create repo on GitHub, then push

1. **Create the repo on GitHub**
   - Go to https://github.com/new
   - Repository name: `project1` (or any name you prefer)
   - Choose Public, **do not** initialize with README (you already have one)
   - Click **Create repository**

2. **Add remote and push your branch**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/project1.git
   git push -u origin feature/hello-cowsay
   ```

3. **Open a PR**
   - GitHub will show a “Compare & pull request” link for the pushed branch, or
   - Go to the repo → **Pull requests** → **New pull request**
   - Base: `main`, compare: `feature/hello-cowsay`
   - Create the pull request
