# AI Agents in Python: Build One Tonight Without LangChain Bloat

_Stop overcomplicating agents with massive frameworks. A while loop and tools are all you actually need._

## Scroll-stopping hooks

**Hook 1.** Most tutorials make AI agents look like dark magic with 40-class LangChain dependency trees, but an agent is literally just an LLM sitting inside a while loop.

**Hook 2.** Spent 3 hours debugging an agent framework last night before deleting the whole repo and writing 45 lines of plain Python that beat it.

**Hook 3.** The secret to building reliable AI agents isn't fancy orchestration—it's writing idiot-proof Python functions with clean docstrings.

**Hook 4.** If you know how to write a Python dictionary and a basic function call, you already know 90% of agent architecture.

**Hook 5.** Stop reaching for 500-page agent SDKs when all you want is an LLM that knows how to read your local files.

## 7 tips that actually move the needle

### Tip 1. Use the official OpenAI SDK with Pydantic for strict schema validation instead of raw dicts.
_Why it matters:_ It forces the model to emit arguments that match your Python types exactly, killing runtime KeyError bugs.

```python
from pydantic import BaseModel
class SearchInput(BaseModel):
    query: str
```

### Tip 2. Map function calls through a simple dispatch dictionary instead of messy if-else chains.
_Why it matters:_ It keeps your tool execution logic decoupled from the actual agent loop.

```
TOOL_MAP = {'fetch_weather': get_weather, 'run_sql': query_db}
result = TOOL_MAP[tool_name](**arguments)
```

### Tip 3. Set an explicit max_iterations counter in your while loop.
_Why it matters:_ Without a hard break, a confused model will burn your entire API quota in an infinite loop while you grab water.

```
for _ in range(5):
    # agent step
else: raise RuntimeError('Agent hit loop limit')
```

### Tip 4. Write exhaustive docstrings for your tools because the LLM reads them as system prompts.
_Why it matters:_ The quality of the tool description dictates whether the agent calls it accurately or completely hallucinates inputs.

```python
def fetch_order(order_id: int):
    '''Fetch order status by integer ID. Never pass order names here.'''
```

### Tip 5. Append the tool execution result back into the messages list with role: 'tool'.
_Why it matters:_ The LLM needs to see its own past function call and the returned payload to decide its next step.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 6. Use python-dotenv to isolate keys instead of hardcoding API secrets inside scripts.
_Why it matters:_ You will inevitably commit your test script to GitHub at 2am if you do not use an env file.

```python
from dotenv import load_dotenv
load_dotenv()
```

### Tip 7. Pin model temperature to 0.0 or 0.2 when executing tools.
_Why it matters:_ Creativity is the enemy of structured arguments—low temperature stops the model from inventing parameters.

```
client.chat.completions.create(model='gpt-4o-mini', temperature=0.0, tools=tools)
```

## Step-by-step procedure

### 1. Install the official OpenAI package and python-dotenv
Keep your environment clean—avoid kitchen-sink wrapper frameworks.

```python
pip install openai python-dotenv
```

### 2. Define a plain Python function and its JSON schema
Write the actual logic you want the agent to execute, plus the schema describing it to the model.

```python
def get_word_length(word: str) -> int:
    return len(word)

tools = [{'type': 'function', 'function': {'name': 'get_word_length', 'description': 'Get length of a word', 'parameters': {'type': 'object', 'properties': {'word': {'type': 'string'}}, 'required': ['word']}}}]
```

### 3. Set up your tool execution registry
Create a mapping between the tool's string name and the local Python function.

```python
import json
available_tools = {'get_word_length': get_word_length}
```

### 4. Build the execution loop
Call the API, check if it wants to use a tool, run it if requested, and feed the answer back.

```python
messages = [{'role': 'user', 'content': 'How many letters in supercalifragilistic?'}]
while True:
    res = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
    msg = res.choices[0].message
    messages.append(msg)
    if not msg.tool_calls:
        print(msg.content)
        break
    for call in msg.tool_calls:
        fn = available_tools[call.function.name]
        out = fn(**json.loads(call.function.arguments))
        messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(out)})
```

### 5. Run the script and verify tool execution
Watch your terminal output—the agent will hit the Python function, get the true string length, and output the final verified answer instead of guessing.

```
python agent.py
```

## The mistake almost everyone makes

> ⚠️  Passing tool outputs back as stringified messy objects or forgetting to include the original assistant message with the tool_calls field before the tool response. If you don't keep that exact conversation history intact, the OpenAI API throws an immediate 400 invalid message sequence error.

## X / Twitter thread (copy-paste ready)

**1/** You don't need a heavy framework to build an AI agent in Python. Here is the entire architecture in 5 tweets.

**2/** Last night I deleted 200 lines of boilerplate orchestration code and replaced it with a plain while loop. It works 10x better.

**3/** Step 1: Write ordinary Python functions. Write clean docstrings—the LLM reads those descriptions to figure out how to call them.

**4/** Step 2: Pass your tools to client.chat.completions.create(). Map the returned tool call name directly to a local Python dictionary.

**5/** Step 3: Run the function, grab the string output, and push it straight back into your messages array with role: 'tool'.

**6/** Loop until tool_calls is empty, then break. That's the whole agent pattern. Stop installing bloated wrappers for a while loop.

## LinkedIn version

It was 1:15 AM last night when I finally admitted defeat with an agent framework I won't name. I just wanted a simple script to check a directory, read some files, and format a report. Instead, I had five nested abstraction layers, two broken dependencies, and zero working tools.

So I nuked the virtualenv and started over with nothing but the official OpenAI SDK and standard Python.

Turns out, an AI agent isn't a complex architectural beast. It's an LLM inside a while loop. You give the model a user prompt and a list of tool definitions. The model checks your tools and says, "Hey, run this function with these arguments." You execute the function in Python, push the result back into your conversation list, and ask the model what to do next.

Once the model has enough info to answer your prompt, it skips the tool call, sends a regular reply, and your loop breaks. That's literally the entire engine. No heavy wrappers, no mysterious runtime crashes, and full control over error handling.

Before you import another giant orchestrator for your next internal automation, try building it with 40 lines of pure Python first. You'll understand how it works under the hood and save yourself a ton of late-night head scratching.

#python #automation #softwareengineering #devtools

_Tags: python, aiagents, automation, coding_

---
*By Suman Giri — built with the CoderFact engine.*