---
name: web-design-guidelines
description: Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices".
metadata:
  author: vercel
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Web Interface Guidelines

Review files for compliance with Web Interface Guidelines.

## How It Works

1. Read the guidelines from `rules.md` in this directory.
2. Read the specified files (or prompt user for files/pattern)
3. Check against all rules in the guidelines.
4. Output findings in the terse `file:line` format.

## Usage

When asked to review UI:
1. Refer to `rules.md` for the list of rules.
2. Read the target files.
3. Apply the rules and report issues.
