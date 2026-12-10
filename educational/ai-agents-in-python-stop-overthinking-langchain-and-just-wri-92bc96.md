# AI Agents in Python: Stop overthinking LangChain and just write a loop

_An agent is just an LLM sitting inside a while loop with access to a dictionary of functions._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging LangChain abstractions last night before realizing an AI agent is literally just a while loop with tool schemas.

**Hook 2.** Most tutorials make AI agents look like PhD-level architecture when it's really just structured JSON parsing inside an eval cycle.

**Hook 3.** If you know how to write a Python dictionary and a basic while loop, you can build an autonomous agent from scratch tonight.

**Hook 4.** Stop installing 15 wrapper libraries just to make an LLM run a terminal command—write the dispatch loop yourself.

**Hook 5.** It was 1:30 AM when it clicked: your agent isn't 'reasoning', it's just picking a key from a dictionary of functions you gave it.

## 7 tips that actually move the needle

### Tip 1. Use official OpenAI function schemas directly instead of high-level agent frameworks
_Why it matters:_ It keeps your stack lean and eliminates framework-specific abstraction bugs when tracking state.

```
tools = [{"type": "function", "function": {"name": "run_sql", "parameters": {"type": "object", "properties": {"query": {"type": "string"}}}}}]
```

### Tip 2. Map function calls to an actual dictionary dispatch table
_Why it matters:_ It completely prevents sketchy eval() usage and keeps your tool routing explicitly typed.

```
TOOL_MAP = {"run_sql": execute_query, "fetch_url": scrape_page}
res = TOOL_MAP[tool_call.function.name](**json.loads(tool_call.function.arguments))
```

### Tip 3. Enforce strict schema validation using Pydantic's BaseModel
_Why it matters:_ Models hallucinate optional arguments unless you run validation before executing the Python call.

```python
from pydantic import BaseModel
class SearchArgs(BaseModel):
    query: str; limit: int = 5
```

### Tip 4. Cap your loop with a hard iteration ceiling like max_turns=5
_Why it matters:_ Runaway recursion burns your API credits fast if the model gets trapped repeating an invalid argument.

```
for turn in range(5):
    response = client.chat.completions.create(...)
    if not response.choices[0].message.tool_calls: break
```

### Tip 5. Feed tool outputs back into the exact same message thread as role 'tool'
_Why it matters:_ The LLM won't know the result of its own action unless you append the execution output with matching tool_call_id.

```
messages.append({"role": "tool", "tool_call_id": call.id, "content": str(output)})
```

### Tip 6. Use litellm instead of vendor-specific SDKs to switch models on the fly
_Why it matters:_ You can swap between local Ollama instances and Claude without changing your agent loop logic.

```python
from litellm import completion
res = completion(model="ollama/llama3", messages=messages, tools=tools)
```

### Tip 7. Dump system prompt operational boundaries directly into the base instructions
_Why it matters:_ Telling the model to state 'DONE' when finished stops it from hallucinating endless follow-up checks.

```
SYSTEM = "Execute the minimum actions required. When you have the answer, respond directly without calling tools."
```

## Step-by-step procedure

### 1. Install the lightweight client
Skip the heavy agent frameworks and stick to the raw OpenAI SDK for full control.

```python
pip install openai python-dotenv
```

### 2. Define a concrete Python function to serve as a tool
Write standard Python functions that return plain strings or serializable dicts.

```python
def add_numbers(a: int, b: int) -> str:
    return str(a + b)
```

### 3. Declare the JSON schema for your function
Tell the model the exact arguments, types, and descriptions it needs to produce.

```
tools = [{"type": "function", "function": {"name": "add_numbers", "description": "Add two ints", "parameters": {"type": "object", "properties": {"a": {"type": "integer"}, "b": {"type": "integer"}}, "required": ["a", "b"]}}}]
```

### 4. Build the evaluation while-loop
Query the API, inspect if tool_calls exist, execute the local function, and append the output to conversation history.

```
messages = [{"role": "user", "content": "What is 42 + 58?"}]
while True:
    resp = client.chat.completions.create(model="gpt-4o-mini", messages=messages, tools=tools)
    msg = resp.choices[0].message
    messages.append(msg)
    if not msg.tool_calls: break
    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)
        out = add_numbers(**args)
        messages.append({"role": "tool", "tool_call_id": call.id, "content": out})
```

### 5. Print the final synthesized answer
Verify that your loop terminates cleanly and outputs the correct response using the data returned by the tool.

```python
print(messages[-1].content)
# Output: 42 + 58 is 100.
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's intermediate message containing 'tool_calls' before appending the 'tool' response. The API will throw a 400 error because every tool response must immediately follow the assistant message that requested it.

## X / Twitter thread (copy-paste ready)

**1/** Stop wrestling with massive agent frameworks—you can write an AI agent from scratch in 30 lines of Python.

**2/** Spent way too long last night debugging dependency conflicts before realizing an agent is just a while loop wrapped around a dispatch table.

**3/** 1. Define plain Python functions and put them in a dict: TOOL_MAP = {'search': search_fn}. No magic wrappers needed.

**4/** 2. Pass standard tool schemas to client.chat.completions.create() so the model knows what parameters to output.

**5/** 3. When tool_calls come back, run the function, append role='tool' with the matching tool_call_id, and re-prompt.

**6/** Full code is dirt simple, has zero hallucinated abstractions, and won't break on the next framework update. Try it tonight.

## LinkedIn version

It was 1:00 AM last night, and I was knee-deep in dependency hell trying to build a basic automated scraper agent.

I had pulled in bloated agent frameworks, fought against strange abstractions, and spent two hours reading GitHub issues for errors that had nothing to do with my code. I shut my laptop, annoyed, made some tea, and realized something obvious: an AI agent isn't magic.

An agent is literally just a while loop.

You give an LLM a prompt and a schema of functions you wrote. The LLM returns a structured JSON payload saying, 'Hey, run this function with these inputs.' You run that function in Python, capture the string output, hand it back to the LLM, and ask, 'What next?' You keep doing that until the model decides it has enough info to answer your original question.

Once you strip away the third-party wrappers, the core pattern takes 30 lines of plain Python. You map tool names to a simple dispatch dictionary, enforce a hard turn limit so it doesn't spin infinitely, and parse the responses with standard libraries.

Stop waiting for third-party libraries to stabilize before building autonomous tools for your workflow. Write the raw loop yourself first—you'll actually understand what your code is doing when it breaks.

#python #ai #softwareengineering #coding

_Tags: python, aiagents, automation, softwaredevelopment_

---
*By Suman Giri — built with the CoderFact engine.*