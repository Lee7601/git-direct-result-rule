# Git Skill: The Direct-Result Rule (Anti-Overengineering Workflow)

A practical guide to optimizing time and eliminating technical looping ("the over-engineering trap") when accessing documentation, source code, and managing projects.

## 📌 The Pain Point
Many Git beginners get stuck for hours in complex PowerShell/Terminal commands, authentication errors, SSH Key issues, or Personal Access Tokens... just to do one simple thing: **Download public documentation to read**. 
This "Technical Ivory Tower" syndrome wastes valuable time, causes frustration, and reduces project operational efficiency.

---

## 🛠️ The Core Ruleset

To eliminate looping and over-engineering habits, strictly apply this **3-Step Strategy** in any operational project:

### Rule 1: Cap the Failure Threshold (Rule of 2)
* **Definition:** For any technical method, if an error occurs for the **second time**, STOP IMMEDIATELY. Do not add more steps to "fix the fix".
* **Application:** If the `git clone` command throws an authentication error twice, cut your losses immediately and switch to an alternative solution.

### Rule 2: Prioritize Raw Solutions (MVP - Minimum Viable Product)
* **Definition:** Always look for the lowest-resource and fewest-intermediary way to achieve the result first, rather than forcing a "technically proper" but complex method.
* **Application:** 
  * *Raw Way (High Efficiency):* Go straight to the web browser, click the green **Code** button -> Select **Download ZIP** (Takes 10 seconds).
  * *Refined Way (Complex):* Configure Git Credentials, Tokens, SSH... (Takes 1 hour if it fails).
  * *In Operations:* The system must run first at all costs; automation comes later.

### Rule 3: Pre-flight Check (Live-Check)
* **Definition:** Before proposing a solution or sharing a repository link with your team, the manager/AI must **verify the actual live status** of that resource. Never assume or make promises based on unverified theory.

---

## 💡 Quick Reference for Project & Operations Managers

| Your Goal | Fastest Solution (Recommended) | When to use Git Commands? |
| :--- | :--- | :--- |
| **Need documents immediately** | Click **Download ZIP** on the web page. | Not needed. |
| **Save for later reference** | Click the **Star ⭐️** button on GitHub. | Not needed. |
| **Edit or contribute to team code** | Use **Download ZIP** to test edits first. | Only use `git clone` when the company's access system is 100% pre-configured by IT. |

---
*This skill was distilled from a real-world workflow experience between an Engine Engineer & an AI Assistant.*
