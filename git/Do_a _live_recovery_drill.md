🔥 **Live Git Recovery Drill** — this is exactly what senior engineers and team leads must handle under pressure.

Below is a **step-by-step “panic scenario”**.
Follow it **line by line** and you’ll learn how to recover *lost commits, broken branches, and force-push disasters*.

---

# 🚨 Live Git Recovery Drill (Hands-On)

## 🧪 SCENARIO

A teammate **force-pushed to `develop`** and:

* Your commits are gone
* CI is broken
* Team is panicking

Your job: **recover everything safely**.

---

## 🔹 STEP 1: STOP & FREEZE

❌ Do **NOT** pull, rebase, or push
❌ Do **NOT** panic-push

✅ First rule: **freeze the repo**

---

## 🔍 STEP 2: Inspect Current Damage

```bash
git status
git log --oneline --decorate --graph -10
```

Ask:

* What commits exist?
* What is missing?

---

## 🧠 STEP 3: Use `git reflog` (TIME MACHINE)

```bash
git reflog
```

Example output:

```
a1b2c3d HEAD@{0}: reset: moving to HEAD~3
f9e8d7c HEAD@{1}: commit: feat(auth): add login
9a8b7c6 HEAD@{2}: commit: fix(api): handle timeout
```

🎯 **THIS IS THE KEY**

* Reflog tracks **everything**, even deleted commits

---

## 🔄 STEP 4: Recover Lost Commits

### Option A: Restore branch to safe state

```bash
git reset --hard f9e8d7c
```

### Option B: Create rescue branch (SAFER)

```bash
git checkout -b rescue-branch f9e8d7c
```

✔ Always prefer **rescue branch**

---

## 🧪 STEP 5: Verify Code Integrity

```bash
npm test
npm run build
```

✔ Tests pass?
✔ App runs?

---

## 🚀 STEP 6: Restore Remote Branch Safely

```bash
git push origin rescue-branch
```

Create PR:

* Base: `develop`
* Compare: `rescue-branch`
* Explain incident clearly

---

## 🛡️ STEP 7: Safe Force Push (ONLY IF ALLOWED)

If team lead approves:

```bash
git push --force-with-lease origin rescue-branch:develop
```

⚠️ **NEVER use `--force`**

---

## 🔁 STEP 8: Sync Everyone

Tell team:

```bash
git fetch origin
git checkout develop
git reset --hard origin/develop
```

---

## ☠️ BONUS DISASTER: Bad Rebase Gone Wrong

You rebased and everything broke.

### Recovery:

```bash
git reflog
git reset --hard HEAD@{3}
```

---

## ☠️ BONUS DISASTER: Deleted Branch

```bash
git branch -a
git reflog
git checkout -b recovered-branch <hash>
```

---

## 🧠 Recovery Decision Tree

| Situation         | Action               |
| ----------------- | -------------------- |
| Lost commits      | `git reflog`         |
| Broken history    | rescue branch        |
| Bad rebase        | reset via reflog     |
| Force push needed | `--force-with-lease` |
| Unsure            | DO NOT PUSH          |

---

## 🧯 POST-MORTEM (Very Important)

After recovery:

1. Protect branches
2. Restrict force push
3. Require PRs
4. Enable CI
5. Add CODEOWNERS

---

## 🎯 SKILLS YOU JUST MASTERED

✅ Git reflog recovery
✅ Disaster damage control
✅ Safe force pushing
✅ Team coordination under pressure

---

## 🧠 Final Rule (Memorize This)

> **If commits existed, Git can recover them.**

---

## 🚀 Want Next?

I can:

* Simulate **monorepo meltdown**
* Run a **timed Git recovery test**
* Do **Git interview live coding**
* Build a **team Git incident playbook**

Say the word 🔥
