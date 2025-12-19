🔥 **Team Git Playbook**
*A practical, copy-paste-ready guide for teams to work safely, cleanly, and at scale*

---

# 📘 Team Git Playbook (Professional Standard)

## 🎯 Purpose

This playbook defines **how our team uses Git & GitHub** to:

* Avoid conflicts
* Ship safely
* Recover quickly from mistakes
* Keep history clean and readable

---

## 🧭 1. Branching Strategy (Required)

### Protected Branches

| Branch      | Purpose     | Rules             |
| ----------- | ----------- | ----------------- |
| `main`      | Production  | No direct commits |
| `develop`   | Integration | PR only           |
| `feature/*` | New work    | Rebase allowed    |
| `hotfix/*`  | Prod fixes  | Fast merge        |

---

### Branch Naming

```
feature/login-validation
bugfix/cart-total
hotfix/auth-crash
chore/update-deps
```

---

## ✍️ 2. Commit Standards

### Commit Message Format

```
type(scope): short summary

Optional body
```

### Allowed Types

* feat
* fix
* refactor
* chore
* test
* docs

✅ Good:

```
feat(auth): add token refresh
```

❌ Bad:

```
update stuff
```

---

## 🔀 3. Daily Developer Workflow

### Start of Day

```bash
git checkout develop
git pull --rebase origin develop
```

### New Feature

```bash
git checkout -b feature/my-task
```

### Before Push

```bash
git fetch origin
git rebase origin/develop
npm test
```

---

## 🔍 4. Pull Request Rules

### PR Requirements

✔ Small, focused PRs
✔ Clear description
✔ Linked issue
✔ Tests passing
✔ At least 1 reviewer

### PR Title Format

```
feat(auth): support refresh tokens
```

---

## 👀 5. Code Review Checklist

Reviewers must check:

* Logic correctness
* Edge cases
* Naming & readability
* Test coverage
* No unrelated changes

---

## 🧹 6. History Management

### Feature Branch Cleanup

```bash
git rebase -i origin/develop
```

✔ Squash commits
✔ Remove noise commits

### After Merge

```bash
git branch -d feature/my-task
git push origin --delete feature/my-task
```

---

## 🧯 7. Conflict Resolution Policy

### When Conflict Happens

1. Stop
2. Understand intent
3. Fix manually
4. Run tests
5. Commit clearly

### Abort Options

```bash
git merge --abort
git rebase --abort
```

---

## 🚨 8. Emergency Recovery Playbook

### Lost Commits

```bash
git reflog
git checkout -b rescue <hash>
```

### Bad Force Push

```bash
git reset --hard <safe-hash>
git push --force-with-lease
```

---

## 🛡️ 9. Safety Rules (NON-NEGOTIABLE)

❌ No force push to shared branches
❌ No direct commits to `main`
❌ No massive PRs

✅ Use PRs
✅ Use CI
✅ Communicate changes

---

## 🧰 10. Tooling Standards

### Required

* Prettier
* ESLint
* EditorConfig
* CI checks

### Optional

* Husky (Git hooks)
* Commitlint

---

## 👥 11. Ownership & Responsibility

### CODEOWNERS Example

```
/auth/     @auth-team
/config/   @devops
```

---

## 🔁 12. Hotfix Procedure

```bash
git checkout main
git checkout -b hotfix/issue-name
```

After merge:

```bash
git checkout develop
git merge main
```

---

## 📦 13. Releases & Versioning

* Semantic Versioning
* Tag every release

```bash
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin --tags
```

---

## 🧠 14. Communication Rules

✔ Announce large refactors
✔ Declare shared file edits
✔ Update tickets regularly

---

## 📋 15. Onboarding Checklist

New dev must:
✔ Read this playbook
✔ Clone repo
✔ Make sample PR
✔ Resolve mock conflict

---

## 🏁 Final Team Principle

> **Git discipline = team velocity**

---

## 🚀 Want Enhancements?

I can:

* Turn this into a **PDF / Markdown doc**
* Customize for **startup vs enterprise**
* Add **CI/CD & GitHub Actions**
* Create a **Git incident response checklist**

Tell me how you want to use this playbook and I’ll tailor it 🔥
