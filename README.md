# Profile Card Generator

A simple web application that allows users to create profile cards using their name, bio, and avatar image. It is built for beginners to practice full-stack web development.

## Screenshots

### Profile Card
![Profile Card](Task2_Profile_Card.png)

### Test Results
![Test Results](Task2_Test_Results.png)

## Built With
- Python
- Flask
- HTML
- CSS
- JavaScript (Fetch API)

## Run It on Your Computer

**Requirements:** Python 3.10 or newer.

1. Open the `starter` folder in Command Prompt.
2. Install Flask:

```bash
python -m pip install flask
```

3. Start the server:

```bash
python app.py
```

4. Open http://127.0.0.1:5000 in your browser.

## API

| Method | Path | Description |
|---|---|---|
| POST | `/profile` | Validates a profile and returns JSON. |

## How I Tested It

Run the test checker using:

```bash
python check_profile.py
```

**Test Results: 23 passed, 0 failed.**

## Project Structure

```text
Profile-Card-Generator/
├── README.md
├── Task2_Profile_Card.png
├── Task2_Test_Results.png
├── check_profile.py
├── test_inputs.json
└── starter/
    ├── app.py
    └── static/
        ├── index.html
        ├── app.js
        └── style.css
```

## What I Learned

- Creating APIs using Python Flask.
- Validating user input.
- Using JavaScript Fetch API.
- Displaying profile cards dynamically.
- Safe text rendering using `textContent`.
- Testing APIs with automated test cases.

## Credits

Starter project files and avatar images provided by VirtualWorks for internship practice.














