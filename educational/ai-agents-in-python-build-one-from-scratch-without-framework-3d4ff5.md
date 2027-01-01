# AI agents in Python: build one from scratch without framework bloat

_Stop overcomplicating agents with heavy abstractions — build a clean execution loop in 30 lines of Python._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging LangChain abstraction layers before realizing a Python while-loop and string parsing does the exact same thing.

**Hook 2.** Most AI agent tutorials sell you massive frameworks you don't need — here is how to build one using pure Python and the OpenAI API.

**Hook 3.** An AI agent isn't magic; it is literally just an LLM sitting inside a structured while-loop with access to functions.

**Hook 4.** Woke up at 1 AM furious that my agent kept looping infinitely, so I tore out the framework and wrote a bare-metal loop instead.

**Hook 5.** If you know how to use Python's json library and basic while-loops, you already know how to build an AI agent.

## 7 tips that actually move the needle

### Tip 1. Use structural sub-prompts instead of one massive system prompt
_Why it matters:_ Break context into system instructions, tool definitions, and historical messages to stop the model from hallucinating tool arguments.

```
messages = [{'role': 'system', 'content': 'You execute tools.'}, {'role': 'user', 'content': query}]
```

### Tip 2. Bind native Python functions using the openai tools schema
_Why it matters:_ Passing raw JSON schemas forces the model to emit clean, typed JSON instead of freeform text you have to parse manually.

```
tools = [{'type': 'function', 'function': {'name': 'search_db', 'parameters': {...}}}]
```

### Tip 3. Implement a strict maximum iteration counter in your execution loop
_Why it matters:_ Prevents runaway API bills when the model gets stuck in an infinite tool-calling loop.

```
for _ in range(max_retries):
    response = client.chat.completions.create(...)
    if not response.tool_calls: break
```

### Tip 4. Use pydantic to validate tool inputs before execution
_Why it matters:_ LLMs occasionally pass strings where integers belong, which breaks your backend functions silently.

```
class SearchArgs(BaseModel):
    query: str
    limit: int = 5
```

### Tip 5. Append tool execution responses directly back to the message history
_Why it matters:_ The LLM needs to see the output of its previous action to decide the next logical step.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 6. Log raw API inputs and outputs with rich or structlog
_Why it matters:_ Debugging agent state without seeing the exact context history sent to the API is a recipe for lost sleep.

```python
import structlog
logger.info('agent_step', tool=call.function.name, args=call.function.arguments)
```

### Tip 7. Use tenacity to handle rate limits and transient API timeouts
_Why it matters:_ Network hiccups shouldn't crash a multi-step workflow midway through execution.

```python
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
def call_llm(): ...
```

## Step-by-step procedure

### 1. Step 1: Install dependencies and set up client
Install the lightweight openai SDK and python-dotenv to handle your environment secrets clean and fast.

```python
pip install openai python-dotenv pydantic
```

### 2. Step 2: Define your core local tool
Write a plain Python function that performs a real action, like fetching data or calculating a result.

```python
def get_weather(location: str) -> str:
    return f'24°C and clear in {location}'
```

### 3. Step 3: Build the JSON tool schema
Describe your function to the API using OpenAPI specs so the LLM understands when and how to invoke it.

```
tools = [{'type': 'function', 'function': {'name': 'get_weather', 'description': 'Get weather', 'parameters': {'type': 'object', 'properties': {'location': {'type': 'str'}}}}}]
```

### 4. Step 4: Construct the ReAct dispatch loop
Write the evaluation loop that calls the model, checks for function requests, executes them locally, and feeds results back.

```
while steps < 5:
    res = client.chat.completions.create(model='gpt-4o', messages=msgs, tools=tools)
    msg = res.choices[0].message
    msgs.append(msg)
    if not msg.tool_calls: break
    # execute matching local tool and append to msgs
```

### 5. Step 5: Add state termination and output logging
Break out of the loop cleanly when the LLM signals it has a final answer for the user prompt.

```python
if not msg.tool_calls:
    print(f'Final Output: {msg.content}')
```

### 6. Step 6: Verify execution with a multi-step query
Pass a prompt that forces tool execution to confirm your loop parses arguments, runs functions, and yields a correct answer.

```
run_agent('What should I wear today in Kolkata based on the current weather?')
```

## The mistake almost everyone makes

> ⚠️  Passing tool outputs back as 'user' or 'system' messages instead of using the explicit 'tool' role with matching 'tool_call_id'. This causes modern models to lose context alignment and hallucinate previous calls. Fix it by matching every tool response to its specific tool_call_id generated by the API.

## X / Twitter thread (copy-paste ready)

**1/** Building an AI agent doesn't require 10 MB of framework abstractions. You just need Python and a loop.

**2/** Spent hours wrestling with agent frameworks last night before throwing them out to build a bare-metal implementation.

**3/** Step 1: Define a plain Python function and map it to an OpenAI function schema using standard JSON types.

**4/** Step 2: Create a simple while-loop. Call the completion endpoint with your message history and declared tools.

**5/** Step 3: If tool_calls exist, execute the local function, append the response with role='tool', and continue the loop.

**6/** Stop fighting framework bugs. Build it raw first, understand the loop, and save yourself the 1 AM debugging headaches.

## LinkedIn version

I spent half of last night fighting high-level framework abstractions that were supposed to make building AI agents 'easy'.

Around 1 AM, after hitting my third untraceable internal context error, I cleared the file. I decided to build the agent using nothing but standard Python and the official OpenAI SDK.

Turns out an AI agent isn't a complex black box. It’s just an evaluation loop. You send messages to an LLM, check if it wants to call a local tool, run that tool in Python, append the output back to the message history, and repeat until it gives you a final answer.

Stripping away the framework bloat meant I could actually log every state transition, enforce hard limits on iterations to save API costs, and handle failures cleanly without wading through five layers of library stack traces.

If you are starting out with agents, skip the heavy wrappers. Write the while-loop yourself first. You’ll figure out how agents actually work in 30 minutes instead of losing half your night to framework magic.

python ai softwareengineering webdevelopment automation

_Tags: python, aiagents, automation, openai_

---
*By Suman Giri — built with the CoderFact engine.*