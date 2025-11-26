# Full Stack Open – Part 0 Diagrams

This file contains the required sequence diagrams for Part 0 exercises:

- Creating a new note
- Single page app diagram
- New note in Single page app diagram

---

## 1. Creating a New Note (Traditional / Non-SPA)

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save

    browser->>server: POST /exampleapp/new_note
    activate server
    server-->>browser: HTTP 302 Redirect to /notes
    deactivate server

    Note right of browser: Browser follows redirect automatically

    browser->>server: GET /exampleapp/notes
    server-->>browser: HTML document

    browser->>server: GET /exampleapp/main.css
    server-->>browser: CSS file

    browser->>server: GET /exampleapp/main.js
    server-->>browser: JavaScript file

    Note right of browser: main.js requests updated data

    browser->>server: GET /exampleapp/data.json
    server-->>browser: JSON (includes new note)

    Note right of browser: Browser re-renders notes
```

---

## 2. Single page app diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET /exampleapp/spa
    server-->>browser: HTML document (SPA)

    browser->>server: GET /exampleapp/main.css
    server-->>browser: CSS file

    browser->>server: GET /exampleapp/spa.js
    server-->>browser: JavaScript (SPA logic)

    Note right of browser: Browser runs spa.js

    browser->>server: GET /exampleapp/data.json
    server-->>browser: JSON data

    Note right of browser: Browser renders notes using JavaScript (no page reload)
```

---

## 3. New note in Single page app diagram

```mermaid
sequenceDiagram
    participant browser
    participant server
    
    Note right of browser: User types a note and clicks Save
    Note right of browser: Browser adds the new note to local state and updates UI instantly
    
    browser->>server: POST /exampleapp/new_note_spa
    activate server
    server-->>browser: 201 Created (JSON response)
    deactivate server
    
    Note right of browser: SPA continues running - no page reload
    Note right of browser: UI stays updated```

---

# End of File
