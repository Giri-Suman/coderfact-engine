# AI Agent in Python: Stop Installing Huge Frameworks for a 20-Line Loop

_An agent is just an LLM sitting inside a while loop with tools. Here is how to build one from scratch._

## Scroll-stopping hooks

**Hook 1.** I spent three hours wrestling with LangChain docs at 1am before realizing an agent is literally just a while-loop and an if-statement.

**Hook 2.** Stop installing 400MB dependencies just to let Claude or GPT execute a Python function.

**Hook 3.** Most devs overcomplicate AI agents by reaching for complex frameworks on day one instead of understanding the basic tool-calling loop.

**Hook 4.** If you know how to write a Python dictionary and a while loop, you already know 90% of how to build an AI agent.

**Hook 5.** Burned half of yesterday debugging abstraction layers when 30 lines of raw OpenAI client code solved the whole problem.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to auto-generate clean JSON schemas for your Python tools
_Why it matters:_ Writing JSON Schema schemas by hand for the model's function definitions is miserable and breaks constantly.

```python
from pydantic import BaseModel, Field
class WeatherInput(BaseModel):
    location: str = Field(description='City name')
```

### Tip 2. Map function names directly to callables using a plain Python dict
_Why it matters:_ Avoids ugly if-else blocks or dangerous eval() statements when executing tool calls returned by the API.

```
TOOL_MAP = {'get_weather': get_weather, 'run_query': run_query}
result = TOOL_MAP[tool_call.function.name](**json.loads(tool_call.function.arguments))
```

### Tip 3. Append tool outputs back into the messages list with role='tool'
_Why it matters:_ The LLM will hallucinate or fail on the next turn if you do not feed the exact tool_call_id back to it.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 4. Hardcode a max_iterations counter in your while loop immediately
_Why it matters:_ An agent stuck in an error-retry loop will chew through your API credits in minutes if you do not cap it.

```
for _ in range(5):
    response = client.chat.completions.create(...)
    if not response.choices[0].message.tool_calls: break
```

### Tip 5. Run python-dotenv to isolate keys instead of exporting them manually in bash
_Why it matters:_ You will forget to export OPENAI_API_KEY in your new terminal tab and waste twenty minutes wondering why auth failed.

```python
from dotenv import load_dotenv
load_dotenv()
```

### Tip 6. Use rich.console to print your agent's thought process step-by-step
_Why it matters:_ Standard print statements turn tool call JSON blobs into an unreadable mess when debugging agent cycles.

```python
from rich.console import Console
console = Console()
console.log(response.choices[0].message)
```

### Tip 7. Pass strict=True in your tool definitions when using newer OpenAI models
_Why it matters:_ Guarantees the model returns valid JSON matching your schema every single time with zero missing parameters.

```
tools = [{'type': 'function', 'function': {'name': 'calc', 'strict': True, 'parameters': schema}}]
```

## Step-by-step procedure

### 1. Install the official client
Keep dependencies dead simple — you only need the official OpenAI client to handle both reasoning and tool invocation.

```python
pip install openai
```

### 2. Define a concrete Python function to serve as the tool
Write a normal Python function that returns a primitive type like a string or dict.

```python
def get_order_status(order_id: str) -> str:
    return f'Order {order_id} is shipped and arriving tomorrow.'
```

### 3. Register the tool schema for the model
Define the metadata schema so the LLM understands when and how to invoke your Python function.

```
tools = [{'type': 'function', 'function': {'name': 'get_order_status', 'description': 'Get delivery status', 'parameters': {'type': 'object', 'properties': {'order_id': {'type': 'string'}}, 'required': ['order_id']}}}]
```

### 4. Build the execution loop
Send the user query with the tools array. If the model emits a tool call, run the function, append the result, and query again.

```
messages = [{'role': 'user', 'content': 'Where is order #9921?'}]
res = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
```

### 5. Handle the tool call and output the final answer
Execute the tool using the returned arguments, send the output back, and let the model form the final response.

```python
call = res.choices[0].message.tool_calls[0]
output = get_order_status(**json.loads(call.function.arguments))
messages.extend([res.choices[0].message, {'role': 'tool', 'tool_call_id': call.id, 'content': output}])
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's intermediate message — the one containing the tool_calls payload — to the message history before adding the tool result. The API expects the sequence: assistant(call) -> tool(result). If you skip the assistant turn, the API throws an invalid request error immediately.

## X / Twitter thread (copy-paste ready)

**1/** You do not need a bloated agent framework to build your first AI agent in Python. Here is the whole mental model in 30 seconds:

**2/** At 1am yesterday, I got tired of reading through nested documentation just to run a single function call. An agent is literally: call LLM -> parse tool -> run code -> feed back result.

**3/** Step 1: Write a normal Python function, like fetching data from a database or checking an API. Do not wrap it in custom framework classes.

**4/** Step 2: Tell the model about it using standard JSON schema in the `tools` parameter. Use Pydantic or write the raw dictionary.

**5/** Step 3: Put it in a `while` loop with a safety exit at 5 iterations. If `tool_calls` is empty, break and print the final text.

**6/** Strip away the buzzwords and it is just plain Python. Start with the raw API before you pick up LangChain or CrewAI.

## LinkedIn version

I lost about three hours last night trying to get a basic agent running with an off-the-shelf framework. The docs were out of date, the abstractions were five layers deep, and the stack traces looked like an ancient scroll.

Around 1am I scrapped the virtual environment, installed just the raw OpenAI client, and decided to write it from first principles. That is when it clicked: an AI agent is not some magical architecture. It is just an LLM inside a while loop with access to a dictionary of Python functions.

The pattern is always the same: you send your conversation history with a list of tools. The model tells you which tool it wants to call and what arguments to pass. You run that function in Python, format the output, append it to the message history, and call the API again.

Once you build this loop yourself once, the magic disappears — in a good way. You realize you have full control over timeouts, error handling, and API costs without relying on black-box libraries.

If you want to understand agents, do not start with frameworks. Write a 30-line script using raw API calls and run your own functions first.

#python #softwareengineering #ai #programming

_Tags: python, openai, agents, automation_

---
*By Suman Giri — built with the CoderFact engine.*