# Online-go.com Account Generator

Welcome to the Online-go.com Account Generator wiki! This project automates the creation of accounts on [Online-go.com](https://online-go.com) and joins them to a specific group using Selenium WebDriver.

## Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Introduction

The Online-go.com Account Generator is a Python-based automation script that creates accounts on Online-go.com and automatically joins them to the Doulet Media group. This is useful for testing or quickly setting up multiple accounts.

## Features

- Automated account creation
- Random username generation
- Auto-joining to a specific group
- Saves the progress to avoid duplications

## Prerequisites

Before you begin, ensure you have met the following requirements:

- Python 3.x installed on your machine
- WebDriver for the browser you intend to use (e.g., ChromeDriver for Google Chrome)
- Required Python packages: selenium, random, string

## Installation

1. **Clone the repository:**

    ```sh
    git clone https://github.com/changcheng967/online-go.com-account-generator.git
    ```

2. **Navigate to the project directory:**

    ```sh
    cd online-go.com-account-generator
    ```

3. **Install the required Python packages:**

    ```sh
    pip install selenium
    ```

4. **Download and set up WebDriver:**
    - For Chrome, download [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) and place it in a directory included in your PATH.

## Usage

1. **Configure the script:**
    - Edit the script `ra.py` to set the desired range of accounts and the WebDriver you are using.
    - Ensure the `ACCOUNT_FILE` path is correct, pointing to `C:\Users\chang\OneDrive\Desktop\ogs account creator`.

2. **Run the script:**

    ```sh
    python ra.py
    ```

3. The script will generate accounts within the specified range and join them to the Doulet Media group.

## Configuration

- **BASE_URL**: Base URL of the Online-go.com website.
- **REGISTER_URL**: Registration URL of Online-go.com.
- **GROUP_URL**: URL of the group to join after registration.
- **EMAIL_SUFFIX**: Suffix for the email address used during registration.
- **PASSWORD**: Password for the newly created accounts.
- **ACCOUNTS_DIRECTORY**: Directory to store the current account number file.
- **ACCOUNT_FILE**: Path to the file that stores the current account number.

## Troubleshooting

If you encounter issues, consider the following steps:

- Ensure your WebDriver is up-to-date and compatible with your browser version.
- Verify that the `ACCOUNT_FILE` path is correct and accessible.
- Check the XPath expressions used in the script to ensure they match the current structure of the Online-go.com website.

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

© 2024 Doulet Media. All rights reserved.
