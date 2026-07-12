# Git-Tanulas

## Project Overview

This repository is a learning workspace for practicing Git, GitHub, and AI-assisted software development workflows.

The goal of the project is not to build a single finished application yet. Instead, it serves as a practical environment for learning how modern software projects are created, changed, versioned, documented, reviewed, and improved over time.

Topics covered in this repository may include:

- Git basics and version control concepts
- GitHub repository management
- Branching, commits, pull requests, and collaboration
- Markdown documentation
- Working with AI coding assistants
- Building confidence with real development workflows

## Goals

The main goals of this repository are:

- Learn how Git tracks changes in a project
- Practice creating clear and meaningful commits
- Understand branches and merge workflows
- Use GitHub as a remote repository platform
- Write useful project documentation
- Experiment with AI-assisted development tools
- Build habits that support clean, understandable project history

## Repository Structure

Current structure:

```text
Git-Tanulas/
|-- README.md
`-- .git/
```

Planned structure as the repository grows:

```text
Git-Tanulas/
|-- README.md
|-- notes/
|   |-- git-basics.md
|   |-- github-workflow.md
|   `-- ai-assisted-development.md
|-- exercises/
|   |-- commits/
|   |-- branches/
|   `-- pull-requests/
`-- projects/
    `-- sample-project/
```

## Git Workflow

This repository can be used to practice a simple and professional Git workflow.

### 1. Check Project Status

```bash
git status
```

Use this command often to understand what has changed in the working directory.

### 2. Create or Edit Files

Make changes to documentation, notes, exercises, or sample project files.

### 3. Review Changes

```bash
git diff
```

Review the exact changes before committing.

### 4. Stage Changes

```bash
git add README.md
```

Or stage all changes:

```bash
git add .
```

### 5. Commit Changes

```bash
git commit -m "Add project README"
```

Commit messages should be short, clear, and describe the purpose of the change.

### 6. Push to GitHub

```bash
git push
```

Push local commits to the remote GitHub repository.

### 7. Work with Branches

Create a new branch for a change:

```bash
git switch -c feature/example-change
```

Merge changes back into the main branch after review and testing.

## Learning Roadmap

### Phase 1: Git Foundations

- Understand repositories, commits, and working directories
- Learn `git status`, `git add`, `git commit`, and `git log`
- Practice writing meaningful commit messages
- Learn how to inspect changes with `git diff`

### Phase 2: GitHub Basics

- Connect a local repository to GitHub
- Push and pull changes
- Understand remote repositories
- Learn how to view commits and files on GitHub

### Phase 3: Branching and Collaboration

- Create and switch branches
- Merge branches into `main`
- Resolve simple merge conflicts
- Understand pull requests and code review basics

### Phase 4: Documentation

- Write clear Markdown files
- Maintain a useful `README.md`
- Create learning notes and exercise summaries
- Document project decisions and workflows

### Phase 5: AI-Assisted Software Development

- Use AI tools to explain code and Git commands
- Ask AI assistants for implementation suggestions
- Review AI-generated code before accepting it
- Learn how to test, verify, and improve AI-assisted changes
- Develop responsible habits for using AI in software projects

## Future Plans

Possible future improvements for this repository:

- Add Git command reference notes
- Create step-by-step Git exercises
- Add examples of good and bad commit messages
- Practice branching and pull request workflows
- Build a small sample project inside the repository
- Add documentation about using AI coding assistants effectively
- Track learning progress with completed exercises
- Create troubleshooting notes for common Git problems

## License

No license has been selected yet. Add a license before sharing or reusing this repository in a broader public or collaborative context.

## VS Code

This repository is also managed with Visual Studio Code.
This line was added from the feature branch.