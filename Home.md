## Open Agent Studio: No-Code Button Library

This documentation provides a detailed look at Open Agent Studio's no-code actions, presented in a visually engaging format with SVG icons.

### 1. Start Node

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-play-circle"><circle cx="12" cy="12" r="10"></circle><polygon points="10 8 16 12 10 16 10 8"></polygon></svg>
```

**Description:**  Every automation journey begins with the "Start Node".  It typically launches a program, often a web browser with the initial website for your automation.

**Input Parameters:**

- **Initial Program:** The full path to the program's executable file (e.g., for Chrome: "C:\Program Files\Google\Chrome\Application\chrome.exe").
- **Arguments:** (Optional) Commands or parameters to be sent to the program when launching it. For a browser, this is usually the website URL (e.g., "https://www.google.com").
- **Data:**  Stores the node's configuration in JSON format.

**Example Use Case:** Your automation needs to start by opening the Amazon website. You would set the "Initial Program" to your browser's path and "Arguments" to "https://www.amazon.com".

### 2. Move Mouse

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-mouse-pointer"><path d="M3 3l7.07 16.97 11.93-11.93 1.41 1.41L3 3z"></path></svg>
```

**Description:**  Moves the mouse cursor to a specific screen coordinate, crucial for accurate interactions.

**Input Parameters:**

- **X Coordinate:**  The horizontal position (in pixels) for the mouse cursor.
- **Y Coordinate:** The vertical position (in pixels) for the mouse cursor.

**Example Use Case:** Before clicking a button whose position might vary slightly, use "Move Mouse" to precisely position the cursor over it. 

### 3. Click

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-cursor"><path d="M3 3l6.36 13.95L22 21"></path></svg>
```

**Description:** Simulates different mouse click types, either at exact screen coordinates or by targeting web elements with semantic descriptions.

**Input Parameters:**

- **Automation Input:**  Choose a global variable to make the click action more dynamic. You can also use inputs like "phone_transcript", "email_transcript", and "sms_transcript" to trigger clicks based on those data sources.
- **X:**  Horizontal coordinate of the click location (pixels).
- **Y:** Vertical coordinate of the click location (pixels).
- **Click Type:** Select from: 
    - "Single Left Click": Standard left-click.
    - "Single Right Click": Standard right-click (often opens context menus).
    - "Double Click": Double-click, typically used to open files or select text.
    - "Drag": Clicks and holds the mouse button, for dragging elements or selecting regions.
- **Mode:** Determines how the click target is chosen:
    - **Desktop:** Clicks at the screen coordinates ("X" and "Y").
    - **Browser:**  Attempts to click on a web element identified by "Target In English".
    - **First/Last:**  If multiple elements match the "Target In English" description, clicks the "First" or "Last" one. 
    - **Loop Total Runs/Loop Node Runs:** Repeats the click action a fixed number of times or based on how many times this node has already executed.
- **Target In English:**  A descriptive phrase in plain English (e.g., "Search button")  to target a specific web element.  
- **Data:**  JSON data for the node's configuration.

**Example Use Cases:** 

- **Click a button on a website:** Specify "Browser" mode,  enter the button's text in "Target In English" (e.g., "Add to Cart"), and let the agent do the work.
- **Click at a specific point on your desktop:** Use "Desktop" mode, define the "X" and "Y" coordinates, and choose the appropriate "Click Type".

### 4. Keypress

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-keyboard"><path d="M2 3h17a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2z"></path><polyline points="7 10 12 15 17 10"></polyline></svg>
```

**Description:**  Automates keyboard input, allowing your agent to type text or specific keys.

**Input Parameters:**

- **String:** The specific key or character sequence to type (e.g., "enter" to press Enter,  "hello world" to type that text).
- **Saved Values:** Provides a shortcut to insert the current directory path.
- **GPT-4 Mode:**  Enable GPT-4 processing of your text input before the keypress. This is powerful for dynamically generating text, for example a personalized message to type in a chat. 
- **Automation Input:** Select a global variable to dynamically define the text to be typed.  "Phone_transcript", "email_transcript", and  "sms_transcript" are also options for context-aware typing. 
- **Data:** Internal JSON data representing the node's settings.

**Example Use Cases:**

- Submitting a web form by pressing "Enter".
- Having the agent type a message into a text field on a website.
- Generating and typing a personalized email response using GPT-4.

### 5. Delay

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-clock"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
```

**Description:** Pauses the automation for a specified duration, often needed to let websites load or for other timing-related actions.

**Input Parameters:**

- **seconds:**  The delay duration, in seconds.

**Example Use Case:** You need to ensure a website has fully loaded before attempting to scrape its data. Place a "Delay" node after navigating to a new page.

### 6. Open Program 

**Icon:** 

```html 
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-monitor"><rect x="2" y="3" width="20" height="14" rx="2" ry="2"></rect><line x1="8" y1="21" x2="16" y2="21"></line><line x1="12" y1="17" x2="12" y2="21"></line></svg>
```

**Description:**  Opens a program on your computer with specified arguments.

**Input Parameters:**

- **program:** The complete path to the program's executable file (e.g., "C:\Program Files (x86)\Microsoft Office\root\Office16\EXCEL.EXE").
- **arguments:**  (Optional)  Arguments or commands to send to the program when launching it. This is often used to directly open files in the program.
- **Automated Input:** Select a global variable to dynamically define which program to open or what arguments to use.
- **Data:**  Internal JSON data for the node's configuration.

**Example Use Cases:**

- Launching a specific web page in your web browser. 
- Opening a particular document in a word processor. 

### 7. Bash

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-terminal"><polyline points="4 17 10 11 4 5"></polyline><line x1="12" y1="19" x2="20" y2="19"></line></svg> 
```

**Description:** Executes a bash command in your operating system's terminal.

**Input Parameters:**

- **command:** The bash command you want to run. 

**Example Use Case:** You need to install a Python library like "BeautifulSoup" before scraping a website. You can use "Bash" to run `pip install beautifulsoup4`.

### 8. Python Code

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-code"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>
```

**Description:**  Run custom Python code blocks within your agent, allowing you to extend its functionality beyond the pre-built nodes.

**Input Parameters:**

- **code:** The Python code to be executed.

**Special Features:**

- **Variable Substitution:** Use `{{variable_name}}` in your code, and Open Agent Studio will automatically replace it with the value of the global variable `variable_name`.
- Access to Open Agent Studio's internal functions.

**Example Use Case:** You've scraped a set of product prices but need to compute the average price. Use "Python Code" to add this data calculation to your workflow.

### 9. Magic Scraper (Semantic Scrape)

**Icon:** 

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-search"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
```

**Description:**   Extract specific data from  websites or screenshots without needing to understand HTML structure or selectors.

**Input Parameters:** 

- **Semantic Description:** Explain what data you want to collect in plain English (e.g., "all the product titles",  "customer reviews"). 
- **Threshold:**   Controls how precise the match should be. A higher value makes it stricter, only scraping items closely matching your description. 
- **Mode:** Determines how to handle multiple matches:
    - **First/All/Last:**  Scrapes either the "First", "All", or the "Last" matching items.
    - **Loop Total Runs/Loop Node Runs**:  Repeats the scraping based on loop iterations. 
- **Target:**  Choose which type of web element to target (e.g.,  "span",  "link text", "link destination", "article", "div").  
- **X:** When scraping from screenshots, use "X" and "Y" to define the area of the screenshot to analyze.
- **Y:** (Used with "X")
- **Data:** Internal data for the node.

 **Example Use Cases:**

- Scraping prices and product names from an e-commerce page.
- Extracting all the links on a webpage. 
- Identifying and collecting customer reviews from a forum.

### 10. SemanticDescribe

**Icon:** 
```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-target"><circle cx="12" cy="12" r="10"></circle><circle cx="12" cy="12" r="6"></circle><circle cx="12" cy="12" r="2"></circle></svg>
```


**Description:** Intelligently describes a region of a screenshot using plain English,  useful for dynamically identifying web elements even if they change visuals.

**Input Parameters:**

- **Target In English:** Describe the target region of the screenshot in natural language (e.g.,  "the green button that says 'Download' ").
- **Automation Input:** Select a global variable if you need the description to be dynamic. 
- **Scrape Browser:** If your workflow focuses on the web,  choose the specific type of elements (like "Links", "Images") to refine the search.
- **Data:**  Internal JSON data for this node.

**Example Use Case:** You need to click a button whose appearance (color, size) changes often. Use "SemanticDescribe" to identify it consistently, and chain it with a "Click" node for reliable interaction.