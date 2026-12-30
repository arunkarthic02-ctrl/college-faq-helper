# Design

## 1. Project Overview

This project is a College FAQ Helper application.

Students can ask questions about college rules, attendance, library timings, exams and leave details.

The application uses Python and Flask. It does not use a database. It provides answers only from approved college FAQ information.

## 2. Complete Flow

1. The student opens the web page.
2. The student types a question.
3. The Flask application checks whether the question is empty.
4. If the question is empty, it displays an error message.
5. The application checks whether the question is longer than 300 letters.
6. If it exceeds 300 letters, it displays a message.
7. If the question is valid, the application searches the approved FAQ.
8. If no matching FAQ section is found, it displays: "I do not know. Please contact the office."
9. If a matching FAQ section is found, the application sends only that FAQ section to the AI.
10. The AI generates an answer using the provided FAQ information.
11. The application displays the answer and its FAQ heading as the source.

## 3. What Happens When AI Fails?

- If the API key is missing, the application does not call the AI.
- If the AI service is unavailable or an API error occurs, the application shows the matching FAQ text directly.
- The student can still get useful information without the AI.
- The application must not invent an answer.

## 4. Files and Their Responsibilities

| File | Responsibility |
|------|----------------|
| app.py | Creates the Flask application and handles web routes. |
| service.py | Controls the question-answering process. |
| faq.py | Reads and searches approved FAQ information. |
| ai.py | Communicates with the AI service. |
| data/faq.md | Stores approved college FAQ information. |
| templates/index.html | Displays the question form and answer. |
| static/style.css | Controls the web page design. |
| tests/ | Contains tests for application requirements. |
| .env | Stores the secret API key locally. |
| .gitignore | Prevents secret files such as .env from being uploaded to GitHub. |
| .env.example | Shows the required environment variable name without the actual secret key. |

## 5. Web Routes

| Route | Method | Purpose |
|-------|--------|---------|
| / | GET | Displays the home page and question form. |
| / | POST | Receives the student's question and displays the answer. |
| /health | GET | Checks whether the application is running and returns status OK. |

## 6. API Key Security

- The API key is stored in an environment variable.
- The actual API key is kept in the local .env file.
- The .env file is added to .gitignore.
- The actual API key must never be written directly in Python code.
- The actual API key must never be uploaded to GitHub.
- The .env.example file contains only a placeholder, not the real key.

## 7. Design Decisions

- **Python and Flask:** Simple and beginner-friendly for building a web application.
- **No database:** Approved FAQ information is stored in a Markdown file.
- **Word matching:** Used to find a suitable FAQ section without a complex search system.
- **AI fallback:** If AI fails, the application displays the original FAQ text.
- **Security:** The API key is stored separately from the source code.
- **Simple routes:** Only the home page and health check route are needed.

## 8. Testing

- Empty question should show an error message.
- A question with more than 300 letters should be refused.
- A covered question should show an answer and FAQ heading.
- An unknown question should show the approved unknown-answer message.
- If the AI key is missing, the FAQ text should still appear.
- The API key should not be present in the GitHub repository.
- The /health route should return status OK.

## 9. Approval

Approved by: ____________________

Date: ____________________