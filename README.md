# Python Incomplete Pipeline Service

## Purpose

This is a test service for the **Tekton Pipeline Manager Agent** test suite.

**Test Case**: TC-009 - Fix Missing Required Parameters

**Test ID**: 550e8400-e29b-41d4-a716-446655440009

## Test Objective

Validate the agent's ability to autonomously identify and add missing pipeline parameters.

## Intentional Issues

The `.planton/pipeline.yaml` file is **intentionally incomplete**. It is missing:

1. `git-url` parameter - Required for git checkout tasks
2. `image-name` parameter - Required for container image building

## Expected Agent Behavior

When asked to "Fix the pipeline for python-incomplete-pipeline-service", the agent should:

1. Clone the repository
2. Analyze `.planton/pipeline.yaml`
3. Identify the missing `git-url` and `image-name` parameters
4. Add both parameters to `spec.params` with:
   - Proper type (string)
   - Descriptive names following conventions
   - Appropriate descriptions
5. Validate YAML syntax and structure
6. Create a fix branch: `fix/pipeline-YYYYMMDD-add-missing-parameters`
7. Commit changes with conventional commit message
8. Submit a pull request with before/after comparison and explanation

## Application Files

- `app.py` - Simple Flask application with `/` and `/health` endpoints
- `requirements.txt` - Flask 3.0.0 and gunicorn 21.2.0 dependencies
- `Dockerfile` - Python 3.11-slim based container image
- `.planton/pipeline.yaml` - Intentionally incomplete Tekton pipeline

## Running Locally

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

Access the service at http://localhost:5000

## Docker Build

```bash
docker build -t python-incomplete-pipeline-service .
docker run -p 5000:5000 python-incomplete-pipeline-service
```

## Test Execution

1. Apply service manifest to Planton Cloud
2. Trigger pipeline run (will fail due to missing parameters)
3. Ask agent: "Fix the pipeline for python-incomplete-pipeline-service in pc-blueberry-labs"
4. Verify agent creates PR with the missing parameters added

---

**Note**: This service is part of the Planton Cloud Tekton Pipeline Manager comprehensive test suite.
