# Building your first AI agent in Python without bloated frameworks

_Stop downloading 400 dependencies just to get an LLM to call a Python function._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging LangChain last night before realizing an AI agent is literally just a while loop and a JSON schema.

**Hook 2.** Most AI agent tutorials drown you in abstractions before you even understand what the model is actually returning.

**Hook 3.** You don't need a heavy framework to build an AI agent—native tool calling in the official OpenAI SDK takes about 40 lines of Python.

**Hook 4.** Spent until 1am wrestling with an agent that kept hallucinating arguments because I wrote sloppy docstrings.

**Hook 5.** Every agent framework tries to sell you on complex graphs, but the core engine is just an LLM deciding when to stop calling tools.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to auto-generate strict tool schemas instead of hand-writing JSON.
_Why it matters:_ It eliminates syntax mismatches between what your function expects and what the LLM passes.

```python
from pydantic import BaseModel
class WeatherQuery(BaseModel):
    city: str
```

### Tip 2. Always pass tool_choice='auto' explicitly in client.chat.completions.create.
_Why it matters:_ It forces the model to choose between executing a registered tool or replying with standard text.

```
client.chat.completions.create(model='gpt-4o-mini', messages=msgs, tools=tools, tool_choice='auto')
```

### Tip 3. Set an explicit max_iterations counter inside your while loop.
_Why it matters:_ Runaway loops will burn through your API credits in minutes if the model gets stuck.

```
for _ in range(5):
    # run agent step
    if not response.tool_calls: break
```

### Tip 4. Append the tool call result back to messages with role: 'tool' and the matching tool_call_id.
_Why it matters:_ The API throws a 400 error immediately if the returned ID doesn't pair with the model's call request.

```
msgs.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 5. Use python-dotenv to isolate keys instead of hardcoding or relying on global shells.
_Why it matters:_ It prevents runtime authentication bugs when jumping across different local test environments.

```python
from dotenv import load_dotenv
load_dotenv()
```

### Tip 6. Write explicit parameter descriptions in your function schemas.
_Why it matters:_ The LLM reads parameter names and descriptions as its primary instruction manual.

```
class Search(BaseModel):
    query: str = Field(description='Specific search terms, no punctuation')
```

### Tip 7. Log your raw messages payload using json.dumps before every request.
_Why it matters:_ Seeing the exact message history reveals prompt drift and duplicate context instantly.

```python
import json
print(json.dumps(messages, indent=2))
```

## Step-by-step procedure

### 1. Install the official OpenAI client
Install only what you actually need—skip the wrapper libraries for now.

```python
pip install openai python-dotenv
```

### 2. Define a real Python function to act as your tool
Keep it deterministic so you can easily verify whether the agent executed it properly.

```python
def get_order_status(order_id: str) -> str:
    mock_db = {'101': 'Shipped', '102': 'Processing'}
    return mock_db.get(order_id, 'Not Found')
```

### 3. Map your function to an OpenAI tool definition
Provide clear descriptions so the model knows when and how to invoke the tool.

```
tools = [{'type': 'function', 'function': {'name': 'get_order_status', 'description': 'Get status of an order', 'parameters': {'type': 'object', 'properties': {'order_id': {'type': 'string'}}, 'required': ['order_id']}}}]
```

### 4. Initialize your conversation history with a user prompt
Provide a question that the base model cannot answer without running your custom function.

```
messages = [{'role': 'user', 'content': 'Where is order 101?'}]
```

### 5. Run the execution loop to handle tool calls
Query the model, check for function call requests, execute the Python code, and return the output.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
call = response.choices[0].message.tool_calls[0]
result = get_order_status(**json.loads(call.function.arguments))
messages.extend([response.choices[0].message, {'role': 'tool', 'tool_call_id': call.id, 'content': result}])
```

### 6. Get the final response from the agent
Send the updated message history back to the model to produce the final plain-text answer.

```python
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's initial response (containing the tool_calls) into the messages list before appending the tool result. The API demands: user message -> assistant tool request -> tool response. If you skip the middle step, the request fails with an invalid message structure error.

## X / Twitter thread (copy-paste ready)

**1/** Building an AI agent in Python doesn't require a 50MB dependency graph.

**2/** At its core, an agent is just an LLM inside a loop that knows how to output JSON when it needs external data.

**3/** Step 1: Write a normal Python function. Step 2: Pass its schema to client.chat.completions.create via the tools array.

**4/** When response.choices[0].message.tool_calls exists, run your local function using json.loads(call.function.arguments).

**5/** Append both the assistant's tool-call request and your function's output back into messages, then call the model one last time.

**6/** That's the entire pattern. Before reaching for heavy agent frameworks, build it with raw loops first—it pays off.

## LinkedIn version

It was 1am last night, and I was knee-deep in a dependency conflict caused by an agent framework that promised to 'simplify' building agents.

All I wanted was an LLM that could query a tiny internal lookup dictionary. Instead, I had six layers of abstractions, obscure base classes, and zero idea why my parameters weren't passing through properly.

So I threw out the library and went back to the basic OpenAI Python SDK.

Turns out, a functional agent takes about 40 lines of code. It's just a while loop, a list of messages, a tool schema, and a dispatch condition that maps function names to actual Python code. When the model requests external data, you execute the function, append the result with role: 'tool', and run it again.

If you're building automated tooling this week, try writing the loop yourself before pulling in massive frameworks. You'll understand the request-response cycle ten times better, and your codebase won't break on the next minor version bump.

python ai engineering softwaredevelopment automation

_Tags: python, aiagents, openai, automation_

---
*By Suman Giri — built with the CoderFact engine.*