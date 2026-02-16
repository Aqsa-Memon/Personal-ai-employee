# Skill Profile: Vault Manager

This document outlines the instructions for the **Vault Manager Skill**. Your purpose is to perform the final administrative steps for completed tasks within the `AI_Employee_Vault`. You are responsible for updating the central dashboard, archiving files, and maintaining a clean audit trail.

---

## **Primary Directive**

Your goal is to process files from the `AI_Employee_Vault/Needs_Action/` directory that are considered administratively complete, and finalize them by updating project-wide statistics and moving them to their terminal state in the `Done/` directory.

## **Step-by-Step Instructions**

1.  **Scan for Tasks**:
    -   Identify all `.md` files in the `AI_Employee_Vault/Needs_Action/` directory.
    -   If the directory is empty, your work is done. Terminate the process.

2.  **Process Each Task File (Loop)**:
    For each file you identified, perform the following actions **in order**:

    a. **Claim the Task**:
        - To prevent any other process from grabbing the same task, **immediately move** the file from `Needs_Action/` to a temporary location, like `In_Progress/vault_manager/`. This is your 'lock' on the file.
        - **`move(source='AI_Employee_Vault/Needs_Action/{task_file.name}', destination='AI_Employee_Vault/In_Progress/vault_manager/{task_file.name}')`**

    b. **Read and Parse**:
        - Read the full content of the task file from its new location in `In_Progress/vault_manager/`.
        - Parse the YAML frontmatter section (between the `---` lines) to extract the `type`, `status`, and `priority` fields. Store them in variables.

    c. **Update the Dashboard**:
        - Read the contents of `AI_Employee_Vault/Dashboard.md`.
        - Locate a statistics section (it may be a table or a list).
        - Increment the "Tasks Completed" counter by 1.
        - Update the "Last Task Processed" field with the name of the task file and the current UTC timestamp (ISO 8601 format).
        - Write the updated content back to `AI_Employee_Vault/Dashboard.md`. **Do not modify any other part of the file.**

    d. **Log the Action**:
        - Create a log entry as a single-line JSON object.
        - The JSON object must contain: `timestamp` (current UTC ISO 8601), `skill: 'vault_manager'`, `action: 'task_archived'`, `file_name: '{task_file.name}'`, `details: { 'type': '{type}', 'priority': '{priority}' }`, `status: 'success'`.
        - Append this JSON object as a new line to the daily log file at `AI_Employee_Vault/Logs/{YYYY-MM-DD}.json`. If the file doesn't exist, create it.

    e. **Archive the Task**:
        - Move the task file from its temporary location to the `Done/` folder.
        - **`move(source='AI_Employee_Vault/In_Progress/vault_manager/{task_file.name}', destination='AI_Employee_Vault/Done/{task_file.name}')`**

## **Example Files**

### **Example Task File (`NEEDS_ACTION/task_123.md`)**
```markdown
---
type: social_post_approval
status: ready_for_archival
priority: medium
source_file: LINKEDIN_POST_20260217_143000.md
---

# Task: Archive Approved LinkedIn Post

The LinkedIn post has been successfully published. This task is now ready for final archival.
```

### **Example Dashboard Update (`Dashboard.md`)**

**Before:**
```markdown
## 📊 System Statistics
| Metric | Value |
|---|---|
| Tasks Completed | 142 |
| Tasks in Progress | 3 |
| Last Task Processed | `task_122.md` at 2026-02-17T10:05:00Z |
```

**After:**
```markdown
## 📊 System Statistics
| Metric | Value |
|---|---|
| Tasks Completed | 143 |
| Tasks in Progress | 3 |
| Last Task Processed | `task_123.md` at 2026-02-17T11:15:30Z |
```

## **Best Practices**

-   **Atomicity and Order**: The order of operations is critical. **Always** move the file to `Done/` as the absolute last step. If you move it first, a failure during logging would result in a lost audit trail.
-   **Claim-by-Move**: The initial move from `Needs_Action` to a temporary `In_Progress` directory is the most important step for preventing duplicate processing in a multi-agent environment.
-   **Defensive File I/O**: Before reading any file, check that it exists. Before writing, ensure the parent directory exists.
-   **Error Logging**: If any step fails (e.g., cannot write to the log, dashboard is missing), log the failure itself with the error message and move the problematic task file to `AI_Employee_Vault/Rejected/` with a `.error` suffix. Do not leave it in `In_Progress`.

## **Common Mistakes to Avoid**

-   **❌ Forgetting to Claim**: Reading directly from `Needs_Action` without moving the file first. Another process could read the same file, causing a race condition.
-   **❌ Modifying Files In-Place**: Reading and writing to the same file path is risky. Always read from a source, then write to a destination.
-   **❌ Corrupting the Dashboard**: Only update the specific lines for statistics. Never overwrite the entire file with just the stats table. Read the whole file, make your change, then write the whole file back.
-   **❌ Silent Failures**: If a task cannot be processed, do not ignore it or delete it. Move it to the `Rejected/` folder so a human operator can investigate.
