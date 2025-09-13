# Instagram Follower Bot

A Python bot that automates following users from a target Instagram account using Selenium.

## Description
This project uses Selenium to log in to Instagram, navigate to a target account's followers list, and automatically follow users. It is intended for educational purposes and should be used responsibly.

## How It Works
- Logs in to Instagram with your credentials.
- Navigates to the followers list of a specified account.
- Scrolls through the followers modal to load more users.
- Clicks the "Follow" button for each user.

## Requirements
- Python 3.x
- selenium
- Google Chrome and ChromeDriver (ensure `chromedriver` is in your PATH)

## Setup
1. Install the required package:
   ```bash
   pip install selenium
   ```
2. Download the appropriate [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) for your version of Chrome and ensure it is in your system PATH.
3. Update the `USERNAME`, `PASSWORD`, and `SIMILAR_ACCOUNT` variables in `main.py` with your Instagram credentials and the target account.

## Files
- `main.py`: Main script for automating Instagram login and following users.

## Usage
```bash
python main.py
```
- The bot will open a Chrome window, log in, and begin following users from the target account's followers list.

## Disclaimer
- Use this bot responsibly and at your own risk. Automating actions on Instagram may violate their terms of service and could result in your account being restricted or banned.

## License
This project is for educational purposes. 