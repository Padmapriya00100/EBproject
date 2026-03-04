# Hello Britannica Pytest Automation Framework

A comprehensive automated test framework built with pytest for testing the Hello Britannica platform. This framework supports both UI (Selenium WebDriver) and API testing with role-based test execution, multi-language support, and multi-environment configurations.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Setup Instructions](#setup-instructions)
- [Configuration](#configuration)
- [Role-Based Testing](#role-based-testing)
- [Running Tests](#running-tests)
- [Command-Line Options](#command-line-options)
- [Reporting](#reporting)
- [Pre-Commit Hooks](#pre-commit-hooks)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

The Hello Britannica Automation Framework provides a robust, scalable solution for comprehensive testing of the Hello Britannica educational platform.

**Framework Highlights:**

- ✅ UI and API testing in one unified framework
- ✅ Role-based testing (teacher, student, admin)
- ✅ Multi-language support (English, Spanish, Portuguese)
- ✅ Multi-environment (staging, production)
- ✅ Parallel test execution
- ✅ Comprehensive reporting (Allure, JUnit, HTML)
- ✅ Automatic screenshot capture on failures
- ✅ Centralized configuration management

---

## Key Features

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### 🎭 Role-Based Testing

- Tests automatically run for multiple roles using pytest markers
- Single test implementation runs for different user roles
- Automatic credential management based on role
- Filter tests by role: `pytest -m teacher`
- No code duplication for role-specific scenarios

### 🌐 Multi-Language Support

- Support for English (en), Spanish (es), and Portuguese (pt)
- Automatic localization loading via `LocalizationReader`
- Language-specific test data and assertions
- Accessible through `GlobalState.LOCALIZATION`

### 🔐 Authentication

- **UI Tests**: Automatic login fixture with role-based credentials
- **API Tests**: AWS Cognito SRP authentication with session-scoped tokens
- Supports both email and username authentication types
- Token management in APIGlobalState

### 🌍 Multi-Environment

- Staging and production environment support
- Environment-specific configurations via .env files
- Automatic URL and credential management
- Easy environment switching with `--env` flag

### 📊 GlobalState Management

- Centralized configuration and state management
- Two state classes: `GlobalState` (UI/common) and `APIGlobalState` (API)
- Accessible from anywhere in the framework
- Properties for clean access in test classes

### 🎯 Page Object Model

- Clean separation of test logic and page interactions
- Reusable page components
- Maintainable and scalable UI test structure

---

## Architecture

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

```
hello-automation/
├── apis/                      # API endpoint methods
│   ├── endpoints/            # API endpoint implementations
│   └── schemas/              # API response schemas
├── constants/                # Global constants and state
│   └── globals.py           # GlobalState and APIGlobalState
├── data/                     # Test data files
├── pages/                    # Page Object Model (UI)
│   ├── components/          # Reusable UI components
│   └── *_page.py           # Page objects for each page
├── reports/                  # Test execution reports
│   ├── allure-results/      # Allure report data
│   └── screenshots/         # Failure screenshots
├── tests/                    # Test suites
│   ├── conftest.py          # Root configuration (role fixture)
│   ├── api/                 # API tests
│   │   ├── conftest.py      # API configuration & auth
│   │   └── base_test.py     # API base test class
│   └── ui/                  # UI tests
│       ├── conftest.py      # UI configuration & login fixture
│       ├── base_test.py     # UI base test class
│       └── test_*.py        # UI test files
├── utilities/                # Helper utilities
├── .env                      # Environment variables (not in repo)
├── .pre-commit-config.yaml  # Pre-commit hook configuration
└── README.md                # This file
```

---

## Setup Instructions

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### Prerequisites

- **Python 3.10+** (preferably 3.12+)
- **pip** (Python package manager)
- **Browsers**: Chrome, Firefox, or Safari (for UI testing)
- **Git** for version control
- **Access to .env file** (via QA Confluence or team)

### Installation Steps

1. **Clone the repository**:

   ```bash
   git clone git@github.com:britannica/hello-automation.git
   cd hello-automation
   ```

2. **Create and activate virtual environment**:

   ```bash
   python -m venv venv
   
   # On macOS/Linux:
   source venv/bin/activate
   
   # On Windows:
   venv\Scripts\activate
   ```

3. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Install WebDrivers**:
   - **Chrome**: [ChromeDriver](https://chromedriver.chromium.org/)
   - **Firefox**: [GeckoDriver](https://github.com/mozilla/geckodriver/releases)
   - **Safari**: Built-in (enable in Safari preferences)

5. **Configure environment variables**:
   - Obtain `.env` file from QA Confluence
   - Place in project root directory
   - **Never commit .env to version control**

6. **Install pre-commit hooks**:

   ```bash
   pip install pre-commit
   pre-commit install --hook-type pre-push
   ```

### Verify Installation

```bash
# Run a simple test to verify setup
pytest tests/ui/test_welcome_page.py::TestWelcomePage::test_welcome_page_logo -v
```

---

## Configuration

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### GlobalState Attributes

Access configuration throughout the framework:

```python
from constants.globals import GlobalState

# Environment Configuration
GlobalState.ENV           # 'PROD' or 'STAGE'
GlobalState.BASE_URL      # Base URL for UI tests
GlobalState.LANGUAGE      # 'en', 'es', or 'pt'
GlobalState.BROWSER       # 'chrome', 'firefox', etc.
GlobalState.PLATFORM      # 'desktop' or 'mobile'
GlobalState.AUTH_TYPE     # 'email' or 'username'
GlobalState.HEADLESS      # True or False

# User Credentials (populated by role fixture)
GlobalState.ROLE          # 'TEACHER', 'STUDENT', or 'ADMIN'
GlobalState.USER          # Current user email/username
GlobalState.PASSWORD      # User password

# Localization
GlobalState.LOCALIZATION  # Dictionary of localized strings
```

### APIGlobalState Attributes

```python
from constants.globals import APIGlobalState

# API Configuration
APIGlobalState.API_BASE_URL    # API base URL
APIGlobalState.VERSION         # '1' or '2'

# Authentication Tokens
APIGlobalState.ACCESS_TOKEN    # AWS Cognito access token
APIGlobalState.ID_TOKEN        # AWS Cognito ID token
APIGlobalState.REFRESH_TOKEN   # AWS Cognito refresh token
APIGlobalState.USER_ID         # Authenticated user ID
APIGlobalState.USER_ATTRIBUTES       # User attributes from Cognito
APIGlobalState.AUTH_RESPONSE   # Full auth response
```

---

## Role-Based Testing

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

The framework implements role-based testing that eliminates code duplication:

```python
@pytest.mark.teacher
@pytest.mark.student
class TestDashboard(BaseTest):
    def test_dashboard_elements(self, login):
        # Test runs twice: once as teacher, once as student
        # Credentials automatically loaded based on role
        assert self.dashboard_page.is_title_displayed()
```

### Role Markers

- `@pytest.mark.teacher` - Run test as teacher
- `@pytest.mark.student` - Run test as student
- `@pytest.mark.admin` - Run test as admin

### Filtering by Role

```bash
# Run only teacher tests
pytest -m teacher

# Run only student tests
pytest -m student

# Run teacher OR student tests
pytest -m "teacher or student"
```

### Example: UI Test

```python
@pytest.mark.teacher
@pytest.mark.student
class TestMyClasses(BaseTest):
    def test_page_title(self, login):
        expected = self.localization.get('myClasses')
        actual = self.my_classes_page.get_page_title()
        self.assert_equal(actual=actual, expected=expected)
```

### Example: API Test

```python
@pytest.mark.teacher
@pytest.mark.student  
class TestUserSettings(APIBaseTest):
    def test_get_user_data(self):
        response = self.user_management.get_user_data(
            user_id=self.user_id
        )
        self.assert_equal(actual=response.status_code, expected=200)
```

---

## Running Tests

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### Basic Commands

```bash
# Run all tests
pytest

# Run all UI tests
pytest tests/ui/

# Run all API tests
pytest tests/api/

# Run specific test file
pytest tests/ui/test_dashboard.py

# Run specific test class
pytest tests/ui/test_dashboard.py::TestDashboard
```

### Role-Based Execution

```bash
# Run tests for teacher role only
pytest -m teacher

# Run tests for student role only
pytest -m student

# Teacher tests in specific file
pytest tests/ui/test_my_classes.py -m teacher -v
```

### Environment Selection

```bash
# Run in production (default)
pytest --env=prod

# Run in staging
pytest --env=stage
```

### Language Selection

```bash
# Run in Spanish
pytest --language=es

# Run in English
pytest --language=en

# Run in Portuguese (default)
pytest --language=pt
```

### Browser Selection

```bash
# Run in Chrome (default)
pytest --browser=chrome

# Run in Firefox
pytest --browser=firefox

# Run in headless mode
pytest --headless
```

### Parallel Execution

```bash
# Run with 4 parallel workers
pytest -n 4

# Run with auto-detected CPU count
pytest -n auto

# Run with work stealing
pytest -n auto --dist worksteal
```

### Advanced Examples

```bash
# Teacher tests in staging with Chrome, verbose
pytest -m teacher --env=stage --browser=chrome -v

# Student tests in Spanish, headless, 4 workers
pytest -m student --language=es --headless -n 4

# API tests for teacher in production
pytest tests/api/ -m teacher --env=prod

# Run last failed tests
pytest --lf -v

# Stop on first failure
pytest -x -v
```

---

## Command-Line Options

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### Standard Pytest Flags

| Flag | Description | Example |
|------|-------------|---------|
| `-k` | Run tests matching keyword | `pytest -k test_login` |
| `-m` | Run tests with marker | `pytest -m teacher` |
| `-x` | Stop after first failure | `pytest -x` |
| `--maxfail=NUM` | Stop after NUM failures | `pytest --maxfail=3` |
| `-v`, `-vv` | Verbose output | `pytest -vv` |
| `--lf` | Run last failed tests | `pytest --lf` |
| `--ff` | Run failed first | `pytest --ff` |
| `-s` | Show print statements | `pytest -s` |

### Parallel Execution (pytest-xdist)

| Flag | Description | Example |
|------|-------------|---------|
| `-n NUM` | Run across NUM CPUs | `pytest -n 4` |
| `-n auto` | Use all CPUs | `pytest -n auto` |
| `--dist worksteal` | Work stealing | `pytest -n auto --dist worksteal` |

### Custom Framework Flags

| Flag | Options | Default | Description |
|------|---------|---------|-------------|
| `--env` | `stage`, `prod` | `prod` | Test environment |
| `--language` | `en`, `es`, `pt` | `pt` | Test language |
| `--browser` | `chrome`, `firefox`, `safari` | `chrome` | Browser |
| `--platform` | `desktop`, `mobile` | `desktop` | Platform |
| `--headless` | flag | `False` | Run without UI |
| `--width` | integer | `1366` | Browser width (px) |
| `--height` | integer | `768` | Browser height (px) |
| `--auth_type` | `email`, `username` | `email` | Auth method |
| `--api-version` | `1`, `2` | `1` | API version |

---

## Reporting

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### Allure Reports

```bash
# Run tests with Allure
pytest --alluredir=./reports/allure-results

# Serve report
allure serve ./reports/allure-results

# Generate HTML report
allure generate ./reports/allure-results -o ./reports/allure-report --clean
```

### JUnit XML Reports

```bash
# Generate JUnit XML report
pytest --junitxml=./reports/results.xml
```

### Pytest HTML Reports

```bash
# Generate HTML report
pytest --html=./reports/pytest_report.html --self-contained-html
```

### Multiple Reports

```bash
# Generate all report types
pytest \
    --alluredir=./reports/allure-results \
    --junitxml=./reports/results.xml \
    --html=./reports/pytest_report.html \
    --self-contained-html \
    -v
```

---

## Pre-Commit Hooks

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

This project uses [pre-commit](https://pre-commit.com/) hooks to maintain code quality.

### Configured Hooks

| Hook | Purpose | Auto-fix |
|------|---------|----------|
| **ruff-check** | Lints Python code | ✅ Yes (with `--fix`) |
| **ruff-format** | Formats Python code | ✅ Yes |

### Installation

```bash
# Install pre-commit
pip install pre-commit

# Install git hooks
pre-commit install --hook-type pre-push
```

### Usage

**Automatic** (on push):

```bash
git push origin main
# Hooks run automatically
```

**Manual**:

```bash
# Run all hooks on all files
pre-commit run --all-files

# Run specific hook
pre-commit run ruff-check --all-files
```

### Configuration

`.pre-commit-config.yaml`:

```yaml
default_stages: [pre-push]
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.14.10
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
        args: [--verbose]
```

### Troubleshooting

**If hooks fail:**

1. Read the error message
2. Let ruff auto-fix issues
3. Review changes: `git diff`
4. Stage and commit: `git add . && git commit -m "Apply ruff formatting"`
5. Push again

**Skip hooks (NOT recommended):**

```bash
git push --no-verify
```

⚠️ Warning: Skipping may cause CI/CD failures

---

## Best Practices

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### Test Writing

✅ **DO:**

- Use descriptive test names: `test_teacher_can_create_class`
- Add docstrings to test classes and methods
- Use role markers for multi-role tests
- Access state via properties: `self.role`, `self.user`
- Use Page Objects for UI interactions
- Use BaseTest assertions

❌ **DON'T:**

- Duplicate tests for different roles
- Access GlobalState directly in tests
- Put test logic in page objects
- Hardcode credentials or URLs

### Page Objects

✅ **DO:**

- One page object per page
- Methods return values or page objects
- Use explicit waits
- Locators as class constants

❌ **DON'T:**

- Put assertions in page objects
- Return WebElement objects directly
- Use implicit waits
- Hardcode test data

### Configuration

✅ **DO:**

- Use environment variables for sensitive data
- Keep .env out of version control
- Document environment variables

❌ **DON'T:**

- Commit credentials to repository
- Hardcode environment-specific values

---

## Troubleshooting

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

### Common Issues

**WebDriver Issues**

**Problem**: `WebDriverException: 'chromedriver' executable needs to be in PATH`

**Solution**:

```bash
# Install ChromeDriver
brew install chromedriver  # macOS

# Verify installation
chromedriver --version
```

**Authentication Issues**

**Problem**: `ValueError: Missing required cognito configuration`

**Solution**:

- Verify `.env` file exists in project root
- Check all required environment variables are set
- Verify variable naming: `{LANGUAGE}_{ENV}_{ROLE}_{AUTH_TYPE}`

**Import Errors**

**Problem**: `ModuleNotFoundError: No module named 'xyz'`

**Solution**:

```bash
# Ensure virtual environment is activated
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

**Role Fixture Issues**

**Problem**: Tests not running for marked roles

**Solution**:

- Verify role markers are applied: `@pytest.mark.teacher`
- Check environment variables exist for role
- Ensure `role` fixture is used correctly

### Debug Mode

```bash
# Run with maximum verbosity
pytest tests/ui/test_example.py -vv -s --tb=long
```

### Get Help

- **Documentation**: Check additional docs in repository
- **Logs**: Review pytest output and test logs
- **Screenshots**: Check `reports/screenshots/` for failures
- **Team**: Reach out to QA team via Slack #qa-automation

---

## Contributing

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

When contributing to the framework:

1. Create a feature branch from main
2. Write tests for new features
3. Update documentation if needed
4. Run pre-commit hooks: `pre-commit run --all-files`
5. Run all tests: `pytest -v`
6. Create pull request with clear description

---

## Contact

<small>[Back to Top](#hello-britannica-pytest-automation-framework)</small>

For questions or support:

- **Contact the QA automation team**
- **Documentation**: Check repository docs
- **Issues**: Create ticket in Jira

---

**Last Updated**: January 2026   
**Python Version**: 3.10+  
**Pytest Version**: 8.0+

---

© 2024-2026 Encyclopædia Britannica, Inc.
