# Web-Browser

A desktop web browser written in Python with PyQt5 and QtWebEngine. The window is called Q-Search. It has user accounts, bookmarks, history, and a button that starts the hand-gesture virtual mouse from the [Virtual-Mouse](https://github.com/shiva13-ai/Virtual-Mouse) repo.

## Features

- Register and log in. Passwords are hashed with bcrypt and stored in `users.json`.
- Registration sends an email verification code over SMTP. A "Forgot Password" window is there too, but it only prints a placeholder reset link and uses placeholder SMTP settings.
- Back, forward, reload and home buttons, and a URL bar.
- Search engine selector (Google, Bing, DuckDuckGo). Text typed in the URL bar is sent to the selected engine as a search query.
- Shortcut buttons for YouTube, Instagram, LinkedIn, Facebook and Twitter.
- Per-user bookmarks (`<username>_bookmarks.json`) and history (`<username>_history.json`), with add, delete and clear options.
- A "Virtual Mouse" menu with Start and Stop, which call `runvirtualmouse` and `stopvirtualmouse` from `main.py`.

## Tech stack

- Python 3
- PyQt5 and PyQtWebEngine
- bcrypt
- smtplib (standard library) for verification email

## Files

```
Browser (1).py   the whole browser: login, register, browser window
logo5.png        logo shown on the login screen
```

## Getting started

```
pip install PyQt5 PyQtWebEngine bcrypt
```

`Browser (1).py` does `from main import runvirtualmouse, stopvirtualmouse`, so it needs the `main.py` from the Virtual-Mouse repo in the same folder. That file also needs its own packages (OpenCV, MediaPipe, PyAutoGUI, pycaw and others, see that repo). Copy it next to this script, then run:

```
python "Browser (1).py"
```

Run it from the project folder so `logo5.png` and the JSON files are found.

## Email setup

Verification emails are sent from `send_verification_email` in `Browser (1).py`, which uses Gmail's SMTP server on port 465. The sender address and password are written directly in that function, so you need to replace them with your own account details before email verification will work for you.
