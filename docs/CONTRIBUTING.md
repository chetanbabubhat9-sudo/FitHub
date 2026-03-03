# Contributing Guide

Thank you for your interest in contributing to FitHub! This document outlines the process and standards for contributing to the project.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Branch Strategy](#branch-strategy)
- [Commit Message Convention](#commit-message-convention)
- [Code Style Guidelines](#code-style-guidelines)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Project Conventions](#project-conventions)

---

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/FitHub.git
   cd FitHub
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Set up environment variables** (see [SETUP.md](./SETUP.md))
5. **Create a new branch** for your work (see [Branch Strategy](#branch-strategy))

---

## Branch Strategy

Always create a new branch from `main` before making any changes. Never commit directly to `main`.

### Branch Naming Convention

```
<type>/<short-description>
```

| Type       | When to use                                         |
|------------|-----------------------------------------------------|
| `feature/` | Adding a new feature                                |
| `fix/`     | Fixing a bug                                        |
| `docs/`    | Documentation changes only                          |
| `style/`   | CSS/UI changes with no logic changes                |
| `refactor/`| Code restructuring without feature/bug changes      |
| `chore/`   | Dependency updates, config changes, build scripts   |

**Examples:**
```
feature/add-calorie-tracker
fix/login-redirect-loop
docs/update-api-reference
style/improve-dashboard-mobile-layout
```

---

## Commit Message Convention

Use the following format for all commit messages:

```
<type>: <short description>

[optional body explaining why the change was made]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `chore`, `test`

**Examples:**
```
feat: add calorie counter to diet-info page
fix: redirect to login when session expires on dashboard
docs: add API route documentation
style: improve BMI card layout on mobile screens
refactor: extract isLoggedIn middleware to separate file
chore: update mongoose to v8.2.0
```

---

## Code Style Guidelines

### JavaScript (Node.js / Express)

- Use `const` for variables that don't change, `let` for those that do; avoid `var`
- Use `async/await` instead of `.then()/.catch()` chains for async operations
- Always handle errors in async functions with `try/catch`
- Use meaningful variable and function names
- Keep route handlers short — move complex logic to helper functions or services

### EJS Templates

- Use partials for repeated sections (header, footer)
- Keep logic minimal inside templates — do data processing in route handlers
- Use consistent indentation (2 spaces)

### CSS

- One stylesheet per page (follow the existing naming convention, e.g. `workout.css`)
- Put shared/global styles in `style.css`
- Use class names that reflect their purpose (e.g. `.mainContent`, `.dropDownMenu`)

### File Uploads

- Never commit actual uploaded files to Git (the `public/images/uploads/` folder should be in `.gitignore`)

---

## Submitting a Pull Request

1. Ensure your branch is up-to-date with `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout your-branch
   git rebase main
   ```

2. Test your changes locally — make sure the application starts and the affected features work correctly.

3. Push your branch:
   ```bash
   git push origin your-branch
   ```

4. Open a Pull Request on GitHub:
   - Set the base branch to `main`
   - Write a clear **title** and **description** of what was changed and why
   - Reference any related issue numbers (e.g. `Closes #12`)
   - Add screenshots for UI changes

5. Await review from a team member. Address any requested changes.

---

## Reporting Bugs

Open a GitHub Issue with the following information:

- **Title:** Short description of the bug
- **Steps to reproduce:** Numbered steps to trigger the bug
- **Expected behavior:** What should happen
- **Actual behavior:** What actually happens
- **Environment:** Node.js version, OS, browser (if UI bug)
- **Screenshots:** If applicable

---

## Suggesting Features

Open a GitHub Issue with the `enhancement` label and include:

- **Problem:** What problem does this feature solve?
- **Proposed solution:** How should it work?
- **Alternatives considered:** Any other approaches you thought of?
- **Additional context:** Mockups, examples, references

---

## Project Conventions

| Convention              | Detail                                           |
|-------------------------|--------------------------------------------------|
| View engine             | EJS (`.ejs` files in `views/`)                   |
| Route definitions       | Always in `routes/index.js`                      |
| Mongoose models         | Defined in `routes/` (co-located with their use) |
| Static assets           | Always under `public/`                           |
| Partials                | Always in `views/partials/`                      |
| Auth check              | Always use `isLoggedIn` middleware on dashboard routes |
| Environment config      | Always use `.env` — never hardcode secrets       |
| Upload filenames        | Always use UUID — never use the original filename |
