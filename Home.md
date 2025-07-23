# Alive Wiki

## Welcome to the Alive Wiki!

Alive is a Python-based solution to keep your backend (such as those deployed on Render) awake by periodically pinging its endpoints. This prevents unwanted sleep mode and long cold starts, ensuring your service is always ready to respond.

---

## Overview

### What is Alive?

Many cloud services (like Render) put backends to sleep after periods of inactivity, causing delays (cold starts) when the service is accessed again. Alive solves this problem by regularly sending HTTP requests to your backend, keeping it active and responsive.

**Key Points:**
- Prevents backend sleeping and cold starts.
- Uses GitHub Actions for scheduled pings.
- Simple Python script, easily customizable.

---

## Installation

### Prerequisites
- Python 3.7 or higher
- pip

### Setup

1. **Clone the repo**
    ```bash
    git clone https://github.com/rajchaudar/Alive.git
    cd Alive
    ```
---

## Usage

### 1. Edit the Python Script

Open `main.py` and set your backend URL:
```python
url = "https://your-backend.onrender.com"
```
### 2. Run Manually
```python
python main.py
```
### 3.Schedule with GitHub Actions
This project uses GitHub Actions to run the script every 5 minutes.

.github/workflows/keep-me-alive.yml:

```
name: Keep Backend Alive

on:
  schedule:
    - cron: '*/5 * * * *'
  workflow_dispatch:

jobs:
  ping-backend:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'

      - name: Install dependencies
        run: pip install requests

      - name: Run keep-alive script
        run: python main.py
```
### Configuration
To ping multiple URLs or customize the interval, modify main.py as needed:
```
import time

urls = [
    "https://site1.onrender.com",
    "https://site2.onrender.com"
]
interval = 1200  # Ping every 20 minutes

while True:
    for url in urls:
        ping_backend(url)
    time.sleep(interval)
```

# Contributing
 - 1.Fork the repository
 - 2.Create your feature branch (git checkout -b feature/my-feature)
 - 3.Commit your changes
 - 4.Push to your branch
 - 5.Open a pull request

For bugs or feature requests, please open an issue.

# FAQ

Q: Can I ping more than one backend?
A: Yes! Add your URLs to a list and loop through them in the script.

Q: How often should I ping?
A: Set the interval shorter than your host’s sleep timeout (for Render, every 20-30 minutes is typical).

Q: Does this violate any terms of service?
A: Please check your hosting provider’s TOS before using automated pings.


# Contact & Support

[Open an issue](https://github.com/rajchaudar/Alive/issues) for help or suggestions.


