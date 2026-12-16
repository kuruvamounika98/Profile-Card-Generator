\# Profile Card Generator



A simple web application that allows users to create profile cards using their name, bio, and avatar image. It is built for beginners to practice full-stack web development.



\## Screenshot



!\[Profile Card](Task2\_Profile\_Card.png)



\## Built With

\- Python

\- Flask

\- HTML

\- CSS

\- JavaScript (Fetch API)



\## Run It on Your Computer



\*\*Requirements:\*\* Python 3.10 or newer.



1\. Open the project folder.

2\. Open Command Prompt inside the `starter` folder.

3\. Install Flask:



```bash

python -m pip install flask

```



4\. Start the server:



```bash

python app.py

```



5\. Open http://127.0.0.1:5000 in your browser.



\## API



| Method | Path | Description |

|---|---|---|

| POST | `/profile` | Validates a profile and returns JSON. |



\## How I Tested It



Ran the test checker using:



```bash

python check\_profile.py

```



\*\*Test Results:\*\* 23 passed, 0 failed.



!\[Test Results](Task2\_Test\_Results.png)



\## Project Structure



```text

virtualworks-full-stack-development-task-2/

&#x20;   check\_profile.py

&#x20;   test\_inputs.json

&#x20;   starter/

&#x20;       app.py

&#x20;       static/

&#x20;           index.html

&#x20;           app.js

&#x20;           style.css

```



\## What I Learned



\- Creating APIs using Python Flask.

\- Validating user input.

\- Using JavaScript Fetch API.

\- Displaying profile cards dynamically.

\- Safe text rendering using `textContent`.

\- Testing APIs with automated test cases.



\## Credits



Project starter files and avatar images provided by VirtualWorks for internship practice.

