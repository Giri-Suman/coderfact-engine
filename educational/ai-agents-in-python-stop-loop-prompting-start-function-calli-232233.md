# AI Agents in Python: Stop Loop-Prompting, Start Function Calling

_How to wire up a real execution loop in 40 lines of Python without heavy frameworks._

## Scroll-stopping hooks

**Hook 1.** I spent 3 hours last night fighting LangChain docs just to make an LLM run a terminal command. Threw it out, wrote a 30-line while-loop, and it finally worked.

**Hook 2.** Most 'AI agents' are just while-loops with extra steps and expensive abstraction layers.

**Hook 3.** Stop passing raw markdown text back and forth to GPT-4 and expecting it to execute code reliably.

**Hook 4.** If your AI agent breaks every time OpenAI tweaks a model response, you built a prompt chain, not an agent.

**Hook 5.** Built a clean Python AI agent at 1am because I was sick of copy-pasting terminal output into ChatGPT.

## 7 tips that actually move the needle

### Tip 1. Use raw pydantic and openai function calling instead of full agent frameworks
_Why it matters:_ Framework abstractions hide the event loop and make debugging context windows a nightmare.

```python
from pydantic import BaseModel
class ReadFile(BaseModel):
    filepath: str
```

### Tip 2. Always enforce strict=True on model tool definitions
_Why it matters:_ It guarantees the LLM output perfectly matches your schema every single time, avoiding JSON parse errors.

```
client.chat.completions.create(
    model='gpt-4o-mini', tools=tools, response_format={'type': 'json_object'}
)
```

### Tip 3. Return execution errors directly back to the model context
_Why it matters:_ Agents self-correct automatically if you feed tracebacks straight back as tool responses.

```
except Exception as e:
    messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(e)})
```

### Tip 4. Set an explicit hard limit on the while-loop iteration counter
_Why it matters:_ Unbounded tool loops will burn through your API credit quota in seconds if the model gets stuck.

```
MAX_TURNS = 10
for _ in range(MAX_TURNS):
    # agent step logic
```

### Tip 5. Use tenacity for retrying tool calls on network timeouts
_Why it matters:_ Base LLM calls flake occasionally—retrying at the HTTP layer keeps your agent loop clean.

```python
from tenacity import retry, stop_after_attempt
@retry(stop=stop_after_attempt(3))
def call_api(): pass
```

### Tip 6. Isolate tool execution in subprocess.run with timeout flags
_Why it matters:_ Prevents rogue LLM commands from hanging your main python script indefinitely.

```python
import subprocess
res = subprocess.run(cmd, capture_output=True, text=True, timeout=5)
```

### Tip 7. Print colored terminal traces for system vs tool messages using rich
_Why it matters:_ You need to visually split what the model thinks from what your local environment actually executed.

```python
from rich import print
print(f'[bold green]Tool Output:[/bold green] {output}')
```

## Step-by-step procedure

### 1. Step 1: Set up a schema for local functions
Define the exact function signature and parameters using standard Python dictionaries or Pydantic so the API knows what tools are available.

```
tools = [{'type': 'function', 'function': {'name': 'read_log', 'description': 'Reads log file', 'parameters': {'type': 'object', 'properties': {'filename': {'type': 'string'}}, 'required': ['filename']}}}]
```

### 2. Step 2: Map function names directly to Python callables
Create a dictionary registry so your execution loop can dynamically invoke local code when requested by the model.

```python
def read_log(filename):
    return open(filename).read()[-500:]

tool_map = {'read_log': read_log}
```

### 3. Step 3: Construct the execution while-loop
Pass user input to the model inside a controlled loop, checking for tool execution requests on every turn.

```
messages = [{'role': 'user', 'content': 'Check server.log for errors'}]
response = client.chat.completions.create(model='gpt-4o', messages=messages, tools=tools)
```

### 4. Step 4: Execute requested tools and append responses
Parse `tool_calls`, invoke the target function locally, and append the output back to the context list as a 'tool' role.

```
tool_call = response.choices[0].message.tool_calls[0]
result = tool_map[tool_call.function.name](**json.loads(tool_call.function.arguments))
messages.append(response.choices[0].message)
messages.append({'role': 'tool', 'tool_call_id': tool_call.id, 'content': str(result)})
```

### 5. Step 5: Run the loop again for final response synthesis
Make a second completion call with the updated history so the LLM can interpret the raw function output for the user.

```python
final_resp = client.chat.completions.create(model='gpt-4o', messages=messages)
print(final_resp.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Appending tool output back into the message array as a 'user' or 'system' role instead of 'tool'. This breaks OpenAI's conversation state validation and drops tool call context—always set role='tool' and pass the exact tool_call_id.

## X / Twitter thread (copy-paste ready)

**1/** You don't need a massive framework to build a working AI agent in Python. (1/6)

**2/** Spent way too long fighting framework abstractions last night. Turns out a native while-loop + function calling is cleaner, faster, and actually easy to debug. (2/6)

**3/** Tip 1: Define explicit JSON schemas for local functions. Don't rely on string parsing model responses—use native API tools. (3/6)

**4/** Tip 2: Catch script exceptions and feed error text straight back into the message context as a tool response. The model will self-correct on the next loop. (4/6)

**5/** Tip 3: Set a strict max-turn limit on your execution loop. An unbounded loop will wipe out your API credits when an execution step fails quietly. (5/6)

**6/** Wrote down the full minimal implementation for CoderFact—link below if you want to skip the setup headache. (6/6)

## LinkedIn version

I hit a wall at 1am last night trying to debug an AI agent built with heavy python frameworks. The stack trace was ten layers deep, hiding what was actually being sent over the wire to OpenAI.

So I scrapped the dependencies and rebuilt the agent using standard Python dictionaries and a 35-line while-loop.

Here is what I remembered: an agent is just a model deciding which function to call, executing that function locally, and feeding the output back into context until the task is complete.

When you handle the execution loop natively, debugging becomes trivial. If a tool fails, you append the error message straight back to the context history. The model sees the stack trace and corrects its own arguments on the next turn.

Stop wrapping simple API calls in five layers of abstractions before you even test the execution flow natively.

python ai tech innovation softwareengineering

_Tags: python, aiagents, openai, automation_

---
*By Suman Giri — built with the CoderFact engine.*