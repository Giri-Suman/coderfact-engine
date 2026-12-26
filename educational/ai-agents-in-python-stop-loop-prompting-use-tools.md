# AI Agents in Python: Stop Loop-Prompting, Use Tools

_How I built a self-correcting Python script agent at 1 AM without using a massive framework._

## Scroll-stopping hooks

**Hook 1.** Most 'AI agents' are just while-loops wrapping an OpenAI API call until your credit card melts.

**Hook 2.** Spent 3 hours debugging why my LangChain agent was hallucinating JSON when a 40-line Python loop with native tool calling fixed it.

**Hook 3.** Stop building AI agents with five layers of framework abstractions before you even understand function calling.

**Hook 4.** Your first AI agent shouldn't take 200 dependencies—it just needs a system prompt, a tool schema, and a dispatch loop.

**Hook 5.** I finally stopped fighting agent frameworks at 1 AM and just built a deterministic execution loop in plain Python.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to define tool arguments cleanly
_Why it matters:_ It handles JSON schema extraction and type validation without writing manual dict schemas.

```python
from pydantic import BaseModel, Field
class SearchArgs(BaseModel):
    query: str = Field(description='The search query string')
```

### Tip 2. Bind native Python functions to the OpenAI client
_Why it matters:_ The LLM generates structured tool_calls instead of raw unparsed text response.

```
tools = [openai.pydantic_function_tool(SearchArgs)]
response = client.chat.completions.create(model='gpt-4o', messages=msgs, tools=tools)
```

### Tip 3. Implement a explicit tool registry dictionary
_Why it matters:_ Mapping tool names directly to callable functions makes the execution loop fully dynamic.

```
TOOL_MAP = {'SearchArgs': run_search}
# in execution loop:
result = TOOL_MAP[tool_call.function.name](**eval(tool_call.function.arguments))
```

### Tip 4. Set max_iterations on your agent while loop
_Why it matters:_ It prevents an infinite execution loop from burning your API budget if the LLM gets stuck.

```
for _ in range(5):
    response = call_llm(messages)
    if not response.tool_calls: break
```

### Tip 5. Append tool outputs back as role='tool' messages
_Why it matters:_ The model needs the precise call_id context to process the result and plan the next step.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 6. Use python-dotenv to isolate API secrets
_Why it matters:_ Hardcoding API keys in script prototypes is the fastest way to leak them on GitHub.

```python
from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv('OPENAI_API_KEY')
```

### Tip 7. Log raw LLM messages with rich or logging
_Why it matters:_ You cannot debug agent decision loops without seeing the exact JSON payload sequence.

```python
import logging
logging.basicConfig(level=logging.DEBUG)
logging.debug(response.choices[0].message)
```

## Step-by-step procedure

### 1. Install core dependencies
Keep it light—install just pydantic and the official openai SDK.

```python
pip install openai pydantic python-dotenv
```

### 2. Define your local Python tool
Create the actual execution logic and write a Pydantic class matching its inputs.

```python
class CalculatorInput(BaseModel):
    expression: str = Field(description='Math expression to evaluate')

def calculate(expression: str) -> str:
    return str(eval(expression))
```

### 3. Set up the system prompt and conversation stack
Seed the messages list with clear instructions on when and how to call tools.

```
messages = [{'role': 'system', 'content': 'You are a helpful assistant. Use tools for math.'},
            {'role': 'user', 'content': 'What is 149 multiplied by 32?'}]
```

### 4. Build the main dispatch execution loop
Query the model, check for tool calls, run the local function, and feed the result back.

```
response = client.chat.completions.create(model='gpt-4o', messages=messages, tools=tools)
if response.choices[0].message.tool_calls:
    # execute tool and append result
    pass
```

### 5. Run and verify tool execution in terminal
Execute your script and check that the model calls the function, receives the output, and answers correctly.

```
python agent.py
# Output: '149 multiplied by 32 is 4768.'
```

## The mistake almost everyone makes

> ⚠️  Sending tool execution results back to the LLM as standard user messages instead of tool role messages with tool_call_id—this causes the LLM to lose context and loop continuously.

## X / Twitter thread (copy-paste ready)

**1/** Building your first AI agent in Python doesn't require massive frameworks.

**2/** Frameworks obscure what's actually happening under the hood when an agent makes a decision.

**3/** Tip 1: Define your agent's tools using Pydantic models for automatic schema extraction.

**4/** Tip 2: Bind those schemas directly to the official OpenAI Python client.

**5/** Tip 3: Write a tight while-loop with a hard iteration limit to handle function execution safely.

**6/** Strip away the abstractions first—build your dispatch loop manually in pure Python.

## LinkedIn version

It was 1 AM when I finally gave up on trying to make a heavy agent framework execute a simple local script.

Every time I wanted to add a basic tool, I had to digest three layers of abstractions, magic handlers, and cryptic trace errors. So I wiped the script and wrote it in vanilla Python using just Pydantic and the standard OpenAI SDK.

Turns out an AI agent isn't magic. It is literally just a loop: feed history to the model, inspect if it wants to run a tool_call, run that function locally, append the output back into the message array, and repeat.

When you build this loop yourself once, all the hype around agents clears up. You realize how much control you actually have over execution limits, error handling, and state management.

If you want to build agents for production—start by throwing out the frameworks and building the execution loop by hand.

ai python softwareengineering automation coding

_Tags: python, aiagents, openai, webdevelopment_

---
*By Suman Giri — built with the CoderFact engine.*