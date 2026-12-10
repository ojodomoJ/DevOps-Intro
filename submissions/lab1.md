"# Lab 1 submission" 
Output of curl against /health, /notes, and POST /notes

C:\Windows\System32>curl -s http://localhost:8080/notes  | python3 -m json.tool
[
    {
        "id": 1,
        "title": "Welcome to QuickNotes",
        "body": "This is the project you'll containerize, deploy, monitor, and harden across all 10 labs.",
        "created_at": "2026-01-15T10:00:00Z"
    },
    {
        "id": 2,
        "title": "Read app/main.go first",
        "body": "Start by understanding the entry point \u2014 env vars, signal handling, graceful shutdown.",
        "created_at": "2026-01-15T10:05:00Z"
    },
    {
        "id": 3,
        "title": "DevOps mantra",
        "body": "If it hurts, do it more often.",
        "created_at": "2026-01-15T10:10:00Z"
    },
    {
        "id": 4,
        "title": "Endpoint cheat-sheet",
        "body": "GET /notes  GET /notes/{id}  POST /notes  DELETE /notes/{id}  GET /health  GET /metrics",
        "created_at": "2026-01-15T10:15:00Z"
    },
    {
        "id": 5,
        "title": "hello",
        "body": "first POST",
        "created_at": "2026-12-09T12:53:48.8022891Z"



A screenshot of the Verified badge on your platform's PR/commit page
        <img width="1898" height="923" alt="image" src="https://github.com/user-attachments/assets/07d787a3-04de-4765-80a6-c3ced09830fa" />




A 2-3 sentence explanation: why signed commits matter (referencing the xz-utils March 2024 story from Lecture 1)
 Signed commits matter because they provide cryptographic proof of who signed a change and help ensure the commit hasn't been tempered with. A verified badge proves signature authenticity



        
