sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: {"message":"note created"} (status 201)
    deactivate server

    Note right of browser: The browser executes the event handler that renders the new note to the screen

sequenceDiagram