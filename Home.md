Online-go.com Account Generator
Welcome to the Online-go.com Account Generator wiki! This project automates the creation of accounts on [Online-go.com](https://online-go.com/) and joins them to a specific group using Selenium WebDriver.

Table of Contents
[Introduction](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#introduction)
[Features](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#features)
[Prerequisites](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#prerequisites)
[Installation](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#installation)
[Usage](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#usage)
[Troubleshooting](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#troubleshooting)
[Contributing](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#contributing)
[License](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/_edit#license)
Introduction
This project is designed to help automate the process of creating multiple accounts on Online-go.com and joining them to the Doulet Media group. The automation is implemented using Python and Selenium WebDriver, and it supports browsers like Chrome, Firefox, and Edge.

Features
Automated account registration
Random username generation
Automatic joining of newly created accounts to the Doulet Media group
Error handling and logging
Configurable email suffix and password
Prerequisites
Before you begin, ensure you have met the following requirements:

Python 3.x installed on your system
WebDriver for your chosen browser (ChromeDriver, GeckoDriver for Firefox, or EdgeDriver)
Required Python packages (selenium)
Installation
Clone the repository to your local machine:
sh
复制代码
git clone https://github.com/changcheng967/online-go.com-account-generator.git
Navigate to the project directory:
sh
复制代码
cd online-go.com-account-generator
Install the required Python packages:
sh
复制代码
pip install -r requirements.txt
Usage
Ensure you have the WebDriver for your chosen browser installed and available in your system's PATH.
Configure the script by editing the ra.py file. You can set the email suffix, password, and the range of accounts to generate.
Run the script:
sh
复制代码
python ra.py
The script will create accounts and automatically join them to the Doulet Media group.
Configuration
Email Suffix: Update the EMAIL_SUFFIX variable in ra.py to set the desired email domain for the accounts.
Password: Update the PASSWORD variable to set the desired password for the accounts.
Account Range: Define the range of accounts to generate by setting the start_account and end_account variables in ra.py.
Troubleshooting
Stale Element Reference: This error occurs when the script tries to interact with an element that is no longer present in the DOM. To fix this, implement retries or re-find the element before interacting with it.
Element Not Found: Ensure the XPath selectors in the script match the current structure of the Online-go.com website. These may need updating if the website structure changes.
Contributing
Contributions are welcome! If you have suggestions for improvements or find a bug, please create an issue or submit a pull request.

License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/changcheng967/Online-Go.com-Account-Generator/wiki/Home/LICENSE) file for more details.