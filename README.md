# Bronze-Level AI Employee

An autonomous AI agent framework designed to function as a digital full-time employee. This system can perceive its environment, reason, plan, and act to complete tasks, leveraging a unique file-based state machine and a modular skill system.

## Features

- **Autonomous Task Processing**: The AI autonomously processes tasks from an `Inbox` directory, moving them through `In_Progress` and `Done` states.
- **Extensible Skill System**: Easily add new capabilities (skills) to the AI, such as posting to social media, generating reports, auditing logs, or managing the task vault itself.
- **Multi-modal Watchers**: The system can monitor various sources for new tasks, including the local filesystem, Gmail, and WhatsApp.
- **Web Dashboard**: A real-time web interface provides a comprehensive view of the AI's status, task queue, and logs.
- **Reasoning & Planning**: The AI can generate plans to tackle complex tasks and store them for execution.
- **Auditing and Logging**: All actions, decisions, and errors are logged for transparency and debugging.
- **Model-Context-Protocol (MCP)**: Integrates with external services like Odoo and Gmail via a dedicated Node.js-based subsystem, ensuring specialized and robust API interactions.

## Available Skills

The AI comes with a pre-built set of skills for reporting, social media management, and more. For a detailed description of each skill and its capabilities, please see the skills documentation.

- **[View Detailed Skill Descriptions](./SKILLS.md)**

## How It Works: The AI Employee Vault

The core of the AI's operation is the `AI_Employee_Vault`. This directory acts as the AI's brain and workspace, using the filesystem as a robust state machine.

- **`Inbox/`**: Place new tasks here (as `.md` files). The AI watches this folder for new work.
- **`In_Progress/`**: When the AI starts a task, it moves the file here.
- **`Done/`**: Completed tasks are moved here.
- **`Needs_Action/`**: For tasks that require human intervention or clarification.
- **`Pending_Approval/`**: Tasks that have been completed but require human approval before finalization.
- **`Rejected/`**: Tasks that were not approved.
- **`Plans/`**: The AI generates step-by-step plans for complex tasks and saves them here.
- **`Logs/`**: Contains detailed logs of the AI's operations.
- **`Briefings/`**: The AI generates daily summary briefings of its status and work.

## Getting Started

Follow these steps to set up and run your AI Employee.

### **1. Prerequisites**

- **Python 3.13+**
- **Node.js v18+** and npm

### **2. Clone the Repository**

```bash
git clone <your-repository-url>
cd Personal-AI-Employee
```

### **3. Configure Environment**

Copy the example environment file and fill in the necessary values.

```bash
cp .env.example .env
```

Now, edit the `.env` file with your specific configurations (e.g., API keys, paths).

### **4. Install Python Dependencies**

Install the required Python packages. For a full installation including optional watchers for Gmail and WhatsApp, use the `[all]` extra.

```bash
# Install core dependencies
pip install .

# Or, to install with all optional features
pip install ".[all]"
```

### **5. Install Node.js Dependencies for MCP**

The project uses a Model-Context-Protocol (MCP) system for interacting with external services. You need to install the dependencies for each MCP module.

```bash
# Install email MCP dependencies
cd src/mcp/email-mcp
npm install
cd ../../..

# Install Odoo MCP dependencies
cd src/mcp/odoo-mcp
npm install
cd ../../..
```

### **6. Run the AI Employee**

Once everything is installed and configured, you can start the AI Employee. The main script will launch the orchestrator, the watchers, and the web dashboard.

```bash
python run.py
```

## Usage

1.  **Give the AI a Task**: Create a new Markdown file (`.md`) in the `AI_Employee_Vault/Inbox` directory.
2.  **Describe the Task**: Inside the file, clearly describe the task you want the AI to perform. Be as specific as possible.
3.  **Monitor Progress**:
    -   Observe the file as it moves from `Inbox` to `In_Progress` and finally to `Done`.
    -   Open the web dashboard to see a real-time view of the task queue and system logs.

## The Web Dashboard

The integrated web dashboard provides a user-friendly interface to monitor the AI's activities. By default, it's accessible at `http://localhost:8000`.

It shows:
- The contents of the `Inbox`, `In_Progress`, and `Done` folders.
- System status and recent logs.
- The latest CEO briefing.

---

This `README.md` provides a solid foundation. You can expand it later with more details on specific skills, architecture, and contribution guidelines.
