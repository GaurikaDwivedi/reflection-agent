# Reflection Agent

A multi-turn tweet generation and refinement system using LangGraph and LLMs. This agent iteratively generates tweets and incorporates feedback through a reflection mechanism to produce optimized, viral-worthy content.

## Overview

The Reflection Agent implements an agentic workflow that:
1. **Generates** initial tweets based on user input or previous feedback
2. **Reflects** on generated tweets with critique and recommendations
3. **Iterates** between generation and reflection until convergence

This approach ensures high-quality tweet content through continuous refinement cycles.

## Architecture

The project uses **LangGraph** to build a stateful graph with two main nodes:

- **Generation Node**: Uses a Twitter techie influencer assistant persona to generate or refine tweets based on user requests and critique
- **Reflection Node**: Uses a Twitter influencer grader persona to provide detailed critique and recommendations

The workflow automatically terminates after 6 messages to prevent infinite loops.

## Features

- 🔄 **Iterative Refinement**: Automatic generation and reflection cycles
- 💬 **Multi-turn Conversation**: Maintains message history throughout the refinement process
- 🤖 **LLM-powered**: Built on LangChain and LLaMA via Ollama
- 📊 **Graph Visualization**: Built-in Mermaid diagram generation for workflow visualization

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.ai/) installed and running locally
- LLaMA 3.2 model (or compatible Ollama model)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd reflection-agent
```

2. Install dependencies using Poetry:
```bash
poetry install
```

3. Set up environment variables by creating a `.env` file:
```bash
# Add any required environment variables here
```

4. Ensure Ollama is running with the LLaMA 3.2 model:
```bash
ollama run llama3.2:3b
```

## Usage

Run the agent with a sample tweet improvement request:

```bash
python main.py
```

This will:
1. Start with a sample tweet about LangChain's tool calling feature
2. Generate an optimized version
3. Reflect on the generated tweet with critique
4. Iterate until the workflow converges

### Example Output

The agent will output:
- The Mermaid diagram of the workflow graph
- Intermediate generation and reflection results
- The final optimized tweet

## Project Structure

```
reflection-agent/
├── main.py           # Main entry point and graph workflow definition
├── chains.py         # LLM chains for generation and reflection
├── pyproject.toml    # Project configuration and dependencies
└── README.md         # This file
```

## Configuration

### LLM Model

You can modify the LLM model in `chains.py`:

```python
llm = ChatOllama(
    model="llama3.2:3b",  # Change to desired model
    temperature=0
)
```

Options: `llama3`, `llama2`, `mistral`, etc. (must be available via Ollama)

### Prompts

Customize the system prompts in `chains.py`:
- **reflection_prompt**: Adjust the grading criteria for tweets
- **generation_prompt**: Modify the generation instructions

### Iteration Limit

Control the maximum number of iterations in `main.py`:

```python
def should_continue(state: MessageGraph):
    if len(state["messages"]) > 6:  # Adjust this number
        return END
    return REFLECT
```

## Dependencies

- **langchain** (≥1.0.7): LLM framework for building chains
- **langchain-ollama** (≥1.0.0): Ollama integration for LangChain
- **langgraph** (≥1.0.3): Graph-based agent orchestration
- **python-dotenv** (≥1.2.1): Environment variable management
- **black** (≥25.11.0): Code formatting
- **isort** (≥7.0.0): Import sorting

## How It Works

1. **Initialization**: The user provides an initial tweet or request
2. **Generation Phase**: The generate chain creates an improved tweet
3. **Continuation Check**: If message count ≤ 6, proceed to reflection
4. **Reflection Phase**: The reflect chain provides critique
5. **Loop**: Returns to generation with feedback incorporated
6. **Termination**: Stops when message count exceeds 6

## Extending the Agent

### Add Custom Prompts
Modify the prompts in `chains.py` to target different content types (LinkedIn posts, blog titles, product descriptions, etc.)

### Change Termination Condition
Implement different stopping criteria in the `should_continue` function

### Add New Nodes
Extend the graph with additional specialized nodes (e.g., fact-checking, audience analysis)

## Troubleshooting

### Ollama Connection Error
Ensure Ollama is running:
```bash
ollama serve
```

### Model Not Found
Download the required model:
```bash
ollama pull llama3.2:3b
```

### Import Errors
Reinstall dependencies:
```bash
poetry install --no-cache
```

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## References

- [LangChain Documentation](https://python.langchain.com)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph)
- [Ollama Models](https://ollama.ai/library)
