# AI agent in Python: The 30-line loop you actually need

_Stop installing massive frameworks until you understand the basic while loop powering them._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging LangChain last night before realizing an AI agent is literally just a while loop with a schema.

**Hook 2.** Most tutorials hand you a massive framework that hides the only three things an AI agent actually does: think, call a tool, repeat.

**Hook 3.** Wasted half my night tracing black-box abstractions—built a raw Python agent at 1:30 AM instead and it finally made sense.

**Hook 4.** You do not need a 400MB dependencies folder to give an LLM access to your local terminal or a weather API.

**Hook 5.** If your agent framework breaks, you cannot fix it because you never wrote the 30 lines of raw Python it runs on.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to declare your tool schemas instead of raw docstrings
_Why it matters:_ It forces strict JSON argument validation before your local function ever runs.

```python
from pydantic import BaseModel, Field
class GetWeather(BaseModel):
    city: str = Field(description='City name')
```

### Tip 2. Inspect model responses for tool_calls directly instead of parsing string output
_Why it matters:_ Modern LLMs emit dedicated structured tokens for function calls that bypass hallucinated markdown blocks.

```
response = client.chat.completions.create(...)
tool_calls = response.choices[0].message.tool_calls
```

### Tip 3. Keep a local dictionary mapping tool names to actual Python callables
_Why it matters:_ It eliminates giant, brittle if-elif blocks when executing model requests.

```
TOOL_MAP = {'get_weather': run_weather_lookup}
result = TOOL_MAP[call.function.name](**args)
```

### Tip 4. Always append tool execution outputs back to your message history as role tool
_Why it matters:_ The LLM will hallucinate that it ran the function itself if you do not feed the exact result back into context.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 5. Add an explicit max_iterations counter to your execution loop
_Why it matters:_ A broken tool argument or confusing error will trap your agent in an infinite, wallet-draining loop.

```
for _ in range(5):
    # run agent step
    if not response.tool_calls: break
```

### Tip 6. Use openai.pydantic_function_tool to skip writing manual JSON schemas
_Why it matters:_ It converts your typed Pydantic models straight into the exact dictionary structure OpenAI expects.

```python
from openai import pydantic_function_tool
tools = [pydantic_function_tool(GetWeather)]
```

### Tip 7. Wrap your tool execution block in a generic try-except and feed tracebacks back to the model
_Why it matters:_ Self-healing works best when the model reads its own Python exception and self-corrects the next call.

```
except Exception as e:
    result = f'Error executing tool: {str(e)}'
```

## Step-by-step procedure

### 1. Install the official client and write your tool
Keep it minimal—just the standard SDK and a plain Python function that returns a primitive type.

```python
pip install openai pydantic

def get_system_load():
    return {'load': '0.42, 0.38, 0.25'}
```

### 2. Define the schema with Pydantic
Define what parameters the model can send, adding clear field descriptions so it knows what to fill.

```python
from pydantic import BaseModel
class SystemLoadArgs(BaseModel):
    pass
```

### 3. Initialize your message array and call the model
Pass your tools list alongside your system prompt and user question.

```python
from openai import OpenAI, pydantic_function_tool
client = OpenAI()
messages = [{'role': 'user', 'content': 'Check server load'}]
response = client.chat.completions.create(
    model='gpt-4o-mini',
    messages=messages,
    tools=[pydantic_function_tool(SystemLoadArgs, name='get_system_load')]
)
```

### 4. Parse and execute the requested tool
Check if tool_calls exist, parse the JSON arguments, execute the local function, and capture output.

```
msg = response.choices[0].message
messages.append(msg)
if msg.tool_calls:
    out = get_system_load()
    messages.append({'role': 'tool', 'tool_call_id': msg.tool_calls[0].id, 'content': str(out)})
```

### 5. Run the follow-up completion to get the final answer
Send the updated message history back to the model so it can answer the original prompt using the tool output.

```python
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the initial assistant message containing tool_calls before appending the tool response. If OpenAI gets a 'tool' role message without an immediately preceding 'assistant' message carrying that matching tool_call_id, the API drops a hard 400 error.

## X / Twitter thread (copy-paste ready)

**1/** Spent hours fighting agent frameworks until I realized the whole thing is just 30 lines of Python.

**2/** Frameworks hide the mechanics: an agent just loops between asking for a tool and digesting the return value.

**3/** Tip 1: Skip raw schemas. Use pydantic_function_tool from the OpenAI SDK to turn typed models into clean tool definitions automatically.

**4/** Tip 2: Never run an open-ended while loop. Clamp your loop to 5 steps max so a failing function won't drain your API credits.

**5/** Tip 3: Feed Python exceptions directly back as the tool result—the model will often fix its own arguments on the next pass.

**6/** Build the loop from scratch once, understand the state tree, and you won't need to fight abstractions again. Writing up the full breakdown for CoderFact today.

## LinkedIn version

It was almost 2 AM when I finally closed 14 tabs of framework documentation and decided to just write raw Python.

I was trying to get a simple agent to run a system check script. Every library I installed brought in dozens of dependencies, threw cryptic async tracebacks, and hid what was actually going over the wire. It felt like assembling a factory just to flip a light switch.

So I ripped it all out. When you strip away the branding, an AI agent is only three steps wrapped in a while loop: send the conversation history with a tool list, run the Python function the model asks for, and append the result back to that history. That is it.

Once you handle the tool execution yourself, you stop fighting black-box magic. You can see the exact JSON schema, you control the timeout, and you catch the exceptions directly.

Build the basic loop manually at least once. It takes about 30 lines, gives you complete control over your context window, and saves you from debugging someone else's abstraction at midnight.

#python #softwareengineering #webdevelopment #automation

_Tags: python, aiagents, automation, softwaredevelopment_

---
*By Suman Giri — built with the CoderFact engine.*