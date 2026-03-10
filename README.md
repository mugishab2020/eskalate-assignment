# AI Experts Assignment (Python)

# Running Tests Locally

1. Create a virtual environment

python -m venv venv

2. Activate the environment

# Linux / macOS

source venv/bin/activate

# Windows

venv\Scripts\activate

3. Install dependencies

pip install -r requirements.txt

4. Run the test suite

python -m pytest -v

Expected result:

5 passed

# Running Tests with Docker

The project includes a Dockerfile so tests can run in a clean, reproducible environment.

# Build the Docker image

docker build -t python-assignment .

# Run the tests

docker run python-assignment

The container runs the test suite automatically using:

python -m pytest -v

# Dependencies

Dependencies are pinned in `requirements.txt` to ensure reproducible builds.

Example format:

pytest==8.3.3
......
......

# Bug Fix

A bug existed in the token refresh logic in "Client.request()".

The refresh condition did not correctly handle cases where oauth2_token was a dictionary so it resulted in API requests being sent without an Authorization header.

The fix ensures that any token that is not a valid OAuth2Token instance triggers a refresh.

Check the file called "EXPLANATION.md" for a detailed explanation of the issue and the fix.

# Running the Project in CI-style Environment

The Docker container runs the tests by default using:

CMD ["python", "-m", "pytest", "-v"]

This ensures the project behaves the same in local development and automated environments.
