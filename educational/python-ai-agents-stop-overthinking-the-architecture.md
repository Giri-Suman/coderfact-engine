# Python AI Agents: Stop Overthinking the Architecture

_An agent is just an LLM inside an infinite while-loop with tool definitions. That's literally it._

## Scroll-stopping hooks

**Hook 1.** Most tutorials turn AI agents into a 400-page enterprise architecture diagram when it's literally just a while-loop calling JSON functions.

**Hook 2.** Spent four hours last night wrestling LangChain abstractions until I deleted the package and wrote an agent from scratch in 40 lines of Python.

**Hook 3.** If your agent needs three orchestration frameworks just to search Google and save a text file, you're doing it wrong.

**Hook 4.** The secret to building reliable Python AI agents isn't fancy prompt engineering—it's writing strict Pydantic schemas so the model can't break your parser.

**Hook 5.** Built my first AI agent at 1am because I refused to manually scrape three APIs every morning, and the code is embarrassingly simple.

## 7 tips that actually move the needle

### Tip 1. Use OpenAI function calling schemas directly instead of raw text prompts
_Why it matters:_ Raw prompt parsing fails constantly, but native JSON tool calls give you deterministic argument structures.

```
tools = [{'type': 'function', 'function': {'name': 'get_weather', 'parameters': schema}}]
```

### Tip 2. Define tool arguments using Pydantic's BaseModel.model_json_schema()
_Why it matters:_ It auto-generates perfect JSON schemas without manual dictionary formatting mistakes.

```
class FetchArgs(BaseModel):
    url: str
schema = FetchArgs.model_json_schema()
```

### Tip 3. Set an explicit max_iterations counter on your while-loop
_Why it matters:_ Without a hard break condition, a hallucinating model will burn your entire API budget in four minutes.

```
for _ in range(10):
    response = client.chat.completions.create(...)
```

### Tip 4. Append the tool execution result right back into the messages list
_Why it matters:_ The LLM can't see the tool output unless you feed it back using the 'tool' role and matching tool_call_id.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 5. Store your tool functions in a plain Python dictionary for zero-fuss dispatch
_Why it matters:_ Maps the model's requested function name string directly to callable code without eval() or giant if-else trees.

```
AVAILABLE_TOOLS = {'scrape': scrape_url, 'calc': calculate}
fn = AVAILABLE_TOOLS[call.function.name]
```

### Tip 6. Use json.loads with a fallback try/except when decoding tool arguments
_Why it matters:_ Even modern models occasionally output truncated JSON if the token limit cuts off mid-generation.

```
try:
    args = json.loads(call.function.arguments)
except json.JSONDecodeError:
    continue
```

### Tip 7. Use python-dotenv to keep your API keys out of your Git history
_Why it matters:_ Hardcoding keys at 1am is the easiest way to leak your OpenAI credits on GitHub before dawn.

```python
from dotenv import load_dotenv; load_dotenv()
client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))
```

## Step-by-step procedure

### 1. Install the official client
Skip the mega-frameworks for your first build; all you need is the base SDK.

```python
pip install openai pydantic python-dotenv
```

### 2. Define a real tool function
Write standard Python functions that execute real tasks and return raw strings.

```python
def add(a: int, b: int) -> str:
    return str(a + b)
```

### 3. Create the tool manifest
Describe the function parameters using OpenAI's expected JSON structure so the model knows when to pick it.

```
tools = [{'type': 'function', 'function': {'name': 'add', 'description': 'Add numbers', 'parameters': {'type': 'object', 'properties': {'a': {'type': 'integer'}, 'b': {'type': 'integer'}}, 'required': ['a', 'b']}}}]
```

### 4. Spin up the message history and client
Load your environment variables and initialize your conversation array with the user goal.

```python
from openai import OpenAI
client = OpenAI()
messages = [{'role': 'user', 'content': 'What is 42 plus 89?'}]
```

### 5. Run the execution loop
Call the API, check if it wants to invoke a tool, run the function locally, and pass the answer back.

```python
tool_map = {'add': add}
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
call = response.choices[0].message.tool_calls[0]
import json
args = json.loads(call.function.arguments)
res = tool_map[call.function.name](**args)
messages.append(response.choices[0].message)
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': res})
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to send the assistant's intermediate message before sending the tool response. The API will throw a 400 error because tool messages must immediately follow an assistant message with matching tool_calls.

## X / Twitter thread (copy-paste ready)

**1/** Building your first Python AI agent doesn't require a 10k-star framework—it's just 30 lines of clean code.

**2/** Most developers get stuck because orchestration libraries hide what's actually happening: a model returning JSON instructions instead of text.

**3/** Step 1: Write ordinary Python functions. Step 2: Write JSON schemas that describe their parameters. Keep them dead simple.

**4/** Step 3: Call OpenAI with tools=tools. If the response contains tool_calls, run your local function with those arguments.

**5/** Step 4: Push the tool output back into your message array with the matching tool_call_id and invoke the model one more time.

**6/** That is the entire anatomy of an agent. Strip out the bloat, understand the loop first, and build tools you actually use.

## LinkedIn version

It was 1am, and I was staring at a 50-line stack trace from an agent framework I won't name. I just wanted a script to fetch some data, parse it, and write a summary. Instead, I was debugging dependency conflicts and nested callback abstractions.

So I deleted the virtual environment and started over with plain Python.

Here's the thing nobody tells you: an AI agent is not mystical tech. It's an LLM inside an evaluation loop. You hand the model a list of tools it's allowed to use, the model hands back a JSON payload saying 'please run function X with parameter Y', you run it, and you hand back the result.

Once you build this loop using just the OpenAI SDK and Pydantic, the magic evaporates—in the best way possible. You get full control over retries, error handling, token limits, and function execution without fighting black-box magic.

Before reaching for massive orchestration libraries on your next automation tool, build the loop by hand once. It takes 20 minutes, runs faster, and actually lets you sleep at night.

#python #automation #softwareengineering #buildinpublic

_Tags: python, aiagents, automation, openai_

---
*By Suman Giri — built with the CoderFact engine.*