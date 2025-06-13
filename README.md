# agent-contractor

A framework for orchestrating LLM agents, managing runtime processes, and validating system governance and execution contracts.

agent-contractor is a comprehensive system designed to manage the lifecycle, communication, and compliance of multiple Large Language Model (LLM) agents within a managed runtime environment. It provides the necessary tools to define complex agent workflows, enforce execution contracts, manage process lifecycles, and validate system governance for complex AI operations.

## Features

*   **LLM Agent Orchestration:** Comprehensive capabilities to define, execute, and manage the behavior of LLM agents through specialized orchestrators.
*   **Runtime Process Management:** Tools for tracking and managing the lifecycle of run-time processes associated with agents.
*   **Governance & Contract Validation:** System designed to enforce execution contracts and manage system governance using mechanisms like `snc_governance_v2` and security gates (`sha_gate`).
*   **Modular Agent Definition:** Components for defining agent objectives, skills (`skill_registry`), data flows, and object models (`object_model`) tied directly to runtime execution.
*   **Database Integration:** Tools for retrieval and design of data layer requirements (`slayer_search_design`, `fm_retrieval`).
*   **Secure Operations:** Implementing security checks and access control mechanisms, including Role-Based Access Control (RBAC) validation.
*   **System Adapters:** Integration points for underlying runtime environments using various adapters (`firecracker_runtime_adapter`).
*   **Testing and Validation:** Robust unit and integration testing suite to ensure the correctness of orchestration logic, flow control, and contract enforcement.

## Setup

This project utilizes Terraform for infrastructural configuration and Python scripts for core operational logic.

### Prerequisites

*   Python 3.x
*   Terraform (for infrastructure configuration)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev2/agent-contractor.git
    cd agent-contractor
    ```

2.  **Configure Terraform:**
    Run the initialization script (details abstracted in `terraform_config.tf`) to provision the necessary supporting infrastructure.
    ```bash
    terraform init
    terraform plan
    terraform apply
    ```

### Running Components

The core functionality is accessed via scripts, such as the CLI tools:

*   **Execution and System CLI:** Use `src/terradev_cli.py` for executing agent workflows and managing run-time tasks.
*   **Agent Logic:** Logic for coordinating LLM behavior resides in `src/agent/llm_orchestrator.py` and `src/agent/orchestrator_executor.py`.

## Structure

The repository is organized into modules for core management, agent components, database interaction, networking, and utilities:

*   **`src/agent/`**: Contains all components related to agent definition, orchestration, memory services, and governance.
*   **`src/core/`**: Holds fundamental runtime and conversation flow management logic.
*   **`src/db/`**: Manages structured data retrieval and system designs related to state management.
*   **`src/network/`**: Defines adapters for interacting with runtime systems.
*   **`tests/`**: Contains testing fixtures and validation scripts to ensure system correctness.
*   **`variables.tf` / `terraform_config.tf`**: Configuration files for infrastructure provisioning.
*   **`*`.py, *`.tf`**: Implementation and configuration files.