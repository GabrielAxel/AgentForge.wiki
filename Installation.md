# Installation

This page outlines the steps for installing and setting up AgentForge.

## Prerequisites
- **Python 3.8+** (Recommended 3.9+)
- **pip** (Usually comes bundled with Python)
- (Optional) A virtual environment tool like `venv` or `conda` to isolate dependencies

## Steps

1. **Clone the Repository (if developing locally)**
   ```bash
   git clone https://github.com/GabrielAxel/AgentForge.git
   cd AgentForge

2. Install Dependencies

   You can install dependencies from the requirements.txt file:
    pip install -r requirements.txt
   
   Or install the package in editable mode:
   pip install -e .

# Verify Installation

   python -c "import agentforge; print('AgentForge installed successfully!')"

   If you see the message without errors, the installation is complete.

# Additional Configuration

- GPU/Accelerator: If you plan on doing any heavy computation or rely on GPU-based workloads, ensure that your environment is set up with CUDA drivers (if applicable).
- API Keys: AgentForge can integrate with OpenAI’s GPT-4 or other LLM APIs. Make sure to set your API keys in environment variables or configuration files.

Once installed, you’re ready to build, train, and orchestrate your own agent-based systems.


---

## 3. Getting Started

**Filename**: `Getting-Started.md`

```markdown
# Getting Started

Welcome to AgentForge! This guide will help you build your first multi-agent system.

---

## 1. Project Setup

After following the [Installation](./Installation) steps, you should have AgentForge installed. Ensure you have any required API keys set as environment variables, for example:

```bash
export OPENAI_API_KEY="YOUR_OPENAI_API_KEY"


