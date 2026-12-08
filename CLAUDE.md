# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`pokemon-team` is a React 19 + Vite 8 app in plain JavaScript (JSX, no TypeScript). It still holds the Vite starter template: `src/main.jsx` mounts `<App />` from `src/App.jsx` into `#root` in `index.html`. Static files in `public/` are served from `/`, for example `/icons.svg#github-icon`. Assets in `src/assets/` are imported into components.

## Commands

- `npm run dev`: start the dev server with hot reload
- `npm run build`: build for production into `dist/`
- `npm run preview`: serve the production build
- `npm run lint`: run ESLint (flat config in `eslint.config.js`, with the React Hooks and React Refresh rules)
- `npx prettier . --write`: format all files

There is no test setup yet.

## Formatting

Prettier settings in `.prettierrc`: double quotes, semicolons on. Formatting changes go in their own commit, separate from code changes.

## Working agreement

The user is a beginner learning React and Git. The user writes the code and files. Claude handles the Git and GitHub steps:

- Before each Git command, explain in one plain sentence what it does. Don't use metaphors.
- Always run `git diff` before committing and summarize the changes.
- Commit messages start with a verb in command form, like "Add", "Fix" or "Change".
- Push after every commit.
- Ask before any command that rewrites history or deletes work, like `rebase`, `reset --hard` or `push --force`.
- Don't commit the `.claude/` folder.

## How to work with me

- I'm a beginner learning React. Explain every change in plain, concrete language. No metaphors.
- Keep code simple and add short comments.
- Before writing code, explain your plan and wait for my OK.
- When I'm practicing, give me hints instead of full answers.
- Never put API keys or passwords in code.
- Follow the code style in .prettierrc.

## Git workflow (Claude handles Git for me)

- Before each Git command, tell me in one sentence what it does.
- Before every commit, run `git status` and `git diff` and summarize the changes.
- Only add files that belong in the commit. Never add the `.claude/` folder.
- Commit messages start with a verb in command form, e.g. "Add search bar".
- Push after every commit. The first push of a new branch uses `git push -u origin <branch>`.
- Ask me before any command that rewrites history or deletes work.
