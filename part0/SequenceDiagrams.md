# Part 0: Exercises
## 0.4 POST note sequence diagram
```mermaid
sequenceDiagram
    participant browser
    participant server

    Note left of browser: Save, note=exercise 4	    
	browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    
    activate server
    Note right of server: notes.push({...})
    server-->>browser: redirect to /exampleapp/notes    
    deactivate server    
```
## 0.5 Single-page sequence diagram
```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    Note right of browser: Fetches the JSON from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: JSON file
    deactivate server

    Note right of browser: redrawNotes()
```    
## 0.6 POST note in single-page application diagram
```mermaid
sequenceDiagram
    participant browser
    participant server

    Note left of browser: Save, note=exercise 6	
    Note left of browser: redrawNotes()    
	browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    

    activate server
    Note left of server: {content: "exercise 6", date: "2026-03-25T00:16:40.504Z"}
    Note right of server: notes.push({...})
    server-->>browser: {"message":"note created"}
    deactivate server       
```
