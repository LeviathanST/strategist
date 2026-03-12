# Example Session: "I want to build a CLI tool for managing dotfiles"

> This shows how the strategist pipeline works in practice.

---

## Stage 1: CLARIFY

**User:** I want to build a CLI tool for managing dotfiles across machines.

**Strategist:**

| Field | Answer |
|---|---|
| Problem | Keeping dotfiles in sync across multiple machines is manual and error-prone |
| Who has this pain | Developers who use 2+ machines (work laptop, personal, servers) |
| Why now | Not urgent — this is a "scratching your own itch" project |
| Job-to-be-Done | "Keep my dev environment identical everywhere without thinking about it" |
| Current workaround | Git bare repo, GNU Stow, chezmoi, or manual symlinks |

**Hard truth:** This space is crowded. chezmoi has 13k+ stars and handles templating, secrets, and multi-OS. Before building, you need to answer: **what would yours do that chezmoi doesn't?**

**Next:** What specifically frustrates you about existing tools? That frustration IS your product.

---

## Stage 2: VALIDATE

**User:** chezmoi is too complex. I just want symlinks + git, nothing else.

**Strategist:**

| Assumption | Evidence | Risk if wrong |
|---|---|---|
| "Too complex" is a common complaint, not just mine | [B] — I feel this way but haven't checked | HIGH — if most people are fine with chezmoi, no market |
| Symlinks + git is sufficient for real workflows | [B] — works for me, untested for others | MEDIUM — edge cases (secrets, OS differences) may force complexity |
| People would switch from their current setup | [B] — switching cost is real | HIGH — dotfile setups are "set and forget" |

**Riskiest assumption:** That "too complex" is a widespread pain, not personal preference.

**Nano experiment:** Post in r/unixporn and r/commandline: "What frustrates you about your dotfile manager?" If <10 people say "too complex," this is a personal tool, not a product. That's fine — but know which one you're building.

**Next:** Run the nano experiment before writing any code. 1 hour of research > 1 week of building the wrong thing.

---

## Stage 3: SCOPE

**User:** Okay, it's a personal tool. I just want it for myself.

**Strategist:**

Good — that changes the calculus. Personal tool = optimize for YOUR workflow, ignore everyone else.

| In (must have) | Out (not now) | Kill (never) |
|---|---|---|
| Symlink creation from repo to $HOME | Multi-OS support | GUI |
| Git auto-commit on change | Templating/variables | Cloud sync |
| Single `dot sync` command | Secret management | Plugin system |
| | Package/brew install | |

**The ONE thing:** `dot sync` creates symlinks and commits changes. That's it.

**Next:** Can you ship this in a weekend? If yes, do it. If no, cut more.

---

## Stage 4: EXECUTE

| Step | Action | Done when... | Blocked by |
|---|---|---|---|
| 1 | Create repo with shell script `dot` | `dot sync` symlinks 3 test dotfiles | Nothing |
| 2 | Add `fswatch` trigger for auto-commit | Editing .zshrc auto-commits within 30s | Step 1 |
| 3 | Test on second machine (SSH to server) | `git pull && dot sync` works clean | Step 1 |
| 4 | Use it for 1 week, note friction | List of "I wish it did X" after 7 days | Step 3 |

**Feedback loop:** After 1 week, review the friction list. If it's empty, you're done. If it has items, run Stage 3 again on each one.

**What are you doing tomorrow morning?** Step 1. Write the shell script. Should take < 2 hours.
