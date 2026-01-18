# Python Presentation

This repository contains an automated pipeline that generates a well-designed PowerPoint deck about Python and commits it to the repository.

Generated file: `python-overview.pptx`

How it works:
- A GitHub Actions workflow runs on each push to `main`.
- It uses a Python script (`generate_python_presentation.py`) to create the PowerPoint.
- The workflow commits the generated `python-overview.pptx` back to the repository.

You can download the latest presentation from the repository after the workflow completes.
