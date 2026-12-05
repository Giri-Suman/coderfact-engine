# AI Agent in Python: Stop Installing Huge Frameworks for a 40-Line Loop

_Skip the LangChain bloat and build an actual working ReAct loop with pure OpenAI SDK calls._

## Scroll-stopping hooks

**Hook 1.** I stayed up until 2am fighting framework abstractions before realizing an AI agent is literally just an LLM inside a while loop with tool calls.

**Hook 2.** You do not need LangChain, CrewAI, or an 80MB dependency tree to build your first working Python agent.

**Hook 3.** Most devs overcomplicate agents—it's just an API call, an if-statement checking for tool calls, and a local function execution.

**Hook 4.** Spent four hours debugging a framework's custom memory abstraction last night, ripped it out, and rewrote the entire agent in 45 lines of vanilla Python.

**Hook 5.** If your agent framework requires a 200-page doc site just to run a terminal search tool, you're using the wrong setup.

## 7 tips that actually move the needle

### Tip 1. Use the official openai client's tools parameter instead of manual prompt parsing
_Why it matters:_ Structured tool calling guarantees the model returns strict JSON schemas for your function arguments instead of broken markdown.

```
client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
```

### Tip 2. Map function names directly to Python callables using a simple dictionary
_Why it matters:_ It avoids messy eval statements or dynamic string execution when routing LLM tool calls.

```
TOOL_MAP = {'get_weather': get_weather, 'run_calc': run_calc}
result = TOOL_MAP[tool_call.function.name](**json.loads(tool_call.function.arguments))
```

### Tip 3. Append the tool response back to the message history with role: 'tool'
_Why it matters:_ The LLM crashes or hallucinates if it sees a tool call in history without the corresponding tool output message containing the tool_call_id.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 4. Use python-dotenv to isolate your keys before running ad-hoc test scripts
_Why it matters:_ Hardcoding API tokens into scratchpad scripts at midnight is how keys end up pushed to public GitHub repos.

```python
from dotenv import load_dotenv
load_dotenv()
```

### Tip 5. Cap your execution loop with an explicit max_iterations counter
_Why it matters:_ If the model gets stuck calling the same broken tool, a while True loop will drain your API balance in three minutes.

```
for _ in range(5):
    # run agent step
    if not response.tool_calls: break
```

### Tip 6. Inspect raw payloads with rich.print instead of raw print()
_Why it matters:_ It formats deeply nested OpenAI tool call objects instantly so you can actually read what arguments the model passed.

```python
from rich import print
print(response.choices[0].message)
```

### Tip 7. Use pydantic to auto-generate the JSON schema for your tool definitions
_Why it matters:_ Writing raw JSON schemas by hand is tedious and one typo in the parameters object breaks the API call.

```python
from pydantic import TypeAdapter
schema = TypeAdapter(MyToolArgs).json_schema()
```

## Step-by-step procedure

### 1. Install the official OpenAI package and python-dotenv
Keep dependencies dead minimal. You only need the official SDK to handle serialization and request retries.

```python
pip install openai python-dotenv
```

### 2. Define a plain Python tool and its JSON schema
Write the function that actually executes local work, then define the schema telling the model what inputs it accepts.

```python
def add_numbers(a: int, b: int) -> int:
    return a + b

tools = [{'type': 'function', 'function': {'name': 'add_numbers', 'description': 'Adds two ints', 'parameters': {'type': 'object', 'properties': {'a': {'type': 'integer'}, 'b': {'type': 'integer'}}, 'required': ['a', 'b']}}}]
```

### 3. Initialize message history with a system prompt and user query
Agents require ongoing conversational state so they can inspect their own prior function calls and results.

```
messages = [{'role': 'system', 'content': 'You are a helpful assistant with math tools.'}, {'role': 'user', 'content': 'What is 429 plus 881?'}]
```

### 4. Run the ReAct execution loop
Call the API, check if the model requested a tool call, execute it locally, append the output, and call the API again.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools).choices[0].message
if response.tool_calls:
    messages.append(response)
    for call in response.tool_calls:
        args = json.loads(call.function.arguments)
        res = add_numbers(**args)
        messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(res)})
```

### 5. Trigger the final synthesis call
Send the updated history back to the model so it can read the function's output and answer the user.

```python
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's intermediate message containing the tool_calls array before sending the tool response back. The OpenAI API rejects the request with a 400 error because every tool role message must immediately follow an assistant message that has a matching tool_call_id.

## X / Twitter thread (copy-paste ready)

**1/** Building your first AI agent doesn't require a 50k-star framework—it's just 40 lines of Python.

**2/** Stayed up way too late yesterday tracing bizarre framework stack traces. Stripped it down to vanilla code this morning and it just clicked.

**3/** Tip 1: Define normal Python functions, map them in a dict like {'tool_name': func}, and route dynamically using json.loads(call.function.arguments).

**4/** Tip 2: Never use while True. Always limit the loop to 5-10 turns max so a confused model doesn't melt your credit card on recursion.

**5/** Tip 3: You must append the model's tool-request message AND your tool-result message to the history before making the next call.

**6/** Write the loop yourself once. You'll understand agentic systems 10x better than anyone copy-pasting heavy framework boilerplates.

## LinkedIn version

It was 1:30 AM last night, and I was staring at a 14-frame stack trace coming from an AI agent framework. All I wanted was an LLM that could query a tiny local database and format the answer.

Instead, I was fighting abstract chain runners, bespoke memory stores, and wrappers around wrappers. I finally killed the terminal, made some tea, and decided to write it using just the standard openai Python package.

Turns out, a functional ReAct agent is basically a while loop, an API call with a `tools` parameter, and a dispatch dictionary that calls your local functions. The model tells you what function it wants to run, you run it, append the result to the messages array, and send it right back.

That's the entire pattern. No bespoke abstractions, no 80MB dependencies, and zero mystery exceptions hiding behind five layers of inheritance.

Before you reach for a heavy agentic framework on your next project, write the core loop by hand once. You'll debug faster and understand what the model is actually doing behind the curtain.

#python #softwareengineering #artificialintelligence #developers

_Tags: python, aiagents, openai, programming_

---
*By Suman Giri — built with the CoderFact engine.*