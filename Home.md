## Open Agent Studio: No-Code RPA Platform Documentation

This repository contains the documentation for **Open Agent Studio**, a revolutionary no-code platform for building Robotic Process Automation (RPA) agents. 

**Open Agent Studio Website**: [Link to your website]
**Download Open Agent Studio**: [Link to download page]

### Table of Contents

1. [Introduction](#introduction)
2. [Key Features](#key-features)
3. [No-Code Automation Workflow](#no-code-automation-workflow)
4. [Node Descriptions](#node-descriptions)
5. [Getting Started](#getting-started)
6. [Advanced Features](#advanced-features)
7. [Example Use Cases](#example-use-cases)

---

### Introduction

Traditional RPA tools rely heavily on code selectors and computer vision to interact with websites. These selectors are brittle and break whenever the target website updates its design, requiring manual code adjustments. 

Open Agent Studio eliminates this issue by using Large Language Models (LLMs) to interpret **semantic targets**. This allows you to describe what you want to automate in simple English. For example, instead of writing complex code to click a specific button, you can tell Open Agent Studio to "click the button that says 'Submit'".

This approach enables robust and adaptable automations that withstand website design changes, making your agents significantly more efficient and reliable.

### Key Features

Open Agent Studio offers a comprehensive suite of features to empower anyone, regardless of their technical skills, to build powerful RPAs.

#### 2.1 Semantic Targeting

- Define actions and targets using plain English commands.
- Eliminate the need for complex code selectors.
- **Examples**:
    - "Click the button labeled 'Login'"
    - "Extract the text from the table header" 
    - "Enter '{{my_variable}}' into the search field"

#### 2.2 Node-Based Visual Workflow

- Build automations through an intuitive drag-and-drop interface.
- Utilize various node types representing distinct actions like clicks, keypresses, data extraction, data processing, and web interactions.
- Connect nodes to define the flow and logic of your automation.

#### 2.3 Pre-Built Node Library

Access a library of commonly used nodes for:

- **Mouse actions**: Move, click, drag
- **Keyboard input**: Keypress, write text
- **Web scraping**: Extract data from websites
- **Data manipulation**: Assign variables, perform calculations
- **System interactions**: Open programs, run scripts
- **GPT-4 integration**: Generate text, process data
- **Integrations with external services**: Google Sheets, email
- **Python code execution**: For custom logic
- **OCR**: For extracting text from images

#### 2.4 LLMs for Enhanced Understanding

- Understand your semantic targets and translate them into specific actions.
- Dynamically adapt to website changes.
- Automate tasks on websites without building custom selectors for each element.

#### 2.5 Variables and Data Management

- Define variables to store data and dynamically use it throughout your automation.
- Manage data from various sources, including web scraping, files (PDF, Docx, CSV, Excel), and API calls.

#### 2.6 Scheduling and Triggers

- Schedule your agents to run automatically at specific times or intervals using a visual cron scheduler.
- Trigger agents based on:
    - Scheduled events (specific times, intervals)
    - Emails (specific content, sender)
    - Webhooks (external triggers from other applications)
    - SMS messages (specific content, sender)
    - Phone calls (initiate automations based on voice prompts)
    - Semantic Triggers (initiate automations based on specific screen states)

#### 2.7 Agent Sharing and Community

- Upload your completed agents to the Cheat Layer community to share with others.
- Access a library of pre-built agents for various tasks, saving you development time.

#### 2.8 Error Handling and Logging

- Built-in mechanisms for error handling and automated re-attempts on failed tasks.
- Detailed logs provide insights into your agent's performance and help debug issues.

#### 2.9 Multi-Platform Support

- Build agents that can function across various operating systems, including Windows and macOS.

### No-Code Automation Workflow

1. **Define Your Goal**: Start by clearly defining what you want to automate using plain English.
2. **Build Your Workflow**: Drag and drop nodes from the library onto the canvas. Connect them to define the flow of actions.
3. **Configure Actions**: Configure each node with specific parameters using the properties panel. Use semantic targets for actions involving websites.
4. **Manage Data**: Define variables and utilize nodes like "Add Data" to import data from files for use in your automation.
5. **Test and Debug**: Execute your agent and review the logs to identify and debug any issues.
6. **Schedule or Trigger**: Configure schedule or triggers to automate the execution of your agent.
7. **Share Your Agent**: Contribute your completed agent to the Cheat Layer community to share with others.

### Node Descriptions

Please refer to the individual node documentation files for a detailed explanation of each node type:

- [Start Node](/docs/nodes/start-node.md)
- [Move Mouse](/docs/nodes/move-mouse.md)
- [Click](/docs/nodes/click.md)
- [Keypress](/docs/nodes/keypress.md)
- ... (Add documentation for all nodes) 

### Getting Started

To begin building your first no-code agent, follow these steps:

1. Visit the [Cheat Layer website](link to your website) and download Open Agent Studio.
2. Once installed, run the application and log in using your Cheat Layer account.
3. Familiarize yourself with the node library and start building your automation workflow.
4. Refer to the detailed documentation provided within the platform for specific node configurations and best practices.

### Advanced Features

Open Agent Studio provides a number of advanced features for building sophisticated and robust automations.

#### 6.1 Looping

- Implement looping mechanisms to iteratively execute actions on multiple targets. 
- **Loop Total Runs**: Executes a section of the workflow a predetermined number of times.
- **Loop Node Runs**: Executes a section of the workflow based on the number of times a specific node has executed. 
    - Useful for processing lists of data, scraping multiple pages on a website, or sending out batch emails.

#### 6.2 Conditional Logic

- Use "If Else" nodes to create branching paths in your automation based on specific conditions.
- Conditions can be based on:
    - Variable values
    - Comparisons (equals, greater than, less than)
    - Regular expressions
- This enables dynamic execution of actions based on data or website state changes.

#### 6.3 Python Integration

- Embed custom Python code blocks within your automation using the "Python Code" node.
- Access Open Agent Studio's API through the provided `thread_signals` object within your code to:
    - Send notifications (`thread_signals.notifications.emit`)
    - Trigger internal actions (`thread_signals.chat.emit`)
    - Interact with global variables (`graph.global_variables`)
- This allows you to:
    - Implement complex logic not possible with pre-built nodes
    - Integrate with external libraries and services
    - Perform advanced data manipulations

#### 6.4 Web Scraping with "Magic Scraper"

Efficiently extract data from websites using various "Magic Scraper" configurations.

**Options**:

- Target specific HTML elements (links, images, text)
- Filter based on text content and attributes
- Handle dynamic content
- Use variables to dynamically define targets

**Extracted data can be**:

- Stored in variables
- Used for further processing within the automation
- Exported to external services like Google Sheets

#### 6.5 Semantic Element Detection

Combine "SemanticDescribe" and "Click" nodes for robust element interaction.

- "SemanticDescribe" captures a target based on your description, even if its visual appearance changes.
- "Click" then uses the captured target for precise interaction.
- This method improves automation resilience against website design updates.

#### 6.6 Data Processing with GPT-4

Leverage GPT-4's capabilities to:

- Summarize large amounts of text
- Analyze and extract insights from data
- Translate languages
- Generate text content
- Build conversational agents

Use variables to pass data between nodes and GPT-4 prompts.

#### 6.7 API Integrations

Connect with external platforms and services through API calls using the "Send Data" and "Python Code" nodes.

Automate processes involving:
- Data Retrieval
- Workflow Triggering
- Real-time Data Exchange

#### 6.8 Agent Management

Easily manage your agents through the intuitive interface.

**Features**:
- Create, edit, and delete agents.
- Save and open automation files (.cheat).
- Version control for tracking changes.
- Duplicate existing agents for quick customization.

#### 6.9 Global Variables

- Utilize global variables to store data and share it across different nodes within your automation.
- Access variables through the dropdown menus in node properties.
- Update variable values dynamically during automation execution.

### Example Use Cases

#### 7.1 Social Media Management

- Automatically generate and post content to multiple platforms.
- Schedule posts for optimal engagement times.
- Monitor social media feeds for specific keywords and respond accordingly.

#### 7.2 Data Extraction and Analysis

- Extract data from websites, documents, and databases.
- Process and analyze data using GPT-4.
- Generate insightful reports and summaries.

#### 7.3 Customer Service Automation

- Automate email responses for common inquiries.
- Trigger actions based on customer interactions.

#### 7.4 Website Testing

- Automate user actions on websites for user experience testing.

#### 7.5 Task Automation

- Automate repetitive desktop tasks such as data entry, file processing, and report generation.