# Architecture

This document outlines the architecture and workflows of the githubauthlib project.

## Component Architecture

```mermaid
graph TB
    subgraph "Operating Systems"
        M[macOS Keychain]
        W[Windows Credential Manager]
        L[Linux libsecret]
    end

    subgraph "Core Library"
        GT[get_github_token]
        TV[TokenValidator]
        EH[ErrorHandler]
        Logger
    end

    M --> GT
    W --> GT
    L --> GT
    GT --> TV
    GT --> EH
    EH --> Logger

    style GT fill:#f9f,stroke:#333,stroke-width:2px
    style TV fill:#bbf,stroke:#333,stroke-width:2px
    style EH fill:#fbf,stroke:#333,stroke-width:2px
```

## CI/CD Pipeline Flow

```mermaid
flowchart TD
    PR[Pull Request] --> Tests
    
    subgraph "Quality Gates"
        Tests --> Format[Black Formatting]
        Format --> Lint[Flake8 Linting]
        Lint --> Coverage[100% Test Coverage]
        Coverage --> Security[Security Scan]
    end
    
    subgraph "SonarCloud"
        Security --> QG[Quality Gate]
        QG --> Vuln[Vulnerability Check]
        Vuln --> Maint[Maintainability Check]
    end
    
    QG --> Merge[Merge to Main]
    Merge --> Tag[Version Tag]
    Tag --> Publish[Publish to PyPI]
    
    style PR fill:#f96,stroke:#333,stroke-width:2px
    style Publish fill:#9f6,stroke:#333,stroke-width:2px
```

## Build and Test Process

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Script as build_and_publish.sh
    participant Venv as Virtual Environment
    participant Tests as Test Suite
    participant Build as Build Process
    
    Dev->>Script: Run Script
    Script->>Venv: Create & Activate
    activate Venv
    Venv->>Tests: Run Black
    Venv->>Tests: Run isort
    Venv->>Tests: Run Flake8
    Venv->>Tests: Run Pytest
    Tests-->>Script: Test Results
    Script->>Build: Build Package
    Build-->>Script: Distribution Files
    Script->>Venv: Deactivate
    deactivate Venv
```

## PyPI Publishing Workflow

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant GA as GitHub Actions
    participant OIDC as OIDC Provider
    participant PyPI as PyPI
    
    GH->>GA: Push Tag
    activate GA
    GA->>OIDC: Request Token
    OIDC-->>GA: Issue Token
    GA->>PyPI: Verify Publisher
    PyPI-->>GA: Confirm Trust
    GA->>PyPI: Upload Package
    PyPI-->>GA: Publish Success
    deactivate GA
```

## Security and Authentication Flow

```mermaid
flowchart LR
    subgraph "Local System"
        App[Application] --> Lib[githubauthlib]
        Lib --> Store[System Keychain]
    end
    
    subgraph "GitHub"
        Store -.-> Git[Git Credentials]
        Git -.-> API[GitHub API]
    end
    
    style App fill:#f9f,stroke:#333,stroke-width:2px
    style Store fill:#bbf,stroke:#333,stroke-width:2px
    style API fill:#fbf,stroke:#333,stroke-width:2px
```

## Development Workflow

```mermaid
gitGraph
    commit id: "initial"
    branch feature
    checkout feature
    commit id: "implement"
    commit id: "test"
    checkout main
    merge feature
    commit id: "v1.0.0" tag: "v1.0.0"
    commit id: "fix" tag: "v1.0.1"
```

## Key Components

1. **Core Library**
   - Token retrieval from system keychains
   - Cross-platform compatibility
   - Error handling and logging

2. **Build System**
   - Virtual environment management
   - Dependency handling
   - Package building

3. **Quality Assurance**
   - Automated testing
   - Code formatting
   - Static analysis
   - Security scanning

4. **CI/CD Pipeline**
   - GitHub Actions automation
   - SonarCloud integration
   - PyPI trusted publishing

5. **Security**
   - OIDC authentication
   - Secure token handling
   - Automated vulnerability scanning

## Directory Structure

```
githubauthlib/
├── .github/
│   ├── workflows/
│   │   └── workflow.yml
│   └── dependabot.yml
├── scripts/
│   └── build_and_publish.sh
├── tests/
│   └── test_*.py
├── githubauthlib/
│   ├── __init__.py
│   └── core.py
├── setup.py
└── README.md
``` 