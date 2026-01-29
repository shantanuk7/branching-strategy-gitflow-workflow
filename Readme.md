# GitFlow workflow branching strategy

This repository is being used for learning the GitFlow branching workflow.
The project is a very simple Todo list application written in Java.

## About GitFlow workflow:

GitFlow is a structured branching model that defines multiple long-lived and short-lived branches to manage development, releases, and hotfixes in a controlled way.

### Main branches
- `main` — always reflects production-ready code  
- `develop` — integration branch for completed features

### Supporting branches
- `feature/*` — used to develop new features  
  - branched from: `develop`  
  - merged back into: `develop`

- `release/*` — used to prepare a new production release  
  - branched from: `develop`  
  - merged into: `main` and `develop`

- `hotfix/*` — used to quickly fix critical issues in production  
  - branched from: `main`  
  - merged into: `main` and `develop`

## Workflow summary

1. Developers create `feature/*` branches from `develop` to work on new functionality.
2. Completed features are merged back into `develop`.
3. When the codebase is ready for release, a `release/*` branch is created from `develop` for final testing and versioning.
4. After validation, the release branch is merged into `main` and tagged, then merged back into `develop`.
5. If a critical bug is found in production, a `hotfix/*` branch is created from `main`, fixed, and merged into both `main` and `develop`.

## When to use GitFlow

GitFlow is best suited for:
- teams that require strict release control
- projects with scheduled releases
- environments where production stability is critical

It supports CI/CD pipelines but is more complex than trunk-based development and can slow down continuous delivery if not carefully managed.
