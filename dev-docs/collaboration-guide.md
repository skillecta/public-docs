# Collaboration Guidelines

> **Disclaimer**  
> These are **guidelines** to help the team stay productive and consistent when collaborating on code.  
> They are not strict rules. Different organizations or projects may follow different processes and tools.  
> The goal here is clear communication, teamwork, and smooth reviews.  

---

## Issues

- GitHub Issues represent **tasks, bugs, or features**.  
- Typically, the **Team Lead (TL)** or manager creates issues in private repos.  
- If you find a **bug**, add it as an issue.  
- For new features/ideas: **discuss with the TL first** -  (ideas are encouraged)
- Assignment:
  - TL may assign you directly.  
  - If you are free, self-assign and **notify the TL (DM him/her)** - shows initiative.

**Conversations in Issues:**  
- Best place for clarifications, additional details, or proposed solutions.  
- Keeps the context visible for the whole team.  
- Use **@mentions** if you need someone’s immediate attention.  

---

## Branches

- Start work **only after you are assigned** to an issue.  
- Create a **branch linked to the issue**.  
  - A branch is your personal workspace to develop without touching `main`.  
- This avoids duplicate effort — the team knows you’re handling it.  

**Branch naming rules**:  
- If the work comes from an issue:  
  `<issue-number>-short-desc`  
  Example: `42-login-bug`  
- If there’s no issue:  
  `short-desc` (3–4 words max, hyphen-separated).  
- Keep names short and descriptive. **Don’t use your name or long sentences.**

---

## Draft Pull Requests (PRs)

- A **Draft PR** shows you’ve started working but it’s not ready for merging.  
- Why use it?
  - TL & team can **track progress**.  
  - Allows early feedback and discussion on your approach.  
  - Especially useful for larger tasks.
- Always **link the PR to its issue** (e.g., `Fixes #42` or `Closes #42`).  
- Add a **clear description** of what you’re doing.  
- Prefix the title with `[WIP]` to make it obvious and explicit that it’s work-in-progress.  

**Conversations in PRs:**  
- Related specifically to your **work and implementation**.  
- Mainly between you and the reviewer.  
- Keep the discussion technical and to the point.  

---

## Moving to Review

When your work is ready:

1. **Update the PR title & description** to be formal.  
2. **Request a reviewer** (usually the TL).  
3. Make sure there are **no merge conflicts** and your branch is up-to-date with `main` ( merge or rebase as needed, if other changes happened in the meantime). 
4. **Self-test thoroughly** before requesting review.  
   - The PR should contain only **related changes** to the issue. (make it meaningful and easy to review)
   - If small unrelated fixes are included, mention them in the description. 
5. Reviewer may approve or request changes.  
   - Resolve discussions before re-requesting review.  
6. After approval:  
   - Merge if complete 
     - choose to "Squash and merge" if your branch commits are messy.
     - choose "Rebase and merge" if your commits are clean and meaningful.
   - Or keep committing if you plan more before merge - just remember to re-request review. 

---

## Good Practices

- **Commits**:  
  - Keep them **small and meaningful**.  
  - Write clear, brief commit messages.  

- **Pull Requests**:  
  - Keep them **small to mid-sized** - easier to review, faster to approve.  
  - If an issue feels too large, **talk to your TL** about breaking it down.  

- **Communication**:  
  - Use **Issues** for clarifications and solution discussions.  
  - Use **PRs** for technical review conversations.  
  - Use **@mentions** when you need faster responses.  
  - For broader discussions, we have **team meetings** - GitHub is for clear communication of your work.  

---

## Pro Tips

- **Pull often** → Always pull (`git pull origin main`) before starting work for the day. This reduces merge conflicts later.  
- **Push regularly** → Don’t sit on a large pile of changes. Smaller, frequent pushes make your work easier to review and safer to merge.  
- **Your GitHub history is your track record** → Keep commits and PRs clean; they reflect your professionalism and growth as a developer.  
- **Keep commits small & clear** → Each commit should represent a meaningful change, with a short, descriptive message.  
- **Open Draft PRs early** → Even if incomplete, a draft PR tells the team you’re working on it and invites early feedback.  
- **Keep PRs small to mid-sized** → Easier for reviewers, faster approvals. Break down large tasks into smaller issues if needed.  
- **Rebase wisely** → 
  - Rebase keeps history linear and clean, but has trade-offs: 
  - Rebase rewrites commit history (changes commit hashes).  
  - This requires a **force push** and can disrupt others if they’re on the same branch.  
  - **Rule of thumb**: Rebase only if you are the **sole developer** on the branch. Otherwise, stick to merging.  
- **Screenshots for UI work** → If your change is UI-related, include a screenshot in your PR description for clarity.  
- **Read others’ PRs** → Reviewing teammates’ work helps you learn patterns, catch mistakes, and grow as a developer.  
- **Never commit directly to `main`** → Always use a branch + PR. This keeps the main branch stable.  
- **Don’t panic on mistakes** → Git can undo almost anything (`reset`, `revert`). If stuck, ask the TL instead of hiding errors.  


## Quick Recap

1. **Assign an issue** (or get it assigned).  
2. **Create a branch** (`<num>-short-desc`).  
3. **Open a Draft PR** (link issue, `[WIP]`).  
4. **Commit & push as you go** (keep it small and clean).  
5. **Mark ready for review**.  
6. **Reviewer feedback → update code**.  
7. **Approval → merge**. ✅  

---

# Other Resources
*These are extra resources; processes may differ slightly, but still useful.*

[![Tutorial on GitHub collaboration](https://img.youtube.com/vi/Q1kHG842HoI/hqdefault.jpg)](https://youtu.be/Q1kHG842HoI)

[![Draft PRs](https://img.youtube.com/vi/r_Oy3DPLWHU/hqdefault.jpg)](https://youtu.be/r_Oy3DPLWHU)

[![Pull Requests](https://img.youtube.com/vi/nCKdihvneS0/hqdefault.jpg)](https://youtu.be/nCKdihvneS0)
