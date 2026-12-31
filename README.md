# LocalHTMLCodeBeautifier

Format HTML offline. See the [local implementation guide](local-app/README.md).

## How it works

Format HTML offline. The local implementation supports format markup, preview in a sandbox and save the result.

### Functional flow

```mermaid
flowchart TD
  I["HTML source"] --> P["DOM parsing and formatting"]
  P --> O["Formatted HTML and preview"]
```

### Technical architecture

```mermaid
flowchart TD
  S["HTML source"] --> P["DOMParser"]
  P --> F["Indented output"]
  F --> V["Sandboxed preview"]
  F --> D["Download HTML"]
```

| Component | Responsibility |
| --- | --- |
| Browser editor | Accept input and show results |
| DOM formatter | Process the input |
| Sandboxed iframe | Supply data or provide local storage |
| No external dependencies | Runtime boundary or constraint |

## Quick start

Open `index.html` in a modern browser.

## Verification

Check the controls and preview manually in a modern browser.

## Limitations

DOM parsing may normalize markup. Formatting can affect whitespace. Preview scripts are disabled.

## Original project notes

# LocalHTMLCodeBeautifier
A simple offline HTML code beautifier and live preview tool.
# Features
✅ Beautifies & formats HTML code
✅ Syntax highlighting for better readability
✅ Live preview of the formatted HTML
✅ Works completely offline
✅ Lightweight & easy to use
# How to Use
git clone https://github.com/PSivaMallikarjun/LocalHTMLCodeBeautifier.git
Open index.html in a browser
Paste or type HTML code in the input box
Click "Beautify Code" to format & highlight the code
Click "Preview HTML" to see a live preview
LocalHTMLCodeBeautifier/
│── index.html       # Main UI  
│── styles.css       # Styling for the beautifier & preview  
│── script.js        # JavaScript logic for beautification & preview  
│── README.md        # Project documentation  
│── LICENSE          # License file (MIT recommended)  
# Technologies Used
JavaScript
HTML & CSS
js-beautify for formatting
# License
This project is licensed under the MIT License – feel free to modify and distribute.
