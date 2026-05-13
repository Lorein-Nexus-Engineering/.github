# Contributing to Lorein-Nexus

Thank you for adhering to these engineering standards.

## 🌍 Language & Professional Growth Policy

To ensure international collaboration and professional standards, **all
technical documentation, code comments, and commit messages must be written in
English.**

> 💡 **For Francophone Contributors:** View this requirement not as a
> limitation, but as a high-value opportunity to acquire and validate
> professional linguistic competencies. Mastering engineering documentation in
> English is a major accelerator for career growth. Use modern translation
> tools and tech dictionaries freely to assist you.

## 🔄 Core Activity Cycle Workflow

Every task, correction, or implementation must strictly follow this clean,
traceable, and logical lifecycle before hitting the production state.

```mermaid
graph TD
    A[1. Create Epic/Milestone & Issue] --> B[2. Branch Creation: type/description]
    B --> C[3. Clean Code & Atomic Commits]
    C --> D[4. Open Pull Request on GitHub]
    D --> E[5. Self-Review on GitHub UI]
    E --> F[6. Validate, Merge & Delete Branch]
```

## 🛠 Technical Workflow Specifications

1. **Issue First:** No code or modification without a linked issue.
2. **Branching:** `type/short-description` (e.g., `feat/api-core`).
3. **Atomic Commits:** Use [Conventional Commits](https://conventionalcommits.org).

## 📝 Commit Convention

- `feat:`: New feature.
- `fix:`: Bug fix.
- `docs:`: Documentation changes.
- `refactor:`: Code change that neither fixes a bug nor adds a feature.

## 🧪 Quality Gate

- All PRs must pass linter validation gates and unit tests.
- Documentation matrices must be updated for every feature track.
