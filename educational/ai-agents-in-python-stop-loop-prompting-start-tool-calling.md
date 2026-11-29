# AI Agents in Python: Stop Loop-Prompting, Start Tool-Calling

_How I built a self-correcting Python agent at 1 AM using just `smolagents` and 20 lines of code._

## Scroll-stopping hooks

**Hook 1.** I spent 3 hours last night re-inventing a while-loop for GPT-4 before realizing Python already solved this.

**Hook 2.** Most 'AI agents' are just expensive `while True` loops with bad error handling.

**Hook 3.** If your agent crashes the moment an API returns a 404, you didn't build an agent—you built a brittle script.

**Hook 4.** Stopped using LangChain for basic local agents. Here is the 15-line setup that actually works.

**Hook 5.** Building an AI agent isn't about writing complex prompts; it's about giving an LLM a Python interpreter and getting out of the way.

## 7 tips that actually move the needle

### Tip 1. Use HuggingFace `smolagents` for lightweight, code-first execution
_Why it matters:_ It passes raw Python code to the LLM instead of clumsy JSON blobs, dropping latency significantly.

```python
from smolagents import CodeAgent, HfApiModel
agent = CodeAgent(tools=[], model=HfApiModel())
```

### Tip 2. Decorate custom Python functions with `@tool` to expose them
_Why it matters:_ The library auto-extracts type hints and docstrings into the LLM's system prompt.

```python
@tool
def fetch_user(user_id: int) -> dict:
    """Fetches user data by ID."""
    return {"id": user_id, "status": "active"}
```

### Tip 3. Set `max_steps` low during local dev to avoid infinite money-burn loops
_Why it matters:_ If an agent gets stuck in a logic loop, it will eat your API credits in minutes without a cap.

```
agent.run("Fix this bug", max_steps=3)
```

### Tip 4. Pass a sandboxed local environment using `DuckDuckGoSearchTool` for live context
_Why it matters:_ Prevents the model from hallucinating outdated URLs or stale package versions.

```python
from smolagents import DuckDuckGoSearchTool
agent = CodeAgent(tools=[DuckDuckGoSearchTool()], model=model)
```

### Tip 5. Log raw agent thought traces using Python's standard `logging` module
_Why it matters:_ You can't debug agent failures unless you read the exact code step it tried to execute.

```python
import logging
logging.basicConfig(level=logging.INFO)
```

### Tip 6. Use `LiteLLM` as a proxy if switching between Ollama and OpenAI
_Why it matters:_ It keeps your code vendor-agnostic so you can test locally on Llama 3 before deploying to GPT-4o.

```python
from smolagents import LiteLLModel
model = LiteLLModel(model_id="ollama/llama3")
```

### Tip 7. Enforce strict return types on custom tools using Pydantic models
_Why it matters:_ LLMs fail predictably when tool output schema shifts unexpectedly.

```
class QueryResult(BaseModel):
    count: int
    items: list[str]
```

## Step-by-step procedure

### 1. Install the core dependencies
Grab `smolagents` for the execution runtime and `duckduckgo-search` for external access.

```python
pip install smolagents duckduckgo-search
```

### 2. Initialize your model provider
Set up your model reference—we'll use HuggingFace's free inference end-point for testing.

```python
from smolagents import HfApiModel, CodeAgent
model = HfApiModel(model_id="Qwen/Qwen2.5-Coder-32B-Instruct")
```

### 3. Define a custom tool using native Python
Write a standard Python function with explicit type annotations and a clear docstring.

```python
from smolagents import tool

@tool
def calculate_discount(price: float, discount_pct: float) -> float:
    """Calculates final price after applying a percentage discount."""
    return price * (1 - discount_pct / 100)
```

### 4. Instantiate the agent with your tools
Pass your tool list into `CodeAgent`. This gives the LLM direct code-execution capabilities over these functions.

```
agent = CodeAgent(tools=[calculate_discount], model=model)
```

### 5. Run a multi-step query and verify output
Ask the agent to solve a task that requires using the tool. Watch it plan, call the function, and return the result.

```python
result = agent.run("If a laptop costs $1200 and has a 15% discount, what is the final price?")
print(result)
```

## The mistake almost everyone makes

> ⚠️  Writing docstrings without clear argument definitions. LLMs rely heavily on the docstring to map parameters—if you skip parameter descriptions, the agent will pass garbage inputs or crash during tool execution. Fix it by using standard Google or NumPy style docstrings for every `@tool`.

## X / Twitter thread (copy-paste ready)

**1/** Most dev tutorials overcomplicate AI agents with 500 lines of boilerplate.

**2/** Spent last night breaking down how agent loops actually function. You don't need massive frameworks.

**3/** 1/ Stop using JSON schema strings for tools. Use code-exec agents like HuggingFace `smolagents`. The model just writes clean Python calls.

**4/** 2/ Always annotate your tool arguments explicitly. The LLM reads the docstring and types to build the execution context.

**5/** 3/ Cap your max steps locally (`max_steps=3`). Ask me how I burned $12 on an infinite retry loop at 1:30 AM.

**6/** Build simple tools, give the model execution access, and step back. Code snippet above.

## LinkedIn version

I went down a rabbit hole at 1 AM trying to build a simple task automation agent for CoderFact.

My first attempt was classic over-engineering: nested prompts, parsing raw JSON strings from the model, and writing custom retry logic when the output formatting broke. It was brittle, slow, and hard to debug.

The breakthrough came when I stopped treating the LLM as a text completion engine and started treating it as a Python code generator with access to explicit functions.

By using lightweight execution runtimes like HuggingFace's `smolagents`, you bypass the JSON parsing step entirely. You define a standard Python function with a docstring, mark it with `@tool`, and pass it to the agent. The model writes Python code to call your function, executes it in a sandboxed runtime, and uses the result to finish the task.

If you're building your first agent this week, keep it minimal. Cap your steps, enforce type hints, and let the model write code instead of unstructured text.

python #ai #softwareengineering #webdevelopment #automation

_Tags: python, aiagents, developer, automation_

---
*By Suman Giri — built with the CoderFact engine.*