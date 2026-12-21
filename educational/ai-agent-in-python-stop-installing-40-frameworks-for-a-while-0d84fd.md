# AI Agent in Python: Stop Installing 40 Frameworks for a While Loop

_Build a functional, tool-calling agent in 30 lines of vanilla Python before touching LangChain._

## Scroll-stopping hooks

**Hook 1.** Most AI agent tutorials make you install 15 bloated packages before you even understand what an agent actually is.

**Hook 2.** Spent until 1:30 AM debugging LangChain dependencies only to realize an agent is literally just a while loop with a model and an eval step.

**Hook 3.** You do not need LangChain, CrewAI, or an enterprise framework to run your first practical agent in Python.

**Hook 4.** Everyone's selling $400 courses on AI agents when the core design pattern fits in a single standard library script.

**Hook 5.** If your agent framework breaks every time the library bumps a minor version, write the loop yourself.

## 7 tips that actually move the needle

### Tip 1. Use the official openai client's tool-calling interface directly
_Why it matters:_ It removes intermediary framework abstractions that hide the actual network payloads and break silently.

```
client = OpenAI()
res = client.chat.completions.create(model='gpt-4o-mini', messages=msgs, tools=tools)
```

### Tip 2. Define tool schemas with Pydantic via pydantic.TypeAdapter or BaseModel
_Why it matters:_ Hand-writing raw JSON schema dictionaries at midnight leads to missing comma typos you'll spend an hour debugging.

```python
from pydantic import BaseModel
class Query(BaseModel):
    location: str
```

### Tip 3. Map function calls through a simple dictionary dispatch table
_Why it matters:_ Avoids ugly if-elif chains and keeps your runtime tool execution isolated in one place.

```
TOOL_MAP = {'get_weather': get_weather}
result = TOOL_MAP[tool_call.function.name](**json.loads(tool_call.function.arguments))
```

### Tip 4. Hard-cap the maximum iterations inside your execution while loop
_Why it matters:_ Prevents runaway recursion loops from burning your API credits when the model gets confused.

```
for _ in range(5):
    # loop logic here
    if not response.tool_calls: break
```

### Tip 5. Append the tool response back to the message history with role='tool'
_Why it matters:_ Skipping the tool message role causes the API to reject your entire payload on the next turn.

```
msgs.append({'role': 'tool', 'tool_call_id': tc.id, 'content': str(result)})
```

### Tip 6. Use python-dotenv to isolate environment variables from your code
_Why it matters:_ Keeps your raw tokens out of git commit history without requiring complex secrets managers locally.

```python
from dotenv import load_dotenv; load_dotenv()
```

### Tip 7. Inspect raw payloads using the httpx logging feature
_Why it matters:_ Lets you see the exact JSON the LLM sends back instead of guessing why parsing failed.

```python
import logging
logging.basicConfig(level=logging.INFO)
logging.getLogger('httpx').setLevel(logging.DEBUG)
```

## Step-by-step procedure

### 1. Install the official OpenAI SDK and python-dotenv
Keep dependencies dead simple so you don't fight package manager conflicts before writing code.

```python
pip install openai python-dotenv
```

### 2. Write a pure Python function to serve as the agent's tool
Make sure it accepts clean arguments and returns a plain string or serializable dict.

```python
def get_current_time(timezone: str) -> str:
    return f'The time in {timezone} is 1:15 AM'
```

### 3. Declare the tool metadata contract for the LLM
Tell the model what the tool is called, what it does, and what parameters it accepts.

```
tools = [{'type': 'function', 'function': {'name': 'get_current_time', 'description': 'Get time for timezone', 'parameters': {'type': 'object', 'properties': {'timezone': {'type': 'string'}}, 'required': ['timezone']}}}]
```

### 4. Set up the conversation history array
Agents rely on stateful message history to remember what they've already tried.

```
messages = [{'role': 'user', 'content': 'What time is it in Kolkata right now?'}]
```

### 5. Run the execution loop and execute the tool dispatch
Call the API, check if the model wants a tool, call the local Python function, and append the result.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools).choices[0].message
if response.tool_calls:
    messages.append(response)
    res = get_current_time('Asia/Kolkata')
    messages.append({'role': 'tool', 'tool_call_id': response.tool_calls[0].id, 'content': res})
```

### 6. Request the final answer from the model
Send the updated message history back to the model so it can answer using the tool's output.

```python
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's initial response containing the `tool_calls` object to the messages list before appending the tool output. If you only append the tool result, OpenAI's API throws a 400 error because the tool result references an ID the model never remembers generating.

## X / Twitter thread (copy-paste ready)

**1/** You don't need a bloated framework to build an AI agent in Python. Here's how to build one from scratch in 30 lines.

**2/** At 1 AM yesterday, I trashed a broken framework setup and rewrote it using standard library primitives and the base OpenAI client.

**3/** An agent is not magic: it's a while loop that calls an LLM, inspects if the response wants a function call, runs it, and repeats.

**4/** Define your tools as plain Python functions and map them using a simple dictionary instead of complex abstraction wrappers.

**5/** Always set a max loop count (like 5 iterations). If your model hallucinates a bad tool argument, you won't bleed API credits.

**6/** Strip out the 40 dependencies, run the loop directly, and understand your control flow first. Building stuff this way just sticks.

## LinkedIn version

Last night at 1:00 AM, I caught myself debugging dependency conflicts for an AI framework just to make an LLM check a timestamp.

That was my breaking point. I trashed the virtual environment, opened a blank Python file, and installed just one package: the official OpenAI SDK.

Here is the dirty secret the AI hype train skips: an AI agent isn't an entire architecture. It is literally just a `while` loop. The model looks at your prompt, decides if it needs data, emits a tool call, your Python script runs that function, feeds the output back into the conversation list, and the model writes the answer.

When you build it with raw Python first, you actually see what's happening. You see the JSON payload, you catch the missing tool IDs, and you understand the control flow without three layers of framework abstractions swallowing your stack traces.

Next time you need an agent, write the loop by hand first. Add frameworks only when the pain of managing your own code exceeds the pain of managing someone else's.

#python #ai #softwareengineering #webdevelopment

_Tags: python, aiagents, openai, programming_

---
*By Suman Giri — built with the CoderFact engine.*