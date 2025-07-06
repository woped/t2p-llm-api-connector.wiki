Description: This page explains how to run unit tests and check code coverage.

**Content**:

- **Run All Tests**:
  ```bash
  python -m unittest discover -s tests -p "test_*.py"
  ```
  - `-s tests`: Specifies the directory containing the test files.
  - `-p "test_*.py"`: Ensures all Python test files in the directory are included.

- **Run Tests with Flask**:
  ```bash
  flask test
  ```
  - Alternative method to run tests using Flask's built-in test command.

- **Run Specific Test Module**:
  ```bash
  python -m unittest tests.test_routes
  python -m unittest tests.test_llm_service
  ```

- **View Coverage Report**:
  ```bash
  coverage run -m unittest discover -s tests -p "test_*.py"
  coverage report -m
  ```

- **Generate HTML Coverage Report**:
  ```bash
  coverage html
  ```
  - Creates an interactive HTML report in the `htmlcov/` directory.
  - Open `htmlcov/index.html` in your browser to view detailed coverage.

- **Run Tests with Pytest** (if configured):
  ```bash
  pytest tests/
  pytest tests/ --cov=app --cov-report=html
  ```