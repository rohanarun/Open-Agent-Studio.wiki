You are right! The raw SVG code won't render directly on GitHub pages without proper escaping. We need to encode the SVGs for them to display correctly. 

Here's the corrected format. I'll encode the first three icon SVGs as examples.  Use an online tool or a simple script to encode the rest of your SVGs in the same manner. 

## Open Agent Studio:  No-Code Button Library 

### 1. Start Node

**Icon:**

```html
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' class='feather feather-play-circle'%3E%3Ccircle cx='12' cy='12' r='10'%3E%3C/circle%3E%3Cpolygon points='10 8 16 12 10 16 10 8'%3E%3C/polygon%3E%3C/svg%3E" alt="Start Node Icon">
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
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' class='feather feather-mouse-pointer'%3E%3Cpath d='M3 3l7.07 16.97 11.93-11.93 1.41 1.41L3 3z'%3E%3C/path%3E%3C/svg%3E" alt="Move Mouse Icon" >
```

**Description:**  Moves the mouse cursor to a specific screen coordinate, crucial for accurate interactions.

**Input Parameters:**

- **X Coordinate:**  The horizontal position (in pixels) for the mouse cursor.
- **Y Coordinate:** The vertical position (in pixels) for the mouse cursor.

**Example Use Case:** Before clicking a button whose position might vary slightly, use "Move Mouse" to precisely position the cursor over it. 

### 3. Click

**Icon:**

```html
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' class='feather feather-cursor'%3E%3Cpath d='M3 3l6.36 13.95L22 21'%3E%3C/path%3E%3C/svg%3E" alt="Click Icon" >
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

 ***

 **To embed the rest of your icons:**

1. **Encode your SVGs:** Use an online tool like [URL-encoder](https://www.urlencoder.org/) or [Base64 Image Encoder](https://www.base64-image.de/). Paste your SVG code into the encoder and get the encoded string. 

2. **Construct the `img` tag:**
   ```html 
   <img src="data:image/svg+xml;base64,[YOUR_ENCODED_SVG_STRING]" alt="Icon Description">
   ```
   - Replace `[YOUR_ENCODED_SVG_STRING]`  with the output from your encoder.
   - Set a descriptive `alt` attribute for accessibility. 

This method will ensure your SVG icons display correctly on GitHub pages.