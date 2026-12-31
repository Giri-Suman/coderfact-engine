# AI Agents in Python: Build One Without the Framework Bloat

_Stop fighting heavy agent frameworks. A loop, a schema, and OpenAI's API are all you actually need._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging an agent framework abstractions layer last night just to realize it was wrapping a 20-line while loop.

**Hook 2.** You don't need a massive framework to build an AI agent—just a Python while loop and basic tool calling.

**Hook 3.** Most tutorial AI agents break the second you ask them to do two things in a row. Here is how you fix the execution loop.

**Hook 4.** Every AI agent framework is just standard Python API calls disguised as complex graph abstractions.

**Hook 5.** Built my first autonomous script runner at 1 AM because I was tired of manually running data pipelines.

## 7 tips that actually move the needle

### Tip 1. Use pydantic for tool definition schemas instead of typing out raw JSON schemas
_Why it matters:_ It prevents silent schema mismatch errors when passing function specs to the LLM.

```python
from pydantic import BaseModel
class ReadFile(BaseModel):
    path: str
```

### Tip 2. Set crisp system prompts that enforce JSON tool-call formats
_Why it matters:_ It keeps the model from hallucinating conversational text when you expect structured output.

```
SYSTEM = 'You are an automation agent. Always call a tool or respond with FINAL_ANSWER:'
```

### Tip 3. Cap your execution loop with an explicit max_iterations counter
_Why it matters:_ Prevents infinite loops and accidental $50 API bills when the model gets stuck.

```
for _ in range(5):
    # run agent step
    pass
```

### Tip 4. Pass raw tool execution errors back into the conversation history
_Why it matters:_ It gives the LLM a chance to self-correct typos or invalid arguments automatically.

```
messages.append({'role': 'tool', 'tool_call_id': id, 'content': str(err)})
```

### Tip 5. Use cheap models like gpt-4o-mini for the execution loop
_Why it matters:_ Tool-calling logic doesn't require massive reasoning models for basic task automation.

```
client.chat.completions.create(model='gpt-4o-mini', messages=msgs)
```

### Tip 6. Log full message histories with structlog to debug agent state
_Why it matters:_ Standard print statements fail when parsing multi-turn JSON message payloads.

```python
import structlog
log = structlog.get_logger()
log.info('agent_state', history=messages)
```

### Tip 7. Isolate file-system tools inside a specific subfolder using pathlib.Path.resolve()
_Why it matters:_ Stops your script from accidentally overwriting system files outside your sandbox.

```
target = (base_dir / input_path).resolve()
assert base_dir in target.parents
```

## Step-by-step procedure

### 1. Step 1: Set up the OpenAI client and message history
Initialize your standard client and create a list to track context across turns.

```python
from openai import OpenAI
client = OpenAI()
messages = [{'role': 'system', 'content': 'You automate file tasks.'}]
```

### 2. Step 2: Define your executable Python functions
Write the real Python code your agent will trigger when it decides to run a tool.

```python
def read_file(path):
    with open(path) as f:
        return f.read()
```

### 3. Step 3: Map functions to OpenAI tool schemas
Create the JSON structures that inform the model about available arguments.

```
tools = [{'type': 'function', 'function': {'name': 'read_file', 'parameters': {'type': 'object', 'properties': {'path': {'type': 'string'}}}}}]
```

### 4. Step 4: Build the execution loop
Iterate until the model stops requesting tool calls and returns a final answer.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
msg = response.choices[0].message
```

### 5. Step 5: Dispatch tool calls and append results
Execute the matching local function and feed the return string back into the prompt array.

```
if msg.tool_calls:
    # execute read_file and append output to messages
    pass
```

### 6. Step 6: Run a end-to-end task test
Ask the agent to read a local text file and summarize it to verify full execution.

```
messages.append({'role': 'user', 'content': 'Read summary.txt and give me the main points'})
# Run loop -> observe tool call -> observe final output
```

## The mistake almost everyone makes

> ⚠️  Appending tool responses as standard 'user' messages instead of using the official 'tool' role with a valid 'tool_call_id'. Always match the return payload to the spec or OpenAI rejects the context history.

## X / Twitter thread (copy-paste ready)

**1/** You don't need heavy agent frameworks to build an AI agent—just raw Python and OpenAI tool calls.

**2/** Spent hours last night fighting opaque abstractions before wiping the code and writing a 30-line while loop. Here is how it actually works.

**3/** 1/ Define your tools as regular Python functions. No special decorators needed if you keep schemas simple.

**4/** 2/ Send your tool schemas alongside message history to gpt-4o-mini. Let the model return structured tool_calls.

**5/** 3/ Run the requested functions locally, append the output back into the message list with role='tool', and repeat.

**6/** Strip away the bloat and build it yourself first. You'll actually understand what your code is doing. Try building one tonight.

## LinkedIn version

I spent half of last night fighting complex abstractions in a popular agent framework. At 1 AM, after hitting my third untraceable execution error, I deleted the dependency and started over with plain Python.

Turns out, an AI agent isn't magic. It is just a loop, a list of function schemas, and standard API calls.

When you strip away the marketing layer, an agent is just an LLM deciding which Python function to call next based on your message history. You pass it a list of available tools, it returns a tool ID with parameters, you run the function locally, and you feed the result back to the model.

If you want to build your first agent, skip the massive orchestration libraries for a weekend. Write the execution loop manually using plain dictionaries and the official SDK.

Building from scratch forces you to handle error states, recursion limits, and context histories directly—skills you actually need when these things break in production.

python
ai
automation
backend
softwareengineering

_Tags: python, aiagents, automation, openai_

---
*By Suman Giri — built with the CoderFact engine.*