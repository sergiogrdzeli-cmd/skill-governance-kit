# Contributing to Skill Governance Kit

Thank you for your interest in contributing! This document explains how to participate.

## Ways to Contribute

### 1. Report Issues
- Found a bug or inconsistency? Open an issue
- Have a question? Open a discussion

### 2. Suggest Improvements
- Use issue templates for new roles or skills
- Suggest documentation improvements

### 3. Submit Pull Requests
- Fix typos or clarify documentation
- Add new examples
- Improve templates
- Add validation scripts

## Contribution Guidelines

### What We Welcome

✅ New role definitions (with real trigger phrases)
✅ New skill examples (with tests)
✅ Improvements to templates
✅ Additional validation scripts
✅ Documentation clarifications
✅ Translations

### What We DON'T Accept

❌ **Copyrighted materials** — No copying from proprietary frameworks, books, or courses
❌ **Internal processes** — No real company-specific procedures or secrets
❌ **PII** — No personally identifiable information
❌ **Credentials** — No API keys, tokens, passwords, or secrets
❌ **Promotional content** — No marketing or vendor-specific advertising

## How to Submit a PR

### 1. Fork the Repository

Click "Fork" on GitHub to create your copy.

### 2. Create a Branch

```bash
git checkout -b feature/my-contribution
```

### 3. Make Your Changes

Follow the structure conventions:
- Roles go in `roles/`
- Skills go in `skills/<skill-name>/`
- Templates go in `templates/`

### 4. Run Validation

```bash
python scripts/validate_repo.py
```

### 5. Submit PR

Use the PR template and fill out all sections.

## Code of Conduct

### Be Respectful
- Use welcoming and inclusive language
- Be respectful of differing viewpoints
- Accept constructive criticism gracefully
- Focus on what's best for the community

### Be Collaborative
- Ask questions if unsure
- Help others learn
- Give credit where due

### Be Professional
- No harassment or discrimination
- No trolling or insulting comments
- No personal or political attacks

## Style Guide

### Markdown
- Use ATX-style headers (`#`, `##`, `###`)
- Include blank line before lists
- Use fenced code blocks with language tags

### YAML
- 2-space indentation
- Quote strings with special characters
- Use snake_case for keys

### File Names
- Use lowercase with hyphens: `my-skill-name`
- Roles: `<name>.role.md`
- Delegation: `<name>.delegation.yaml`

## Review Process

1. **Automated checks** — CI runs validation and linting
2. **Maintainer review** — At least one maintainer reviews
3. **Security check** — PRs touching security-related files get extra review
4. **Merge** — Squash and merge when approved

## Questions?

- Open a Discussion for general questions
- Open an Issue for bugs or specific suggestions
- Tag maintainers if urgent

---

By contributing, you agree that your contributions will be licensed under the
project's Apache 2.0 (code) and CC BY 4.0 (documentation) licenses.
