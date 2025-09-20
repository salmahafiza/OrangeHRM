OrangeHRM Playwright Automation

This repository contains automated test scripts for the OrangeHRM Demo Application, implemented using Playwright
.
The goal of this project is to ensure the reliability, functionality, and scalability of core HR workflows through end-to-end test automation.

📌 Features

Automated regression and functional test coverage for OrangeHRM demo site

Covers core modules such as:

Login & Authentication

Employee Management

Leave Management

Dashboard & Navigation

Page Object Model (POM) design for scalability

Reusable test data and utility functions

🛠 Tech Stack

Language: JavaScript / TypeScript

Framework: Playwright

Test Runner: Playwright Test

Reporting: HTML / Allure Reports

Version Control: Git & GitHub

🚀 Getting Started
1. Clone the repository
git clone https://github.com/salmahafiza/OrangeHRM.git
cd OrangeHRM

2. Install dependencies
npm install

3. Run tests
npx playwright test

4. Generate and view report
npx playwright show-report

📂 Project Structure
OrangeHRM/
│-- pages/              # Page Object Models
│-- tests/              # Test specs
│-- e2e/                # End-to-end test scenarios
│-- test-data/          # Test data files
│-- playwright.config.js # Playwright configuration
│-- package.json
│-- README.md

✅ Example Test Scenarios

Login with valid & invalid credentials

Add, edit, and delete employee records

Apply and approve leave requests

Verify dashboard widgets and navigation

📊 Reports

HTML Report: Auto-generated after each test run

Allure Report (optional): For advanced reporting

🤝 Contribution

Contributions are welcome! Feel free to fork this repo, raise issues, or submit pull requests.



Salma Hafiza
