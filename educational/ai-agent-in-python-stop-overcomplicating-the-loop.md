# AI Agent in Python: Stop overcomplicating the loop

_You don't need a heavy framework to build an agent—just Python, an LLM call, and a while-loop._

## Scroll-stopping hooks

**Hook 1.** Most devs download LangChain, spend 3 hours fighting abstractions, and give up on building an AI agent.

**Hook 2.** An AI agent is literally just a while-loop that knows how to parse JSON and run a Python function.

**Hook 3.** I stayed up till 2 AM debugging an agent framework only to realize the core logic fits in 40 lines of raw Python.

**Hook 4.** Before you install an agent SDK, build one with vanilla Python and the OpenAI client once. It will save you weeks.

**Hook 5.** Your first AI agent shouldn't need 12 dependencies and a vector database.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to define your tool arguments strictly
_Why it matters:_ It forces the model to emit predictable schemas instead of messy unparseable text.

```python
from pydantic import BaseModel
class SearchQuery(BaseModel):
    query: str
```

### Tip 2. Map function names directly using a plain dictionary dispatcher
_Why it matters:_ Avoids fragile eval() calls and keeps tool routing dead simple.

```
TOOL_MAP = {'search': run_search, 'calc': run_calc}
result = TOOL_MAP[tool_call.function.name](**kwargs)
```

### Tip 3. Append the tool output back to the messages array as role 'tool'
_Why it matters:_ The LLM won't know the result of its own action unless it's fed back in the next prompt turn.

```
messages.append({'role': 'tool', 'tool_call_id': tc.id, 'content': str(out)})
```

### Tip 4. Set max_turns hardcoded in your loop
_Why it matters:_ Prevents infinite reasoning loops that drain your API balance in 90 seconds.

```
for _ in range(5):
    # agent step
    if not response.choices[0].message.tool_calls: break
```

### Tip 5. Keep python-dotenv around for local runs
_Why it matters:_ Saves you from accidentally committing API keys at 1 AM when you're tired.

```python
from dotenv import load_dotenv
load_dotenv()
```

### Tip 6. Use openai.types.chat.ChatCompletionMessageToolCall for typing
_Why it matters:_ Gives you autocompletion in VS Code so you aren't guessing dictionary shapes in the dark.

```
for tc in message.tool_calls:
    args = json.loads(tc.function.arguments)
```

### Tip 7. Print every raw tool call with rich.print
_Why it matters:_ You need to see the exact payload the LLM generated to fix tool halluncinations.

```python
from rich import print
print('[yellow]Tool Call:[/yellow]', tc.function.name, args)
```

## Step-by-step procedure

### 1. Install the official OpenAI package
Keep dependencies minimal so you can see how the primitives actually work.

```python
pip install openai python-dotenv
```

### 2. Define a plain Python function as your tool
Write the function and a basic JSON schema describing what it accepts and returns.

```python
def get_weather(city: str) -> str:
    return f'28C, humid in {city}'
```

### 3. Declare the tool schema for the API
The LLM needs to know the function exists, its parameters, and what it does.

```
tools = [{'type': 'function', 'function': {'name': 'get_weather', 'description': 'Get weather', 'parameters': {'type': 'object', 'properties': {'city': {'type': 'string'}}, 'required': ['city']}}}]
```

### 4. Write the execution loop
Send messages to the model, inspect tool_calls, run your Python function, and append the answer back.

```
res = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
```

### 5. Verify the agent resolves the loop
Run a prompt that requires external data; the model will call your function, read the response, and return a final sentence.

```
messages.append({'role': 'user', 'content': 'Weather in Kolkata?'})
# run loop -> prints: 'It is 28C and humid in Kolkata.'
```

## The mistake almost everyone makes

> ⚠️  Forgetting to send the entire conversation history back on every iteration. The LLM is stateless—if you don't send the assistant's tool-call message along with the tool's result, the API throws a 400 error.

## X / Twitter thread (copy-paste ready)

**1/** You don't need LangChain to build an AI agent in Python. Here's how it actually works under the hood.

**2/** At 1 AM yesterday, I trashed a bloated framework and rebuilt my agent loop in 40 lines of pure Python.

**3/** 1. Define a normal Python function and give its JSON schema to the OpenAI client under the `tools` param.

**4/** 2. If `message.tool_calls` exists, parse the arguments with json.loads and execute your function directly.

**5/** 3. Append both the assistant message and the tool output back into your messages array, then call the API again.

**6/** Stop fighting framework abstractions before you understand the while-loop. Try it with vanilla Python tonight.

## LinkedIn version

Spent two hours past midnight debugging an agent framework that wouldn't stop throwing cryptic recursion errors. I just wanted a simple script to check a database and answer a prompt.

Out of pure frustration, I deleted the virtual environment and started over with just the base OpenAI client. No heavy abstractions, no black boxes.

Turns out, an agent is shockingly simple. You send a user prompt and a list of tool definitions. The model responds with: 'Hey, run this function with these arguments.' You run the function, append the output to your message array with role 'tool', and call the model one more time.

That's it. It's a while-loop with an exit condition. When the model has enough context, it returns plain text instead of another tool call, and your loop terminates.

Frameworks are great once you hit production-scale routing, but if you're building your first agent, skip them. Write the loop yourself in 40 lines of Python first—you'll actually understand what breaks.

#python #ai #softwareengineering #buildinpublic

_Tags: python, aiagents, openai, coding_

---
*By Suman Giri — built with the CoderFact engine.*