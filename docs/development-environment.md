# Development Environment

## Overview

The Data Structures and Algorithms Lab uses Visual Studio Code as its primary development environment, with isolated Python dependencies and workspace-specific Java runtime configurations.

## Technology Baseline

| Component | Version or configuration |
|---|---|
| Python | 3.14.3 |
| Java | Microsoft OpenJDK 21 LTS |
| Java compatibility | Java 17 LTS retained for existing projects |
| IDE | Visual Studio Code |
| Terminal | PowerShell |
| Version control | Git |
| Remote repository | GitHub |
| Python environment | venv |

## Python Environment Setup

Create a dedicated virtual environment from the repository root:

```powershell
py -3.14 -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

In VS Code, use `Python: Select Interpreter` to select the Python executable within `.venv\Scripts`.

Validate the interpreter:

```powershell
python --version
python -c "import sys; print(sys.executable)"
```

The virtual environment is excluded from version control through `.gitignore`.

## Java Environment Setup

The lab targets Java 21 LTS for modern enterprise development compatibility.

Multiple JDK versions can coexist on the same machine. Java 17 is retained for existing coursework and application compatibility, while Java 21 is selected for this workspace.

Workspace-specific Java configurations include:

- `java.configuration.runtimes`
- `terminal.integrated.env.windows`
- `JAVA_HOME`
- `PATH`

The local `.code-workspace` file contains machine-specific JDK installation paths and is maintained outside the repository.

Validate the workspace configuration:

```powershell
java --version
javac --version
$env:JAVA_HOME
```

All three commands should reference Java 21.

## VS Code Extensions

Recommended extensions are defined in `.vscode/extensions.json`.

These provide:

- Python language support and debugging
- Python virtual environment management
- Java language support
- Java debugging and testing
- Maven integration
- IntelliSense

## Repository Setup

For a new development machine, clone the existing repository:

```powershell
git clone https://github.com/erayco92/data-structures-and-algorithms-lab.git
cd data-structures-and-algorithms-lab
code .
```

Create the Python virtual environment and configure the Java runtime after cloning.

## Troubleshooting

| Issue | Resolution |
|---|---|
| GitHub push returns HTTP 403 | Verify the account used by Git Credential Manager and its repository permissions. |
| Incorrect Python interpreter | Select the project's virtual environment in VS Code. |
| Terminal reports Java 17 instead of Java 21 | Verify workspace terminal settings and reopen the integrated terminal. |
| Java runtime configuration shows no projects | Create or open a Java project before inspecting project-specific runtime information. |
| Empty directories missing from GitHub | Git tracks files rather than empty directories. |

## Validation Results

| Validation | Result |
|---|---|
| Local Git repository initialized | Passed |
| GitHub remote configured | Passed |
| Initial push and upstream tracking | Passed |
| Python installation | Passed |
| Python virtual environment | Passed |
| VS Code extension availability | Passed |
| Java 21 runtime and compiler | Passed |
| Workspace-specific JAVA_HOME | Passed |
| Java project-level runtime | Pending first Java project |

## Configuration Principles

- Keep project dependencies isolated.
- Select technology versions based on project requirements.
- Exclude generated files and sensitive configurations from version control.
- Maintain shareable editor configurations in the repository.
- Keep machine-specific installation paths outside the repository.
- Document and validate configuration changes before implementation.