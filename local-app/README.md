# Local browser app

Open `index.html` in a modern browser. No installation, network access or API keys are required.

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
