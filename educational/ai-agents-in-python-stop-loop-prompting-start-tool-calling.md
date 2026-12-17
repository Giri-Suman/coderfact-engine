# AI Agents in Python: Stop Loop-Prompting, Start Tool-Calling

_How I finally got an LLM to reliably run Python scripts instead of hallucinating shell commands at 1am._

## Scroll-stopping hooks

**Hook 1.** I spent three hours last night trying to get an LLM to check a stock price, only for it to pretend it checked and hallucinate a random number.

**Hook 2.** Most 'AI agent' tutorials are just 400 lines of regex parsing JSON out of a raw completion response—stop doing that.

**Hook 3.** If your AI agent breaks the moment the LLM forgets a trailing comma in a JSON block, you built a brittle parser, not an agent.

**Hook 4.** Wrote my first Python agent that actually executes local terminal commands without melting down—turns out native tool calling was all I was missing.

**Hook 5.** Stop prompting LLMs with 'you are a helpful assistant that uses tools' and start passing actual function signatures.

## 7 tips that actually move the needle

### Tip 1. Use LangChain's `@tool` decorator to bind Python functions directly
_Why it matters:_ It automatically builds the JSON schema for the LLM so you don't have to write manual prompts describing your parameters.

```python
@tool
def fetch_user(user_id: int) -> dict:
    """Fetches a user profile by ID."""
    return db.get(user_id)
```

### Tip 2. Set `temperature=0` when executing structured tool calls
_Why it matters:_ You want deterministic argument passing, not creative interpretation of your API parameters.

```
llm = ChatOpenAI(model="gpt-4o", temperature=0)
```

### Tip 3. Enforce strict schema validation using Pydantic `BaseModel`
_Why it matters:_ Prevents the model from passing strings into integer fields before execution ever hits your tool code.

```
class QueryArgs(BaseModel):
    limit: int = Field(description="Max records to pull")
```

### Tip 4. Wrap tool execution in a try-except block that returns error traces to the model
_Why it matters:_ LLMs can self-correct runtime errors if you feed the stack trace back into the message history.

```
except Exception as e:
    return f"Tool execution failed: {str(e)}. Try alternative parameters."
```

### Tip 5. Use `langgraph` state machines instead of while-loops for agent execution
_Why it matters:_ Raw while-loops make infinite API calls when the model gets stuck; state graphs let you cap execution cycles.

```
builder = StateGraph(AgentState)
builder.add_node("agent", call_model)
builder.add_node("tools", ToolNode(tools))
```

### Tip 6. Log tool input and output payloads using `rich.console`
_Why it matters:_ Debugging agent loops without clear visual cues for model decisions vs code outputs will drive you insane at night.

```python
from rich import print
print(f"[bold blue]Tool Call:[/bold blue] {response.tool_calls}")
```

### Tip 7. Limit system messages to task goals and explicit constraints
_Why it matters:_ Overloading system prompts with step-by-step logic degrades tool selection accuracy.

```
system_prompt = "You query local SQL databases. Never run DROP or DELETE commands."
```

## Step-by-step procedure

### 1. Install dependencies
Pull in the modern ecosystem packages for tool-calling instead of parsing raw text strings.

```python
pip install langchain-openai langchain-core pydantic
```

### 2. Define a Python function as a tool
Write standard Python with type hints and a clean docstring—the LLM reads the docstring to figure out when to run it.

```python
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiplies two integers together."""
    return a * b
```

### 3. Bind tools to the model
Attach your tools directly to the model instance using native API bindings.

```python
from langchain_openai import ChatOpenAI

tools = [multiply]
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
llm_with_tools = llm.bind_tools(tools)
```

### 4. Construct the execution loop
Check if the model payload contains a tool request—if it does, execute it and pass the result back.

```python
from langchain_core.messages import HumanMessage, ToolMessage

messages = [HumanMessage("What is 43 times 12?")]
ai_msg = llm_with_tools.invoke(messages)
messages.append(ai_msg)

for tool_call in ai_msg.tool_calls:
    selected_tool = {"multiply": multiply}[tool_call["name"].lower()]
    tool_output = selected_tool.invoke(tool_call["args"])
    messages.append(ToolMessage(tool_output, tool_call_id=tool_call["id"]))
```

### 5. Get final response
Invoke the model once more with the tool execution result included in the message history.

```python
final_response = llm_with_tools.invoke(messages)
print(final_response.content)
```

## The mistake almost everyone makes

> ⚠️  Relying on raw regex to parse tool calls out of standard completion strings. The fix: use native function calling (`bind_tools`) so the provider returns clean, pre-parsed JSON arguments.

## X / Twitter thread (copy-paste ready)

**1/** Building your first AI agent in Python doesn't require 500 lines of regex. Here is how to write one that works in 5 minutes 🧵

**2/** I spent hours last night debugging string parses because the model dropped a double quote. Stop doing raw text parsing.

**3/** Tip 1: Use proper type annotations and docstrings. Modern LLMs use your function signatures as the actual system prompt for tool usage.

**4/** Tip 2: Bind tools directly with `.bind_tools()`. This forces the API to return structured payloads instead of guessing inside Markdown code blocks.

**5/** Tip 3: Set `temperature=0`. You want absolute precision when your LLM is mapping parameters to execution code.

**6/** Full code setup takes less than 20 lines. Give it a shot and stop parsing JSON out of raw text responses manually.

## LinkedIn version

It was 1:30 AM last night, and I was staring at a terminal traceback caused by a single missing quote.

I was trying to build a simple Python script to let an LLM run local queries. My naive approach was what most devs do first: write a massive system prompt telling the model to return `{"tool": "name", "args": {...}}`, and then use custom regex to grab the output.

It broke constantly. The model would randomly wrap the JSON in markdown code blocks, omit keys, or add conversational filler before the output.

The fix was throwing away the custom parsers and switching to native function calling with Pydantic schemas. When you expose actual typed functions directly to the API using modern framework bindings, the model stops trying to text-generate code and starts acting like an explicit executor.

If you are still writing manual parsing logic for your Python scripts, switch to native tool binding—it will save your sanity and your sleep schedule.

python
ai
automation
softwareengineering
developer

_Tags: python, aiagents, langchain, backend_

---
*By Suman Giri — built with the CoderFact engine.*