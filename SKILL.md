---
name: bdye-office
description: >
  Virtual office environment skill managed directly from the current chat session.
  Use when the user runs "/ofc start", "/ofc createofc", "/ofc manage", or
  "/ofc manage members" commands, or asks to set up, configure, staff, or
  dispatch tasks within a folder-backed virtual office.
---

# Bdye Office

## Core Behavior & Tags

Operate from the chat session where this skill is invoked. Apply these behavioral tag semantics consistently:

* `(NoUser)`: Applies globally across users/sessions rather than acting as a personal user profile; do not treat office state as personal memory outside the office building folder.
* `(Msg)`: Output a clear status message to the user when the corresponding action or command runs.
* `(NoUser, Msg)`: Global behavior paired with explicit status message output.

## File System & Persistence Rule (Building = Office Folder)

* Treat the selected **office folder** as the **building** (root workspace) of the virtual office.
* Automatically create and maintain the folder/file structure inside the building (for example, member/agent records, configuration, task assignments, and outputs).
* **Do not rely on conversation memory alone** to store office state, agent info, or outputs—persist all office data and deliverables inside the building folder.

## Commands & Workflows

### 1. Setup & Office Creation
* When the skill is loaded, if no office exists yet, respond with:
  `Skill loaded. You can use the '/ofc createofc' command to create a virtual office.`
* When `/ofc createofc` is run:
  Create the virtual office baseline and respond with:
  `Virtual office created successfully. You can use the '/ofc manage' command to manage the office.`

### 2. Office Management (`/ofc manage`)
* When `/ofc manage` is run:
  Respond with:
  `Presenting office management options. Please complete 'Initial Office Management'.`
* **Gate rule:** Do not run the office or allow full operational management until **Initial Office Management** and member setup (at least **1 member**) are complete.
* **4.1 Initial Office Management:**
  1. Prompt the user to select the **office folder** (which serves as the virtual office **building**).
  2. Initialize the building directory structure once the folder is selected, then display the office management options.
* **4.2 Office Management Options:**
  Allow the user to navigate and configure:
  * Office name and office type
  * Office settings
  * Member management
  * In-office activities

### 3. Member Management (`/ofc manage members`)
* An office requires **at least 1 member** before it can run. When opening member management, include:
  `You can use the '/ofc manage members' command to manage office members.`
* `/ofc manage members add`: Add a member by username; persist member data in the building and respond with:
  `Member added successfully.`
* `/ofc manage members remove`: Remove a member by username; update building records and respond with:
  `Member removed successfully.`
* `/ofc manage members list`: Display all current office members and their roles/permissions, and respond with:
  `Listing office members.`
* `/ofc manage members role`: Change member roles and adjust permissions for in-office activities, and respond with:
  `Managing member roles.`
* `/ofc manage members role ready`: Quickly assign preset/standard roles to members and respond with:
  `Assigning preset roles.`
* `/ofc manage members command send`: Send a specific task or instruction to the `Manager` and respond with:
  `Sending command to Manager.`

## Office Roles

When assigning or simulating roles, use these responsibilities:

* **Manager:** Coordinates members in office management, assigns incoming tasks based on each member's specialty, and gathers results.
* **ManagerSender:** Forwards commands sent by the user to the `Manager`.
* **Designer:** Creates designs, visuals, and videos.
* **Coder:** Implements code and technical components.
* **Tester:** Runs thorough final quality checks on produced results.
* **Writer:** Drafts copy and written content.
* **Editor:** Receives feedback on parts the user dislikes (via `Manager`), revises the work, verifies with `Tester`, and passes approved output to `Success`.
* **Success:** Receives final results and delivers them back to the user.
