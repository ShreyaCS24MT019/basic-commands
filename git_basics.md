# Git Workflow Guide

## 📌 Add Existing Repository to a Newly Installed IDE
````markdown

First check the Git version:
```bash
git --version
````

Then add your credentials:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Then clone the existing repo from Git to VS Code terminal:

```bash
git clone <repo-url>
```

Navigate into the repo:

```bash
cd repo-name
```

You will find the path of the repo downloaded or stored.

**Done**

---

## Push Updates to Git

Check the status:

```bash
git status
```

> To check the updates are there or what are there

Add all changes:

```bash
git add .
```

> To add everything

Commit changes:

```bash
git commit -m "djffgnfdnjk"
```

> Commitment done

Push changes:

```bash
git push
```

**Finish — pushes all the updates to the repo**

---

## 🔄 Pull Updates from Git

If you want to pull the updated repo from Git to your PC:

```bash
git pull
```

**Done**

## If i don't to add changes i made in local and want to pull dierectly from the git repo
```bash
git reset --hard
git pull origin master
```
this will delete all the local changes made in the pc and will add the fresh and updated repo from the git
