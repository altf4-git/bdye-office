# Bdye Office — Virtual Office Claude Skill

**Bdye Office** is a folder-backed virtual office environment skill for Claude. It transforms your chat session into an interactive, multi-agent virtual workspace where you can build an office, configure settings, assign specialized team roles, and dispatch tasks—while persisting all data directly inside a local folder ("the building").

---

## Key Features

* **Folder-Backed Persistence ("The Building"):** Unlike standard prompts that rely solely on chat memory, Bdye Office automatically creates and maintains a structured file system inside your selected local folder. All member records, configurations, task logs, and final deliverables are stored safely inside the building.
* **Specialized Multi-Agent Roles:** Manage a full virtual team with distinct responsibilities—from task delegation (`Manager`) and execution (`Coder`, `Designer`, `Writer`) to revisions (`Editor`) and final quality assurance (`Tester`, `Success`).
* **Slash-Command Driven:** Control your entire virtual workspace using intuitive, structured `/ofc` commands directly within the conversation.
* **Session-Independent Architecture (`NoUser`):** Designed to operate cleanly across environments without polluting personal user memory.

---

## Installation

1. **Download the Skill:**
   Download or clone the `SKILL.md` file from this repository.
2. **Add to Claude:**
   * **Claude Code / CLI:** Place `SKILL.md` inside a directory named `bdye-office` within your skills folder (e.g., `~/.claude/skills/bdye-office/SKILL.md` or `.claude/skills/bdye-office/SKILL.md`).
   * **Claude Desktop / Web:** Upload `SKILL.md` in your Skill/Project instructions settings.
3. **Launch:**
   Open a chat session and type `/ofc start`.

---

## Command Reference

### 1. Setup & Initialization
| Command | Description |
| :--- | :--- |
| `/ofc start` | Initializes the Bdye Office skill in the current chat session. |
| `/ofc createofc` | Creates a new virtual office baseline. |
| `/ofc manage` | Opens office management options and triggers **Initial Office Management**. |

> **Note:** You must complete **Initial Office Management** (selecting the office building folder) and add **at least 1 member** before the office can run tasks.

### 2. Member & Task Management
| Command | Description |
| :--- | :--- |
| `/ofc manage members` | Opens the member management menu. |
| `/ofc manage members add` | Adds a new member to the office by username and saves them to the building. |
| `/ofc manage members remove` | Removes an existing member from the office by username. |
| `/ofc manage members list` | Lists all active office members along with their assigned roles and permissions. |
| `/ofc manage members role` | Assigns or updates a member's role and in-office permissions. |
| `/ofc manage members role ready` | Quickly assigns preset/standard roles to office members. |
| `/ofc manage members command send` | Sends a specific task, project, or instruction to the **Manager** for execution. |

---

## Office Roles & Workflow

Bdye Office simulates a structured production pipeline using eight specialized roles:

* **Manager:** Leads office operations, breaks down incoming tasks, delegates work to members based on their specialty, and collects outputs.
* **ManagerSender:** Acts as the bridge between you and the office, forwarding your commands directly to the `Manager`.
* **Designer:** Handles visual assets, UI/UX concepts, graphics, and video preparation.
* **Coder:** Writes, structures, and implements technical code components.
* **Writer:** Drafts articles, documentation, copy, and written content.
* **Editor:** Handles revision requests. When you dislike part of an output, you inform the `Manager`, who passes it to the `Editor` for refinement before re-verifying with the `Tester`.
* **Tester:** Performs a thorough final quality check on all produced deliverables before approval.
* **Success:** Receives verified, approved outputs from the team and delivers the final result to you.

### How a Task Flows Through the Office
```text
User Command (/ofc manage members command send)
   └──▶ ManagerSender ──▶ Manager
                             ├──▶ Coder / Designer / Writer (Execution)
                             │         └──▶ Tester (Quality Check)
                             │                   ├──▶ [Needs Revision] ──▶ Editor ──▶ Tester
                             │                   └──▶ [Approved] ──▶ Success ──▶ Delivered to User
