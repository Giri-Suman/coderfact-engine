# AI Agent in Python: Stop overthinking LangChain and just write a loop

_Spent till 1am fighting frameworks before realizing an agent is just an LLM in a while-loop with tools._

## Scroll-stopping hooks

**Hook 1.** Most devs waste three days learning heavy frameworks when a real AI agent is just 40 lines of raw Python.

**Hook 2.** Spent until 1:30am debugging why my agent wouldn't stop looping—turns out you don't need LangChain at all.

**Hook 3.** The biggest scam in modern AI tooling is convincing you that simple tool calling requires a 500MB dependency tree.

**Hook 4.** Built my first autonomous scraper agent last night, and the architecture is literally just a while-loop and an eval block.

**Hook 5.** If you know how to write a Python dictionary and a while loop, you can build an AI agent before your coffee gets cold.

## 7 tips that actually move the needle

### Tip 1. Use the official openai client's tool_choice='auto' directly instead of wrapper libraries
_Why it matters:_ It keeps your stack lean and eliminates breaking abstraction layers when APIs update.

```
client.chat.completions.create(model='gpt-4o-mini', messages=msgs, tools=tools, tool_choice='auto')
```

### Tip 2. Define your tool schemas using Pydantic's model_json_schema() method
_Why it matters:_ Hand-writing raw JSON schemas at midnight is how you introduce stupid syntax typos that break model calls.

```python
from pydantic import BaseModel
class Lookup(BaseModel): query: str
schema = Lookup.model_json_schema()
```

### Tip 3. Map function names to actual callables with a plain Python dictionary
_Why it matters:_ It lets you dynamically run functions without dangerous eval calls or bloated dispatcher classes.

```
available_tools = {'get_weather': get_weather}
fn = available_tools[tool_call.function.name]
```

### Tip 4. Always pass the tool's output back into messages with role='tool'
_Why it matters:_ If you forget tool_call_id, the API throws a 400 bad request error immediately.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 5. Set a hard cap with max_iterations inside your while loop
_Why it matters:_ Models will occasionally get stuck in loops and burn $15 of your API credits in four minutes.

```
for _ in range(5):
    response = call_llm(messages)
    if not response.tool_calls: break
```

### Tip 6. Use pydantic-settings and python-dotenv to isolate environment variables
_Why it matters:_ Hardcoding API tokens during late-night testing will inevitably lead to leaking them to GitHub.

```python
from dotenv import load_dotenv
import os; load_dotenv()
api_key = os.getenv('OPENAI_API_KEY')
```

### Tip 7. Stream the tool execution outputs to the console using rich for instant feedback
_Why it matters:_ Watching an agent sit silently for 30 seconds makes you assume it crashed when it's just processing.

```python
from rich.console import Console
Console().print(f'[green]Running:[/green] {tool_name}')
```

## Step-by-step procedure

### 1. Install the official OpenAI package and python-dotenv
Keep your environment clean—you don't need LangChain, CrewAI, or AutoGen for this.

```python
pip install openai python-dotenv
```

### 2. Write the actual local function you want the model to use
Create a standard Python function that takes arguments and returns a string or dictionary.

```python
def get_balance(account_id: str) -> str:
    return f'Account {account_id} has $420.50'
```

### 3. Define the tool schema in the OpenAI format
Describe the function parameters clearly so the LLM understands when and how to call it.

```
tools = [{'type': 'function', 'function': {'name': 'get_balance', 'description': 'Get account balance', 'parameters': {'type': 'object', 'properties': {'account_id': {'type': 'string'}}, 'required': ['account_id']}}}]
```

### 4. Build the execution loop that handles tool calls
Send messages to the model, inspect tool_calls, run your local code, and feed the output back.

```
tool_map = {'get_balance': get_balance}
while True:
    res = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
    msg = res.choices[0].message
    messages.append(msg)
    if not msg.tool_calls: break
    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)
        out = tool_map[call.function.name](**args)
        messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': out})
```

### 5. Ask a query requiring the tool and print the final answer
Prompt the agent with a question that forces it to fetch data using your function.

```python
messages = [{'role': 'user', 'content': 'How much cash is in account ACC-99?'}]
# Run the loop above
print(messages[-1].content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's intermediate message containing the tool_calls property before appending the tool results. The OpenAI API expects: assistant message (asking to run tool) -> tool message (result of tool). If you skip the assistant message, it throws an invalid_request_error.

## X / Twitter thread (copy-paste ready)

**1/** Most devs overcomplicate their first AI agent. Here is how to build one in 40 lines of raw Python without frameworks:

**2/** Spent half of last night wrestling heavy abstractions before stripping them out. An AI agent isn't magic—it's an LLM in a loop that triggers functions when requested.

**3/** First, declare your Python functions normally, then give the LLM their JSON schemas via the 'tools' parameter in the official SDK.

**4/** Second, inspect response.choices[0].message.tool_calls. If it's present, invoke the function with a basic dictionary lookup using the args the model passed.

**5/** Third, append the tool output back into your conversation list using role='tool' and the matching tool_call_id, then let the loop run once more.

**6/** That is the whole cycle. Stop wrestling massive agent libraries when you just need a loop and the standard SDK. Try it tonight.

## LinkedIn version

At 1:00 AM last night, I was knee-deep in a dependency conflict trying to run a simple AI agent with a popular framework. The terminal was spitting out deprecation warnings, the docs didn't match the installed version, and all I wanted was an LLM that could read a local file and summarize it.

So I scrapped the entire virtualenv and decided to build it from scratch using plain Python and the official OpenAI SDK. No frameworks. No abstractions.

Turns out, an AI agent is literally just three things: an API call, an if-statement checking for tool_calls, and a basic dictionary dispatching your local functions. The model tells your code what function it wants to run, your code executes it locally, and you append the result back to the messages array.

We keep inventing massive layers of abstraction around patterns that take 40 lines of readable code. Building it yourself makes the entire mental model click—you finally see how state moves, why tool calls fail, and where tokens actually get spent.

If you have been putting off building agents because the ecosystem looks overwhelming, ignore the hype frameworks for a weekend. Write a while-loop, hand it two functions, and watch it work.

#python #ai #softwaredevelopment #coding

_Tags: python, aiagents, automation, developers_

---
*By Suman Giri — built with the CoderFact engine.*