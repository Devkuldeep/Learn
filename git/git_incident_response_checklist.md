🔥 **Git Incident Response Checklist**
*A calm, step-by-step guide for when things go wrong*

You can print this, keep it in your repo, or paste it into your **Team Git Playbook**.

---

# 🚨 Git Incident Response Checklist (IR-GIT-001)

## 🎯 Purpose

* Minimize damage
* Recover safely
* Prevent recurrence
* Keep the team aligned under pressure

---

## 🟥 PHASE 1: Detect & Contain (FIRST 5 MINUTES)

### 1️⃣ Confirm the Incident

Identify what happened:

* ☐ Force push to shared branch
* ☐ Missing commits
* ☐ Broken CI/CD
* ☐ Bad production deploy
* ☐ Corrupted history

📌 Record:

* Time of incident
* Branch affected
* Last known good commit

---

### 2️⃣ Freeze the Repo

🚫 Tell the team:

> “STOP pushing/pulling until further notice”

Actions:

* ☐ Pause deployments
* ☐ Lock protected branches (if possible)
* ☐ Assign one responder (Git lead)

---

## 🟧 PHASE 2: Assess Damage (10–15 MINUTES)

### 3️⃣ Inspect Repository State

```bash
git status
git log --oneline --graph --decorate -20
```

Checklist:

* ☐ Which commits are missing?
* ☐ Is `main` / `develop` affected?
* ☐ CI/CD status?

---

### 4️⃣ Use Git Time Machine (CRITICAL)

```bash
git reflog
```

Checklist:

* ☐ Locate lost commits
* ☐ Identify last safe HEAD
* ☐ Copy commit hashes somewhere safe

---

## 🟨 PHASE 3: Recover Safely (15–30 MINUTES)

### 5️⃣ Create a Rescue Branch (DO NOT SKIP)

```bash
git checkout -b rescue/<incident-id> <safe-hash>
```

Checklist:

* ☐ Rescue branch created
* ☐ No force push yet
* ☐ Code matches expected state

---

### 6️⃣ Verify Integrity

```bash
npm test
npm run build
```

Checklist:

* ☐ Tests pass
* ☐ App runs locally
* ☐ No unexpected diffs

---

## 🟩 PHASE 4: Restore Remote (WITH APPROVAL)

### 7️⃣ Choose Restore Method

#### Option A (Preferred): PR-Based Restore

```bash
git push origin rescue/<incident-id>
```

* ☐ Open PR → target affected branch
* ☐ Explain incident clearly

#### Option B (Emergency Only): Safe Force Push

```bash
git push --force-with-lease origin rescue/<incident-id>:develop
```

⚠️ Requires:

* ☐ Team lead approval
* ☐ Team notified
* ☐ Incident logged

---

### 8️⃣ Sync the Team

Send instructions:

```bash
git fetch origin
git checkout develop
git reset --hard origin/develop
```

Checklist:

* ☐ Everyone synced
* ☐ No local conflicts
* ☐ CI green again

---

## 🟦 PHASE 5: Production Check (If Impacted)

### 9️⃣ Validate Deployment

* ☐ Correct version deployed
* ☐ Health checks passing
* ☐ Monitoring normal

Rollback if needed:

```bash
kubectl rollout undo deployment/myapp -n production
```

---

## 🟪 PHASE 6: Post-Incident Review (REQUIRED)

### 🔍 Incident Report

Document:

* What happened?
* Why it happened?
* Impact duration
* Commits affected

---

### 🛡 Prevention Actions

Add or enforce:

* ☐ Branch protection rules
* ☐ Disable force push
* ☐ Required PR reviews
* ☐ CI required checks
* ☐ Training / documentation update

---

## 📣 Communication Template

**Internal Message**

> Incident identified on `develop`.
> Recovery in progress via rescue branch.
> Do not push/pull until further notice.

**Resolution Message**

> Incident resolved. Repo restored to commit `<hash>`.
> You may now sync your branches.

---

## 🧠 Golden Rules (Memorize These)

✔ Never panic-push
✔ Reflog never lies
✔ Rescue branch first
✔ Force push is last resort
✔ Communicate constantly

---

## 🧪 Quarterly Drill (Recommended)

* Simulate lost commits
* Practice reflog recovery
* Time-boxed recovery (30 min)
* Review lessons learned

---

## 🏁 Final Principle

> **Incidents don’t destroy teams — bad responses do.**

---

If you want, I can:

* Turn this into a **one-page PDF**
* Create a **Slack incident bot script**
* Add **severity levels (SEV-1/2/3)**
* Customize for **monorepos or large orgs**

Just tell me 👍
