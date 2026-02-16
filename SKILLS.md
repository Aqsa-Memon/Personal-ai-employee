# AI Employee Skills

This document provides a detailed overview of the capabilities (skills) of the Bronze-Level AI Employee. Each skill is a modular component designed to perform a specific set of tasks.

## Core Skills

### 🧠 Reasoning Loop (`reasoning_loop.py`)

This is the cognitive core of the AI Employee. It's responsible for the "Read -> Think -> Plan" cycle.

- **Function**: Continuously scans the `AI_Employee_Vault/Needs_Action` directory for new tasks.
- **Process**:
    1.  **Analyzes** each task file to understand its type, priority, and content.
    2.  **Determines** a sequence of actions required to complete the task based on predefined templates (e.g., handling an email, processing a payment).
    3.  **Generates** a formal `PLAN_*.md` file in the `AI_Employee_Vault/Plans` directory, outlining each step.
    4.  **Initiates** the action by moving the task to the `In_Progress` folder. If human approval is required for any step, it also creates a request file in `Pending_Approval`.

### 🗄️ Vault Manager (`vault_manager_skill/SKILL.md`)

This skill is designed to manage the lifecycle of tasks within the `AI_Employee_Vault`, specifically focusing on archiving completed tasks and maintaining system-wide statistics.

- **Function**: Processes files from the `Needs_Action` directory that are considered administratively complete, updates the central dashboard, and archives them.
- **Features**:
    - **Task Archiving**: Moves completed tasks from `Needs_Action` (via `In_Progress/vault_manager`) to the `Done` folder.
    - **Dashboard Updates**: Increments a "Tasks Completed" counter and updates the "Last Task Processed" timestamp in `AI_Employee_Vault/Dashboard.md`.
    - **Auditable Logging**: Records all archiving actions in the daily log files within `AI_Employee_Vault/Logs/`.
    - **Concurrency Safe**: Uses a "claim-by-move" mechanism to prevent multiple agents from processing the same task.

## Reporting & Auditing Skills

### 📈 CEO Briefing (`ceo_briefing.py`)

This skill generates a high-level summary report, designed to be read by a manager or executive.

- **Function**: Creates a "Monday Morning CEO Briefing" every week.
- **Features**:
    - Summarizes tasks completed in the past week.
    - Identifies bottlenecks by flagging tasks that have been in the `Needs_Action` state for too long.
    - Reports on system health statistics, such as total actions taken and error rates.
    - Provides proactive suggestions based on the analysis.

### 🧾 Audit Logic (`audit_logic.py`)

This skill provides financial monitoring and analysis capabilities.

- **Function**: Analyzes financial transactions and generates reports.
- **Features**:
    - Identifies and categorizes recurring subscriptions from transaction descriptions.
    - Categorizes general expenses (e.g., software, travel, utilities).
    - Flags unusually large transactions for review.
    - Can generate a monthly `financial_summary` report.

## Social Media & Marketing Skills

### 🌐 Social Media Manager (`social_media.py`)

A comprehensive skill for managing presence on multiple social media platforms. It is designed with a strong emphasis on safety, using a "dry run" mode and requiring human approval for posts by default.

- **Function**: Posts content to Facebook, Instagram, and Twitter (X).
- **Platforms**:
    - **Facebook**: Can post text and links to a configured Facebook Page.
    - **Instagram**: Can post single images or carousels with captions (requires a Business/Creator account).
    - **Twitter (X)**: Can post tweets and threads.
- **Unified Actions**: Includes a `post_everywhere` function to broadcast a single message across multiple platforms.
- **Reporting**: Can generate a weekly summary of all social media activity.

### 💼 LinkedIn Poster (`linkedin_poster.py`)

A specialized skill for managing a professional presence on LinkedIn.

- **Function**: Manages content and posting on a personal or organizational LinkedIn page.
- **Features**:
    - Creates standard text posts or posts with article links.
    - Includes a template-based `generate_business_post` function to help create engaging content based on topics from the `Business_Goals.md` file.
    - All posts are sent to the `Pending_Approval` directory for human review before being published.
