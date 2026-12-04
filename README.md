# Cloud CI Monitoring Lab (`cloud-ci-monitoring-lab`)

An automated Continuous Integration (CI) and DevOps observability demonstration built with **GitHub Actions** and **Python**. This repository showcases how declarative YAML workflows automate code validation, runtime diagnostics, failure detection, and log-based monitoring on every push to the `main` branch.

---

## 📋 Overview

In modern DevOps workflows, Continuous Integration ensures that every code change is automatically verified in a clean, reproducible environment. This project implements a GitHub Actions pipeline (`CI Pipeline`) that:
1. Triggers automatically on every `push` event.
2. Provisions an isolated Ubuntu Linux runner (`ubuntu-latest`).
3. Checks out the repository source code and configures a Python 3.x environment.
4. Executes the target Python application (`app.py`) and logs diagnostic runtime metadata.
5. Provides granular step-by-step execution logs for monitoring, troubleshooting, and debugging.

---

## 📂 Repository Structure

```text
cloud-ci-monitoring-lab/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI workflow definition
├── app.py                  # Sample Python application script
└── README.md               # Project documentation
```

---

## ⚙️ CI/CD Workflow Architecture

The pipeline is defined in `.github/workflows/ci.yml` and follows a sequential, observable execution lifecycle:

```yaml
name: CI Pipeline

# Trigger pipeline on every push to the repository
on:
  push:

jobs:
  build:
    # Use a fresh Ubuntu runner for the job
    runs-on: ubuntu-latest

    steps:
      # Step 1: Checkout the repository
      - name: Checkout repository
        uses: actions/checkout@v4

      # Step 2: Set up Python environment
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.x'

      # Step 3: Run the application
      - name: Run application
        run: python app.py

      # Step 4: Diagnostic enhancement step
      - name: Print Python Version
        run: python --version

      # Step 5: Confirmation message
      - name: Build Success
        run: echo "CI Pipeline executed successfully!"
```

### Key Pipeline Stages
| Step | Action / Command | Purpose |
| :--- | :--- | :--- |
| **Checkout repository** | `actions/checkout@v4` | Clones the repository contents onto the GitHub runner. |
| **Set up Python** | `actions/setup-python@v5` | Configures Python `3.x` in the runner environment. |
| **Run application** | `python app.py` | Executes the main application and validates runtime output. |
| **Print Python Version** | `python --version` | Outputs the exact Python interpreter version (e.g., `Python 3.15.2`) for environment observability. |
| **Build Success** | `echo "CI Pipeline executed successfully!"` | Confirms clean pipeline completion in the execution logs. |

---

## 🔍 Observability & Debugging Lifecycle

This project also demonstrates how CI logs serve as the first layer of DevOps observability through an intentional failure-and-recovery cycle:

1. **Baseline Run (`#1`):** Validated initial pipeline setup, runner provisioning, and clean execution (`CI/CD Lab running successfully`).
2. **Simulated Failure (`#2`):** Intentionally modified the workflow step to reference a non-existent script (`python app2.py`). The pipeline failed automatically with exit code `2` (`[Errno 2] No such file or directory`), isolating the exact misconfiguration in the **Run application** step logs.
3. **Root-Cause Remediation (`#3`):** Restored the target filename to `python app.py`, pushed the fix, and confirmed automated recovery with a passing build.
4. **Pipeline Enhancement (`#4`):** Added the `Print Python Version` diagnostic step to improve runtime transparency across future builds.

---

## 🚀 Getting Started Locally

To run or test the application locally before pushing changes:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/richmondkwameannan/cloud-ci-monitoring-lab.git
   cd cloud-ci-monitoring-lab
   ```

2. **Run the Python script:**
   ```bash
   python3 app.py
   ```
   **Expected Output:**
   ```text
   CI/CD Lab running successfully
   ```

3. **Trigger the CI Pipeline:**
   Any commit pushed to the repository will automatically trigger the workflow under the **Actions** tab on GitHub.

---

## 👥 Authors & Acknowledgments

* **Maintainer:** Richmond Kwame Annan (`@richmondkwameannan`) — *Beta Group*
* **Program:** Azubi Africa Cloud Computing & DevOps Lab
