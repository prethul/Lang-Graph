# LangGraph Workflows

Hands-on notebooks for learning [LangGraph](https://langchain-ai.github.io/langgraph/): building stateful workflows as graphs of nodes and edges, starting from a plain Python workflow and moving to LLM-powered ones with Google Gemini.

## What's Inside

| Notebook | Topic | Uses an LLM? |
|---|---|---|
| [`1_BMI_workflow.ipynb`](1_BMI_workflow.ipynb) | A basic two-node workflow that calculates BMI and labels the category | No |
| [`2_LLM_workflow.ipynb`](2_LLM_workflow.ipynb) | A single-node workflow that sends a question to Gemini and stores the answer in state | Yes |
| [`3_prompt_chaining.ipynb`](3_prompt_chaining.ipynb) | Prompt chaining: generate a blog outline first, then write the full blog from that outline | Yes |

### 1. BMI Workflow
Introduces the core LangGraph building blocks without any LLM:

- **State** defined with a `TypedDict` (`weight_kg`, `height_m`, `bmi`, `category`)
- **Nodes** as plain Python functions: `calculate_bmi` and `label_bmi`
- **Edges** wiring `START → calculate_bmi → label_bmi → END`
- `graph.compile()` and `workflow.invoke(...)` to run it

```
START ──► calculate_bmi ──► label_bmi ──► END
```

Example: `{'weight_kg': 62, 'height_m': 1.60}` gives a BMI of `24.22` with the category `OverWeight`.

### 2. LLM Workflow
A one-node graph (`START → llm_qa → END`) that:

- Loads the API key from `.env` with `python-dotenv`
- Calls `gemini-2.5-flash` through `langchain-google-genai`
- Reads `question` from state and writes the model's `answer` back to state

### 3. Prompt Chaining
A two-step LLM pipeline where the output of one node feeds the next:

```
START ──► create_outline ──► create_blog ──► END
```

Given a blog `title`, the first node generates a detailed `outline`, and the second node writes the full `content` based on that outline. The state holds `title`, `outline` and `content`.

## Tech Stack

- Python
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [LangChain Google GenAI](https://python.langchain.com/docs/integrations/chat/google_generative_ai/) (`gemini-2.5-flash`)
- python-dotenv
- Jupyter Notebook

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prethul/Lang-Graph.git
cd Lang-Graph
```

### 2. Create a virtual environment

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install langgraph langchain-google-genai python-dotenv jupyter ipykernel
```

### 4. Add your Gemini API key

Create a `.env` file in the project root (it is already listed in `.gitignore`, so it will not be committed):

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

You can get a key from [Google AI Studio](https://aistudio.google.com/app/apikey). Notebook 1 does not need a key.

### 5. Run the notebooks

```bash
jupyter notebook
```

Open the notebooks in order (`1_` → `2_` → `3_`) and run the cells top to bottom.

> **Note:** The graph visualisation cells (`draw_mermaid_png()`) render the diagram through an online Mermaid service, so they need an internet connection.

## How a LangGraph Workflow Is Built

Every notebook follows the same pattern:

1. **Define the state**, a `TypedDict` that carries data between nodes.
2. **Write node functions** that take the state, update it and return it.
3. **Build the graph** with `StateGraph(State)`, then `add_node(...)` and `add_edge(...)`.
4. **Compile** with `graph.compile()`.
5. **Invoke** with an initial state and read the final state.

## Project Structure

```
Lang-Graph/
├── 1_BMI_workflow.ipynb
├── 2_LLM_workflow.ipynb
├── 3_prompt_chaining.ipynb
├── .gitignore
└── README.md
```

## Roadmap

Ideas for extending this repo:

- Conditional edges and branching
- Parallel workflows
- Iterative workflows (loops with a stop condition)
- Tool use and agents
- Memory and persistence (checkpointing)

## Author

**Dipto Howlader Prethul**
[GitHub](https://github.com/prethul) · [LinkedIn](https://www.linkedin.com/in/dipto-howlader-prethul-603808333/)
