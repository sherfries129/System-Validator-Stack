# System-Validator-Stack

A modular framework designed for testing, provisioning, and executing complex agent-based systems and high-throughput data flows. This framework provides a comprehensive set of tools and utilities for managing system configurations, orchestrating agent execution, handling complex API interactions, and ensuring data integrity.

## ✨ Features

*   **Modular Agent Execution:** Core capabilities focused on running, managing, and orchestrating various agent-based processes.
*   **System and Flow Validation:** Tools dedicated to testing and verifying the functionality and data integrity of data flows.
*   **Configurable Environments:** Robust system for configuration management, utilizing TOML files for dependency, service, and execution settings.
*   **API & Interfacing Layer:** Dedicated modules for implementing agent interfaces, taxonomy resolution, and external data endpoint storage.
*   **Advanced System Prompts:** Integration of system prompts and template loading for context-aware agent behavior.
*   **Testing Suite:** Extensive test coverage to validate the functionality of core systems, cache mechanisms, and critical execution paths.
*   **Networking:** Built-in capabilities for communicating and synchronization via WebSocket protocols (ASGI).
*   **Scheduled Tasks:** Support for cron-based triggering of automated validation processes.

## 🚀 Setup

This project requires Python and standard tooling to set up the environment.

### Prerequisites

*   Python 3.x
*   Git

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/sherfries129/System-Validator-Stack.git
    cd System-Validator-Stack
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    Use the provided project file for environment management.
    ```bash
    pip install -r pyproject.toml
    ```

4.  **Configure System Parameters:**
    Initial setup requires populating the framework's configuration files. Review `module_config.toml`, `supabase_config.toml`, and `config.toml` to define system structure, agent parameters, and API endpoints, respectively.

## 📐 Architecture Overview

The System-Validator-Stack is structured into Core, API, Database, and Utility modules, built to ensure modularity and ease of extension.

*   **Core System ($\text{src/core}$):** Contains the foundational logic for the framework, including backend processes (e.g., $\text{glm\_mtp\_backend.py}$), agent execution handling ($\text{agent\_execution\_utils.py}$), and screen/template management.
*   **API Layer ($\text{src/api}$):** Provides external interfaces for system interaction, including $\text{assembly\_spec\_resolver.py}$ and $\text{taxonomy\_interface.py}$, enabling controlled data routing.
*   **Database Layer ($\text{src/db}$):** Manages persistence and storage using classes like $\text{endpoint\_store.py}$ and $\text{store\_handler.py}$.
*   **Utility and Networking ($\text{src/utils}$, $\text{src/network}$):** Houses reusable components for managing system prompts ($\text{system\_prompts.py}$), session orchestration, and handling network communication ($\text{websocket\_asgi.py}$).
*   **Configuration Management ($\text{config}$, $\text{module}$ files):** All external runtime settings are driven by a hierarchical configuration system in TOML format.
*   **Testing Layer ($\text{tests}$):** Includes comprehensive validation tests for all core components, performance metrics (e.g., cache performance $\text{test\_filesystem\_cache.py}$), power management logic, and specific system tests ensuring the robust operation of the framework.