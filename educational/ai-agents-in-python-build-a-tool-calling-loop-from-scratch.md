# AI Agents in Python: Build a Tool-Calling Loop from Scratch

_Stop paying for shiny wrapper frameworks when a 20-line while loop does the exact same thing._

## Scroll-stopping hooks

**Hook 1.** Most 'AI agent' frameworks are just 5,000 lines of abstraction hiding a basic while loop.

**Hook 2.** I spent 3 hours debugging LangChain abstraction layers last night before throwing it out and writing a 30-line Python loop that actually worked.

**Hook 3.** You don't need a heavy framework to build an AI agent—just raw OpenAI tool calling and a while loop.

**Hook 4.** If your LLM can't actually run code or hit an API, it's not an agent—it's just a chat window.

**Hook 5.** Building an AI agent sounds complex until you realize it's just prompt -> parse tool call -> execute function -> repeat.

## 7 tips that actually move the needle

### Tip 1. Use pydantic for structured tool definitions instead of writing raw JSON schemas by hand
_Why it matters:_ It keeps your schemas type-safe and automatically syncs your Python functions with the LLM API expected format.

```python
from pydantic import BaseModel, Field
class SearchDocs(BaseModel):
    query: str = Field(description='The search query to run')
```

### Tip 2. Bind native Python functions directly using strict tool outputs
_Why it matters:_ It prevents the model from inventing non-existent parameters and breaking your execution loop.

```
tools = [openai.pydantic_function_tool(SearchDocs)]
```

### Tip 3. Cap your loop iterations with a strict max_steps counter
_Why it matters:_ Uncapped agent loops will happily burn through your entire API budget in an infinite execution loop.

```
FOR_LOOP_LIMIT = 5
for _ in range(FOR_LOOP_LIMIT): pass
```

### Tip 4. Log raw function execution responses back to the message history as the 'tool' role
_Why it matters:_ The LLM needs the exact execution result fed back into context to decide its next action.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 5. Use instructor library to enforce strict JSON schemas on standard model outputs
_Why it matters:_ It patches your API client to return validated Pydantic objects instead of unpredictable strings.

```python
import instructor; client = instructor.from_openai(OpenAI())
```

### Tip 6. Store system prompts in separate .txt or .jinja2 files instead of hardcoded strings
_Why it matters:_ It keeps your Python logic clean and lets you tweak agent behavior without touching executable code.

```
prompt = open('agent_prompt.txt').read()
```

### Tip 7. Inspect raw API calls using httpx event hooks during local debugging
_Why it matters:_ You can see the exact tool call payloads passing between your script and the LLM provider.

```
client = OpenAI(http_client=httpx.Client(event_hooks={'request': [print]}))
```

## Step-by-step procedure

### 1. Step 1: Set up dependencies and OpenAI client
Install the official openai SDK and pydantic to handle model interactions and tool validation.

```python
pip install openai pydantic
```

### 2. Step 2: Define your local tools as Python functions
Write the actual functions your agent will call when it needs external data or execution capabilities.

```python
def get_weather(location: str) -> str:
    return f'22°C and sunny in {location}'
```

### 3. Step 3: Register functions with JSON schema definitions
Map your Python functions into the tool format expected by the model's API.

```
tools = [{'type': 'function', 'function': {'name': 'get_weather', 'description': 'Get weather', 'parameters': {'type': 'object', 'properties': {'location': {'type': 'string'}}, 'required': ['location']}}}]
```

### 4. Step 4: Build the core execution loop
Write the evaluation loop that calls the LLM, checks for requested tool calls, executes them locally, and feeds results back.

```
messages = [{'role': 'user', 'content': 'What is the weather in Kolkata?'}]
response = client.chat.completions.create(model='gpt-4o', messages=messages, tools=tools)
# append tool call and execute logic here
```

### 5. Step 5: Run and verify the agent output
Pass a multi-step query and confirm the model autonomously invokes your Python code to solve the prompt.

```
# Verification output
# Model requested: get_weather('Kolkata')
# Executed locally -> Returned: 22°C and sunny in Kolkata
# Final answer: It is currently 22°C and sunny in Kolkata.
```

## The mistake almost everyone makes

> ⚠️  Passing tool execution results back to the model as 'user' or 'system' messages. The API expects role: 'tool' paired with the exact 'tool_call_id' provided in the previous turn, or it loses track of which function execution succeeded.

## X / Twitter thread (copy-paste ready)

**1/** Most 'AI agent' frameworks are just 5,000 lines of abstraction hiding a basic while loop.

**2/** Last night I got tired of fighting bloated agent libraries that broke on simple API updates. So I stripped it all back to raw Python.

**3/** An agent only needs 3 things: a message history array, a tool definition array, and an execution loop.

**4/** Define your tools using standard Pydantic schemas so the LLM gets strict parameter types.

**5/** Run a bounded while loop. If response.tool_calls exists, execute the local function and push the output back to messages with role='tool'.

**6/** Stop adding heavy abstractions before you understand the raw 20-line loop powering them. Full breakdown in my bio.

## LinkedIn version

It was 1:00 AM last night when I finally gave up on debugging a third-party agent framework.

Every time the provider updated their API, three layers of library abstractions broke. I was spending more time fixing wrapper bugs than actually building automation tools for CoderFact.

So I threw out the dependencies and built an agent from scratch in raw Python. It took 20 lines of code.

At its core, an AI agent isn't magic. It's just an array of conversation history, a tool definition schema, and a simple execution loop. The model looks at your input, decides if it needs a tool, and returns a JSON payload asking to run your Python function. You run it locally, pass the string output back to the model, and repeat until it finishes.

Before pulling in heavy agent frameworks that obscure what is happening under the hood, build the tool-calling loop yourself once. You'll save hours of debugging later.

python ai softwareengineering backend automation

_Tags: python, aiagents, openai, backend_

---
*By Suman Giri — built with the CoderFact engine.*