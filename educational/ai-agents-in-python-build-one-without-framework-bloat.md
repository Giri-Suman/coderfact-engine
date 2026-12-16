# AI Agents in Python: Build One Without Framework Bloat

_Stop fighting heavy agent frameworks. Write a 30-line while loop that actually executes tool calls._

## Scroll-stopping hooks

**Hook 1.** I stayed up till 2am trying to figure out why LangChain was throwing recursion errors, only to realize an AI agent is literally just a while loop with a system prompt.

**Hook 2.** Framework wrappers hide what AI agents actually do: taking a JSON string, parsing a tool name, and running a local Python function.

**Hook 3.** You don't need complex abstractions to build your first AI agent—just the raw OpenAI SDK and native Python functions.

**Hook 4.** Most agent frameworks add 500kb of boilerplate just to call a web search script. Here is how to write one from scratch in 30 lines.

**Hook 5.** An AI agent isn't magic. It's an LLM trapped in a loop until it stops returning tool_calls. Let's build one.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to generate JSON schemas for your Python functions automatically
_Why it matters:_ Hand-writing OpenAI function definitions is error-prone and wastes massive amounts of time.

```python
from pydantic import TypeAdapter
schema = TypeAdapter(my_function).json_schema()
```

### Tip 2. Bind tools using the official openai Python SDK tool parameter directly
_Why it matters:_ Skipping third-party wrappers gives you total visibility over token usage and prompt assembly.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=msgs, tools=tools)
```

### Tip 3. Always append tool execution outputs back to the messages array as role: 'tool'
_Why it matters:_ The LLM loses context immediately if you don't feed back the exact result of the function call.

```
msgs.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 4. Cap your execution loop with an explicit max_iterations counter
_Why it matters:_ If the model gets stuck in an execution loop, it will burn through your API credit balance in minutes.

```
if iterations > 5: break
```

### Tip 5. Use rich.console to print color-coded agent thoughts and tool inputs in real-time
_Why it matters:_ Debugging multi-step tool calls in standard terminal output is a visual nightmare.

```python
from rich import print
print(f'[bold green]Executing:[/] {call.function.name}')
```

### Tip 6. Validate tool input parameters with TypeAdapter before execution
_Why it matters:_ LLMs occasionally hallucinate invalid arguments or wrong types for your python functions.

```
args = json.loads(call.function.arguments)
validated_args = MySchema(**args)
```

### Tip 7. Set tool_choice to 'auto' instead of forcing specific functions
_Why it matters:_ It lets the model naturally decide when to call a script versus when to answer the user directly.

```
client.chat.completions.create(..., tool_choice='auto')
```

## Step-by-step procedure

### 1. Install the official OpenAI package and set your key
Keep dependencies minimal. Install standard packages via pip.

```python
pip install openai pydantic
```

### 2. Define your local Python tool and its JSON schema
Write the actual logic you want the agent to execute on your machine.

```python
def get_system_load():
    import psutil
    return f'CPU Usage: {psutil.cpu_percent()}%'
```

### 3. Map function signatures to OpenAI tool specifications
Construct the exact tool schema array expected by the completions API.

```
tools = [{'type': 'function', 'function': {'name': 'get_system_load', 'description': 'Returns current CPU usage'}}
```

### 4. Write the evaluation while loop
Query the model, check for tool calls, invoke the function, and feed the output back.

```
while response.choices[0].message.tool_calls:
    # execute function and append result
    pass
```

### 5. Run the agent with a complex query and verify execution
Pass a prompt that forces tool usage and inspect the final terminal response.

```
agent('Check my current system load and tell me if it is high.')
```

## The mistake almost everyone makes

> ⚠️  Forgetting to send the entire conversation history back on every loop iteration, which causes the LLM to lose track of previous tool results and loop infinitely. Fix this by maintaining a central messages list and appending every user, assistant, and tool message sequentially.

## X / Twitter thread (copy-paste ready)

**1/** I spent hours debugging framework abstractions before realizing an AI agent is just 30 lines of Python.

**2/** Most devs overcomplicate agents. You don't need heavy wrappers to give an LLM access to your local environment.

**3/** Step 1: Define normal Python functions for your tools (like checking disk space or querying a local database).

**4/** Step 2: Pass their JSON schemas into the standard openai.chat.completions API using the tools argument.

**5/** Step 3: Run a basic while loop. If message.tool_calls exists, run your Python code and push the output back to messages.

**6/** Ditch the bloated frameworks for your first build. Write the control loop yourself so you actually know how it works.

## LinkedIn version

I stayed up past 1am last night fighting framework abstractions. All I wanted was an AI script that could inspect a local directory and run a basic cleanup command.

After digging through layers of hidden prompts and tracebacks, I nuked the dependencies and dropped down to vanilla Python. That was when it hit me—an AI agent isn't some complex system. It is literally just a standard while loop.

You send a prompt to an LLM with a list of function definitions. If the model decides it needs data, it returns a tool call request. You run your local Python code, format the output, append it to your conversation array, and call the API again.

Once you build this mechanism manually with 30 lines of clean code, the magic fades and actual engineering takes over. You gain total control over error handling, token cost, and loop limits without fighting opaque wrappers.

Stop overcomplicating your initial builds. Write the raw loop first, see how the messages array updates in real time, and build your tools from scratch.

#python #aiengineering #softwaredevelopment #coding

_Tags: python, aiagents, openai, backend_

---
*By Suman Giri — built with the CoderFact engine.*