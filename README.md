# SauceDemo Week 3 – Playwright Automation

## Project Overview

This project was completed as part of my Week 3 remote QA internship at SkillMe. It focuses on automating core user flows of the SauceDemo web application using Python, Playwright, and pytest.

The goal is to create reliable, reusable UI tests that verify login, shopping cart, checkout, logout, and product sorting functionality.

## Tools and Technologies

- **Python** – Programming language
- **Playwright** – Browser automation
- **pytest** – Test framework
- **pytest-html** – HTML test reporting
- **Page Object Model (POM)** – Reusable page interactions
- **Git and GitHub** – Version control and project hosting

## Automated Test Cases

The test suite contains eight automated test cases:

| Test Case | Description |
|---|---|
| Valid Login | Verifies successful login with valid credentials |
| Invalid Password | Checks the error message for an incorrect password |
| Locked-Out User | Verifies that a locked-out user cannot log in |
| Add Product to Cart | Checks that adding a product updates the cart badge |
| Complete Checkout | Verifies the checkout process through order completion |
| Missing First Name | Checks required-field validation during checkout |
| Logout | Verifies that a user can log out successfully |
| Sort Products by Price | Checks that products are sorted by price from low to high |

## Project Structure

```text
SauceDemo-Week3-Automation/
├── pages/
│   ├── __init__.py
│   └── login_page.py
├── tests/
│   └── test_saucedemo.py
├── reports/
│   └── report.html
├── .gitignore
├── pytest.ini
├── requirements.txt
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/bibusa-00/SauceDemo-Week3-Automation.git
cd SauceDemo-Week3-Automation
```

### 2. Install dependencies

```bash
py -m pip install -r requirements.txt
```

### 3. Install Playwright browsers

```bash
py -m playwright install chromium
```

## Running the Tests

Run the complete test suite and generate an HTML report:

```bash
py -m pytest tests/test_saucedemo.py -v --html=reports/report.html --self-contained-html
```

After the run, open `reports/report.html` in a browser to view the individual test results.

## Test Results

The complete test suite passed in three consecutive runs with consistent results.

- **Automated tests:** 8
- **Passed:** 8
- **Failed:** 0
- **Blocked:** 0

A final verification run also passed all eight tests.

## Assertion Verification

To verify that the assertions detect incorrect expectations, I temporarily changed an expected login error message to an intentionally incorrect value. The corresponding test failed as expected. I then restored the correct assertion and reran the full suite successfully.

## Best Practices Applied

- Used Playwright's automatic waiting and locator-based interactions.
- Used reusable login methods through a Page Object class.
- Added assertions to validate page URLs, visible elements, and error messages.
- Avoided fixed `time.sleep()` calls in the test files.
- Generated an HTML report to review test outcomes.

## What I Learned

- Automating web application workflows using Playwright and Python.
- Writing positive and negative UI tests.
- Organizing automation code using the Page Object Model.
- Verifying application behavior with assertions.
- Running repeatable tests and generating HTML reports.

## Application Under Test

[SauceDemo](https://www.saucedemo.com/)

## Author

QA Intern – SkillMe

**Project:** Week 3 – Test Automation Suite for a Real App
