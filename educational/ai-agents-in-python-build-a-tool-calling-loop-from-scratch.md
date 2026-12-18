# AI Agents in Python: Build a Tool-Calling Loop from Scratch

_Stop paying for bloated frameworks just to run a basic while loop around an API call._

## Scroll-stopping hooks

**Hook 1.** I stayed up until 2am realizing 90% of 'AI Agent' frameworks are just a while loop wrapped in 40MB of abstractions.

**Hook 2.** You don't need LangChain to build a working AI agent in Python. You just need 30 lines of code and a while loop.

**Hook 3.** Most devs overcomplicate AI agents. If your LLM can return JSON and run a Python function, congratulations—you have an agent.

**Hook 4.** Spent half the night debugging an agent framework only to delete it and write the raw API calls myself.

**Hook 5.** An AI agent isn't magic. It's an LLM in a while loop that halts when it stops calling tools.

## 7 tips that actually move the needle

### Tip 1. Use raw openai or anthropic SDKs instead of meta-frameworks for your first agent
_Why it matters:_ It forces you to understand the actual message passing and tool execution cycle.

```python
from openai import OpenAI
client = OpenAI()
```

### Tip 2. Define your tools as plain Python functions with clear type hints and docstrings
_Why it matters:_ The LLM uses docstrings to decide *when* and *how* to invoke your functions.

```python
def get_weather(city: str) -> str:
    """Fetches current weather for a city."""
    return f"22°C in {city}"
```

### Tip 3. Map function names directly to real callables in a local dictionary
_Why it matters:_ This eliminates nasty if-else chains when executing tool calls returned by the API.

```
tools_map = {"get_weather": get_weather}
result = tools_map[func_name](**args)
```

### Tip 4. Append the tool execution response back to the message history using the 'tool' role
_Why it matters:_ The model needs the result of its own tool call to answer the user's original query.

```
messages.append({"role": "tool", "tool_call_id": call.id, "content": str(res)})
```

### Tip 5. Set a hard loop limit (e.g., max 5 iterations) inside your execution loop
_Why it matters:_ It prevents infinite execution loops when the model gets confused and calls tools endlessly.

```
for _ in range(MAX_TURNS):
    if not response.choices[0].message.tool_calls: break
```

### Tip 6. Use pydantic to validate arguments before executing local python code
_Why it matters:_ LLMs occasionally hallucinate malformed parameters that crash your backend runtime.

```python
from pydantic import validate_call
@validate_call
def safe_func(a: int): pass
```

### Tip 7. Log every raw LLM response payload during development
_Why it matters:_ You need to see exact payload structures to understand why a tool call failed.

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

## Step-by-step procedure

### 1. Step 1: Set up dependencies and API client
Install the official OpenAI package and initialize your client with your API key.

```python
pip install openai pydantic
```

### 2. Step 2: Define your python tool and schema
Create the local Python function and write the matching JSON schema the API expects.

```python
def calculate_tax(amount: float) -> float:
    """Calculates a flat 18% tax on an amount."""
    return amount * 0.18

tools = [{
    "type": "function",
    "function": {
        "name": "calculate_tax",
        "description": "Calculates 18% tax",
        "parameters": {
            "type": "object",
            "properties": {"amount": {"type": "number"}},
            "required": ["amount"]
        }
    }
}]
```

### 3. Step 3: Create the tool map and initial state
Set up your conversation history list and a dictionary to map tool names to actual code.

```
available_tools = {"calculate_tax": calculate_tax}
messages = [{"role": "user", "content": "What is the tax on $250?"}]
```

### 4. Step 4: Build the execution loop
Call the API, check if it wants to invoke a tool, run the function, and feed the result back.

```
response = client.chat.completions.create(model="gpt-4o-mini", messages=messages, tools=tools)
msg = response.choices[0].message
if msg.tool_calls:
    messages.append(msg)
    for tool_call in msg.tool_calls:
        args = json.loads(tool_call.function.arguments)
        res = available_tools[tool_call.function.name](**args)
        messages.append({"role": "tool", "tool_call_id": tool_call.id, "content": str(res)})
```

### 5. Step 5: Fetch the final answer
Make a second call to the model so it reads the tool output and answers the user.

```python
final_resp = client.chat.completions.create(model="gpt-4o-mini", messages=messages)
print(final_resp.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's tool-call message to the array before appending the tool result. If you skip sending the original tool call back, the API drops an invalid role history error.

## X / Twitter thread (copy-paste ready)

**1/** I stayed up until 2am realizing 90% of AI agent frameworks are just a while loop wrapped in massive bloat.

**2/** You don't need massive dependencies to build your first agent. You just need an LLM API, a function dictionary, and message history.

**3/** Step 1: Define a plain Python function and write its JSON schema. This tells the LLM what your tool does and what args it takes.

**4/** Step 2: Send your message + tool schema to the API. If the LLM decides to use it, it sends back a `tool_calls` array instead of text.

**5/** Step 3: Run your local function using those args, append the result to `messages` under the 'tool' role, and call the API again for the final response.

**6/** That's literally it. Stop overengineering agents. Build the raw loop first so you actually know what's happening under the hood.

## LinkedIn version

It was 1am when I gave up trying to figure out why an agent framework was throwing nested stack traces just to run a basic math function.

I deleted the package, pulled up standard Python, and built the loop manually. Took 15 minutes.

An AI agent isn't magic. At its core, it's just a conversation array inside a execution loop:
1. You send a user prompt + tool schemas to the API.
2. The model decides if it needs a tool. If yes, it returns JSON specifying function names and arguments.
3. Your Python script executes that function locally.
4. You feed the output back into the message thread.
5. The model reads the result and answers the user.

Frameworks hide this exact cycle under layers of abstraction, making debugging hell when things fail. Build your first agent with raw API calls first—you'll understand the control flow ten times better.

How many layers of abstractions are you currently fighting in your stack?

#python #aiengineering #webdevelopment #backend #softwareengineering

_Tags: python, aiagents, openai, backend_

---
*By Suman Giri — built with the CoderFact engine.*