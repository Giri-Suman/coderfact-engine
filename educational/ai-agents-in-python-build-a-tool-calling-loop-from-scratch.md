# AI Agents in Python: Build a Tool-Calling Loop from Scratch

_Stop paying for bloated frameworks just to run a basic system prompt with execution tools._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging a LangChain wrapper last night only to realize the whole core logic is literally just a `while` loop over OpenAI's JSON response.

**Hook 2.** Frameworks make AI agents look like dark magic, but an agent is just an API call that knows when to stop calling itself.

**Hook 3.** You don't need a 50MB framework to build an AI agent—just raw Python, a function map, and an execution loop.

**Hook 4.** If your AI agent breaks every time a dependency updates, you built a dependency tree, not an agent.

**Hook 5.** I finally stripped away the agent abstractions at 1am, and the working Python code was less than 40 lines.

## 7 tips that actually move the needle

### Tip 1. Use `pydantic` to auto-generate tool schemas instead of writing raw JSON definitions.
_Why it matters:_ It keeps your Python function signatures and the LLM's expected tool payloads in sync automatically.

```python
from pydantic import TypeAdapter
schema = TypeAdapter(MyFunctionArgs).json_schema()
```

### Tip 2. Pass your tool map as a plain Python dictionary of callable functions.
_Why it matters:_ It eliminates the need for dynamic string evaluation or complex registry classes.

```
TOOLS = {"fetch_weather": get_weather, "search_db": search_db}
result = TOOLS[tool_name](**kwargs)
```

### Tip 3. Use the official `openai` SDK with `tools` and `tool_choice='auto'` enabled.
_Why it matters:_ Native tool calling handles structured extraction far better than system prompt begging.

```
response = client.chat.completions.create(
    model="gpt-4o-mini", messages=messages, tools=tools
)
```

### Tip 4. Append the model's `tool_calls` message *and* the `tool` output back to history.
_Why it matters:_ If you miss the context payload, the model loses track of what it just executed and loops infinitely.

```
messages.append(response.choices[0].message)
messages.append({"role": "tool", "tool_call_id": call.id, "content": str(out)})
```

### Tip 5. Set an explicit `max_iterations` counter inside your execution loop.
_Why it matters:_ It prevents your API key from burning through credits if the model enters a tool-calling retry loop.

```
while steps < 5:
    steps += 1
    # agent logic here
```

### Tip 6. Log raw API inputs and outputs with `rich` or standard `logging` during development.
_Why it matters:_ You can't debug agent reasoning unless you see the exact message list sent on each loop.

```python
import logging
logging.basicConfig(level=logging.INFO)
```

### Tip 7. Return raw strings or JSON strings from python tool functions, never objects.
_Why it matters:_ LLMs can only process text tokens in context, so raw Python objects will crash the payload parser.

```python
def get_user(id: int) -> str:
    return json.dumps({"id": id, "name": "Suman"})
```

## Step-by-step procedure

### 1. Define your standard Python tools
Write regular Python functions that perform specific actions, like fetching data or executing shell commands.

```python
def calculate_tax(amount: float) -> str:
    return str(amount * 0.18)
```

### 2. Declare the OpenAI tool schemas
Map your Python functions to the JSON structure OpenAI models expect for tool calling.

```
tools = [{
    "type": "function",
    "function": {
        "name": "calculate_tax",
        "description": "Calculates 18% tax on an amount",
        "parameters": {
            "type": "object",
            "properties": {"amount": {"type": "number"}},
            "required": ["amount"]
        }
    }
}]
```

### 3. Map function names to executables
Create a dictionary to resolve function name strings returned by the API back to actual executable Python code.

```
available_functions = {"calculate_tax": calculate_tax}
```

### 4. Build the execution while-loop
Call the model inside a loop. If it requests a tool call, execute it, append the answer, and send it back. If it returns text, break.

```python
messages = [{"role": "user", "content": "What is the tax on $250?"}]
while True:
    res = client.chat.completions.create(model="gpt-4o-mini", messages=messages, tools=tools)
    msg = res.choices[0].message
    messages.append(msg)
    if not msg.tool_calls:
        print(msg.content)
        break
    for call in msg.tool_calls:
        fn = available_functions[call.function.name]
        args = json.loads(call.function.arguments)
        result = fn(**args)
        messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
```

### 5. Run and verify your self-executing agent
Run your script. Watch it inspect the prompt, automatically call `calculate_tax(250.0)`, receive `45.0`, and output the final answer.

```
python agent.py
# Output: The tax on $250 is $45.00.
```

## The mistake almost everyone makes

> ⚠️  Forgetting to push the original assistant message with `tool_calls` back into the history array before pushing the tool output. If you only append the tool output, OpenAI's API rejects the payload with a missing tool call ID error. Always append `response.choices[0].message` first.

## X / Twitter thread (copy-paste ready)

**1/** Building an AI agent in Python doesn't require a bloated framework. Here is how it works under the hood.

**2/** Most agent frameworks are just expensive abstractions over a simple concept: an API call inside a while-loop.

**3/** 1/ First, define your actual Python functions. No decorators needed—just regular input and output strings.

**4/** 2/ Create a function schema array and a dictionary mapping names to function references.

**5/** 3/ Run a loop: call OpenAI with your messages + tools. If `msg.tool_calls` exists, execute the matching function from your dict.

**6/** 4/ Append the assistant's request AND your tool result back to the message history, then repeat until done. That's literally the whole pattern.

## LinkedIn version

I stayed up until 1am last night trying to fix a broken dependency chain in an agent framework. It was throwing cryptic tracebacks over a basic task—calculating data and writing it to a file.

So I threw out the packages, opened a blank `.py` file, and decided to build the agent logic manually.

Turns out, an AI agent isn't a complex architectural mystery. It's an LLM API call sitting inside a standard Python `while` loop. You give the model a prompt and a schema of available tools. If the model determines it needs data, it hands you back a tool name and arguments instead of text.

You run that tool in your code, append the result to the message array, and loop back. Once the model has what it needs, it returns a standard text response and breaks the loop. No custom classes, no abstraction layers, no surprise updates breaking your production scripts.

If you are just getting started with agents, build one with plain SDK calls first. You'll actually understand what your code is doing when something breaks.

#python #ai #softwareengineering #buildinpublic #backend

_Tags: python, aiagents, openai, backend_

---
*By Suman Giri — built with the CoderFact engine.*