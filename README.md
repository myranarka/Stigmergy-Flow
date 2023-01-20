# Stigmergy-Flow

A comprehensive testing and synchronization framework for AI agent behaviors, policy adherence, and dynamic environment flow management. Stigmergy-Flow provides a robust architecture for orchestrating complex AI interactions, tracking state changes across multiple agents, enforcing policy adherence, and managing dynamic environmental feedback loops within simulated or real-world scenarios.

## ✨ Features

*   **AI Agent Synchronization:** Framework designed to synchronize the behaviors, states, and flows of multiple AI agents (a "swarm") in a coordinated manner.
*   **Dynamic Flow Management:** Capabilities for managing and tracking the dynamic flow of an environment, allowing agents to respond intelligently to shifting conditions.
*   **Policy Adherence Enforcement:** Core logic for verifying that AI agent actions adhere to defined policies and system constraints (`src/core/policy.py`).
*   **Comprehensive Testing Suite:** Extensive testing modules ensure reliability across various components, including integration testing (`test_mcp_integration.py`), migration verification, learning flow validation, and state synchronization checks.
*   **Policy & Model Integration:** Seamless integration with external models (e.g., Anthropic provider) and mechanisms for fetching necessary data (`src/api/anthropic_provider.py`, `src/utils/config_handler.py`).
*   **Evidence & Data Store:** Secure persistence of critical system information, evidence, and game entity data using SQLite3 integration (`src/db/sqlite3_manager.py`, `src/db/evidence_store.py`).
*   **Advanced Behavioral Analysis:** Includes logic for calculating alpha metrics (`src/core/alpha_calculation.py`), reranking strategies (`src/core/reranker_logic.py`), and complex decision making via prose deciders (`src/core/prose_decider.py`).
*   **Environment Visualization & Tracking:** Utilities for visualizing collision patterns (`src/utils/collision_visualization.py`) and identifying data correlations (e.g., duplicate number finding, mood engine).

## 🚀 Setup Instructions

### Prerequisites

*   Python 3.x
*   Cargo (for potential Rust-related dependencies via `cargo.toml`)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/myranarka/Stigmergy-Flow.git
    cd Stigmergy-Flow
    ```

2.  **Install Dependencies:**
    Install necessary Python packages using the project manifest:
    ```bash
    pip install -r pyproject.toml
    ```
    *Note: Ensure all necessary environment variables and configuration files (e.g., `system_prompt.toml`) are properly configured before running.*

3.  **Run Migration Scripts (If Necessary):**
    For initial setup or schema migrations, execute the migration script:
    ```bash
    python migration.py
    ```

## ⚙️ Project Structure Overview

The Stigmergy-Flow framework is structured to separate concerns effectively between core agent logic, external API interactions, data persistence, and rigorous testing utilities.

| Directory/File | Purpose |
| :--- | :--- |
| `src/core/` | Contains the primary AI decision-making logic, policy enforcement, and behavioral algorithms (e.g., `policy.py`, `merging_logic.py`, `alpha_calculation.py`). |
| `src/api/` | Handles external integrations with model providers and network synchronization services (`anthropic_provider.py`, `sync_server.py`). |
| `src/db/` | Manages all persistent data storage, including evidence logs and game entity details (`sqlite3_manager.py`, `evidence_store.py`). |
| `src/utils/` | Utilities for data processing, tokenization, hashing, configuration handling, and visualization (`tokenizers.py`, `generate_hash_vectors.py`, `config_handler.py`). |
| `static_server.py` | Handles serving static assets or interfacing with the host environment. |
| `tests/` | Contains a comprehensive suite of automated tests verifying the correctness, integration, and stability of all framework components. |

## 🤝 Contributing

Contributions are welcome! Please refer to the contribution guidelines for submitting pull requests and improving the Stigmergy-Flow framework.