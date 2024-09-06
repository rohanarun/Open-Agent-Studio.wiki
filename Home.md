Open Agent Studio: No-Code RPA Platform Documentation

Open Agent Studio is a revolutionary no-code platform for building Robotic Process Automation (RPA) agents. It leverages the power of Large Language Models (LLMs) to understand and automate tasks, solving the biggest problem faced by traditional RPA tools: the need for constant code updates when website designs change. Open Agent Studio achieves this using semantic targets, allowing you to describe automation actions in plain English.


1. Introduction

Traditional RPA tools rely heavily on code selectors and computer vision to interact with websites. These selectors break whenever the target website updates its design, requiring manual code adjustments. Open Agent Studio eliminates this issue by using LLMs to interpret semantic targets, allowing you to describe what you want to automate in simple English. For example, instead of writing complex code to click a specific button, you can tell Open Agent Studio to "click the button that says 'Submit'".


This approach allows you to build robust and adaptable automations that withstand website design changes, making your agents significantly more efficient and reliable.


2. Key Features

Open Agent Studio offers a comprehensive suite of features to empower anyone, regardless of their technical skills, to build powerful RPAs.


2.1 Semantic Targeting:



Allows you to define actions and targets using plain English commands, eliminating the need for complex code selectors.

Examples:
"Click the button labeled 'Login'"
"Extract the text from the table header"
"Enter '{{my_variable}}' into the search field"


2.2 Node-Based Visual Workflow:



Build automations through an intuitive, drag-and-drop interface with various node types.

Nodes represent distinct actions like clicks, keypresses, data extraction, data processing, and web interactions.

Connect nodes to define the flow and logic of your automation.


2.3 Pre-Built Node Library:



Access a library of commonly used nodes for:
Mouse actions (move, click, drag)
Keyboard input (keypress, write text)
Web scraping (extract data from websites)
Data manipulation (assign variables, perform calculations)
System interactions (open programs, run scripts)
GPT-4 integration (generate text, process data)
Integrations with external services (Google Sheets, email)
Python code execution for custom logic
OCR for extracting text from images


2.4 LLMs for Enhanced Understanding:



LLMs understand your semantic targets and translate them into specific actions, dynamically adapting to website changes.

Automate tasks on websites without building custom selectors for each element.


2.5 Variables and Data Management:



Define variables to store data and dynamically use it throughout your automation.

Manage data from various sources, including web scraping, files (PDF, Docx, CSV, Excel), and API calls.


2.6 Scheduling and Triggers:



Schedule your agents to run automatically at specific times or intervals using a visual cron scheduler.

Trigger agents based on:
Scheduled events (specific times, intervals)
Emails (specific content, sender)
Webhooks (external triggers from other applications)
SMS messages (specific content, sender)
Phone calls (initiate automations based on voice prompts)
Semantic Triggers (initiate automations based on specific screen states)


2.7 Agent Sharing and Community:



Upload your completed agents to the Cheat Layer community to share with others.

Access a library of pre-built agents for various tasks, saving you development time.


2.8 Error Handling and Logging:



Built-in mechanisms for error handling and automated re-attempts on failed tasks.

Detailed logs provide insights into your agent's performance and help debug issues.


2.9 Multi-Platform Support:



Build agents that can function across various operating systems, including Windows and macOS.


3. No-Code Automation Workflow

3.1 Define Your Goal: Start by clearly defining what you want to automate using plain English.


3.2 Build Your Workflow: Drag and drop nodes from the library onto the canvas. Connect them to define the flow of actions.


3.3 Configure Actions: Configure each node with specific parameters using the properties panel. Use semantic targets for actions involving websites.


3.4 Manage Data: Define variables and utilize nodes like "Add Data" to import data from files for use in your automation.


3.5 Test and Debug: Execute your agent and review the logs to identify and debug any issues.


3.6 Schedule or Trigger: Configure schedule or triggers to automate the execution of your agent.


3.7 Share Your Agent: Contribute your completed agent to the Cheat Layer community to share with others.


4.  Node Descriptions

Open Agent Studio provides a comprehensive library of nodes with different functionalities. Here is a brief explanation of each node type:



Start Node: The starting point of any agent workflow. Defines the initial program to open, often a web browser with a specific website.


Move Mouse: Moves the mouse cursor to a specific screen coordinate. Coordinates can be static numbers or dynamically assigned using variables.


Click: Simulates a mouse click at a designated point on the screen. Includes options for left/right click, double click, single click, and drag actions. Can target elements using semantic descriptions.


Keypress: Simulates a keyboard keypress. Can be either a specific key (enter, tab, down arrow) or a sequence of characters.


Delay: Pauses the automation for a specified number of seconds. This is crucial to allow websites to load properly and prevent errors.


Open Program: opens a program on your computer.


Bash: Executes a bash command within the automation. Used for actions like installing Python libraries.


Python Code: Executes a Python code block. This allows you to implement custom logic within your agent.


Magic Scraper (Semantic Scrape): Extracts specific data from websites or screenshots based on semantic descriptions. Provides options for scraping different web elements like text, links, images, and can handle dynamic content.


SemanticDescribe: Provides a semantic description of a selected region on a screenshot. Used for dynamically selecting elements using language, capturing elements that might change visually.


OCR: Extracts text from a specific region of an image using OCR technology.


Print: Prints the value of a variable to the console for debugging purposes.


Scroll: Scrolls the active window (usually a browser) up or down a specified distance.


Send Data: Sends data to a specified URL via HTTP POST request. This allows you to integrate with webhooks and other APIs.


If Else: Creates conditional branching logic in your automation based on the value of a variable or expression.


Generalized Agent: Executes a generalized agent workflow defined within the node's properties.


Cheat Layer Extension: Executes a Cheat Layer script within the browser.


Google Sheets: Reads and writes data to and from Google Sheets. Useful for storing scraped data or retrieving input information.


Email: Sends emails through an integrated email service. Can be customized with recipients, subject, body text, and attachments.


Riku.ai Generator: Integrates with Riku.ai's AI generation service to create content within the automation.


Math: Performs mathematical operations on variables, allowing dynamic calculations within your agent.


Get Files: Downloads files from a specified URL.


Download: Downloads files from a URL to a designated location on your computer.


Screenshot: Takes a screenshot of the whole screen and saves it to a file.


Llama: Interfaces with the Llama language model for conversational AI and text generation.


Webcam: Captures images from your webcam, allowing you to visually trigger automations.


Eleven Labs Voice: Generates realistic speech from text using the ElevenLabs API.


Synthesia: Creates synthetic videos with AI avatars using the Synthesia platform.


Stable Video: Generates dynamic videos based on text prompts or images using Stable Diffusion technology.


Dalle 3: Generates images from text prompts using OpenAI's Dalle 3 model.


GPT-4: Utilizes GPT-4 for advanced language processing, including text generation, summarization, and chatbots.



5. Getting Started

To begin building your first no-code agent, follow these steps:



Visit the Cheat Layer website and download Open Agent Studio.

Once installed, run the application and log in using your Cheat Layer account.

Familiarize yourself with the node library and start building your automation workflow.

Refer to the detailed documentation provided within the platform for specific node configurations and best practices.

6. Advanced Features

Open Agent Studio provides a number of advanced features for building sophisticated and robust automations.


6.1 Looping:



Implement looping mechanisms to iteratively execute actions on multiple targets.
Loop Total Runs: Executes a section of the workflow a predetermined number of times.
Loop Node Runs: Executes a section of the workflow based on the number of times a specific node has executed.
Useful for processing lists of data, scraping multiple pages on a website, or sending out batch emails.


6.2 Conditional Logic:



Use "If Else" nodes to create branching paths in your automation based on specific conditions.

Conditions can be based on:
Variable values
Comparisons (equals, greater than, less than)
Regular expressions

This enables dynamic execution of actions based on data or website state changes.


6.3 Python Integration:



Embed custom Python code blocks within your automation using the "Python Code" node.

Access Open Agent Studio's API through the provided thread_signals object within your code to:
Send notifications ("thread_signals.notifications.emit")
Trigger internal actions ("thread_signals.chat.emit")
Interact with global variables ("graph.global_variables")

This allows you to:
Implement complex logic not possible with pre-built nodes
Integrate with external libraries and services
Perform advanced data manipulations


6.4 Web Scraping with "Magic Scraper":



Efficiently extract data from websites using various "Magic Scraper" configurations.

Options:
Target specific HTML elements (links, images, text)
Filter based on text content and attributes
Handle dynamic content
Use variables to dynamically define targets

Extracted data can be:
Stored in variables
Used for further processing within the automation
Exported to external services like Google Sheets


6.5 Semantic Element Detection:



Combine "SemanticDescribe" and "Click" nodes for robust element interaction.

"SemanticDescribe" captures a target based on your description, even if its visual appearance changes.

"Click" then uses the captured target for precise interaction.

This method improves automation resilience against website design updates.


6.6 Data Processing with GPT-4:



Leverage GPT-4's capabilities to:
Summarize large amounts of text
Analyze and extract insights from data
Translate languages
Generate text content
Build conversational agents

Use variables to pass data between nodes and GPT-4 prompts.


6.7 API Integrations:



Connect with external platforms and services through API calls using the "Send Data" and "Python Code" nodes.

Automate processes involving:
Data Retrieval
Workflow Triggering
Real-time Data Exchange


6.8 Agent Management:



Easily manage your agents through the intuitive interface.

Features:
Create, edit, and delete agents.
Save and open automation files (.cheat).
Version control for tracking changes.
Duplicate existing agents for quick customization.


6.9 Global Variables:



Utilize global variables to store data and share it across different nodes within your automation.

Access variables through the dropdown menus in node properties.

Update variable values dynamically during automation execution.


7. Example Use Cases

7.1 Social Media Management:



Automatically generate and post content to multiple platforms.

Schedule posts for optimal engagement times.

Monitor social media feeds for specific keywords and respond accordingly.


7.2 Data Extraction and Analysis:



Extract data from websites, documents, and databases.

Process and analyze data using GPT-4.

Generate insightful reports and summaries.


7.3 Customer Service Automation:



Automate email responses for common inquiries.

Trigger actions based on customer interactions.


7.4 Website Testing:



Automate user actions on websites for user experience testing.


7.5 Task Automation:



Automate repetitive desktop tasks such as data entry, file processing, and report generation.

