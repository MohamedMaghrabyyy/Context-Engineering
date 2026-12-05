
# Context Engineering

Context engineering is not just about properly writing a prompt; it's about providing the **right information, in the right format, at the right time**.

### Why not just put everything in the context window?

New frontier models can have huge context windows, so why don't we just cram everything into them and let the model sort it out?

Because a model's ability to retrieve and reason over information can degrade as the context grows. This phenomenon is commonly referred to as **context rot**.

Even when a model supports a very large context window, it doesn't necessarily mean it can use all that information equally effectively.

In agentic workflows, context can grow very quickly because every step may add tool outputs, retrieved documents, previous responses, and other information. Coding agents such as Claude Code and Codex can accumulate substantial amounts of context across multiple turns.

### The Three Principles of Context Engineering

**1. Right Information:**
- Use multiple search methods.
- Retrieve data from multiple relevant sources.
- Decompose large queries into smaller, more relevant queries.
- Avoid retrieving irrelevant or redundant information.

**2. Right Format:**
- Remove unnecessary information.
- Summarize information when needed.
- Extract important details.
- Add metadata to make information easier to understand and retrieve.

**3. Right Time:**
- Update memory when important changes occur.
- Retrieve information from memory when needed.
- Store important task state so it can be recovered in subsequent steps.

---

## Harness

A **harness** is the part of an agentic system responsible for managing the interaction between the user, the model, and external resources.

It typically handles:
- Receiving user input.
- Constructing the context and sending it to the model.
- Managing system prompts and instructions.
- Executing tools requested by the model.
- Managing tool outputs and passing them back to the model.
- Handling memory, logging, and other orchestration logic.

The harness essentially controls how the agent operates.

## Context Components

**1. System Prompt:**

A set of instructions that guides the model's behavior (role, identity, constraints, available capabilities, etc.).

**2. User Input:**

The task or instructions given by the user.

**3. Memory:**

Facts, rules, preferences, or artifacts retrieved from previous sessions or earlier stages of a task.

**4. Tools:**

Actions exposed to the model by the harness, particularly actions that retrieve information from databases, files, websites, or external services.

Tool definitions and descriptions are also part of the context because the model needs to understand which tools are available and when to use them.

**5. Reasoning Traces:**

Records of the agent's execution and decision-making process. Depending on the system, these may include model outputs, tool calls, intermediate results, and execution metadata.

Note: Internal model reasoning is not necessarily exposed or available for logging. Observable execution traces are generally more reliable for debugging.

---

## Context Failure Modes

**1. Context Poisoning:**

Incorrect or misleading information enters the context and influences the model's subsequent decisions.

**2. Context Clash:**

Conflicting information enters the context, creating ambiguity and potentially causing inconsistent or unpredictable decisions.

**3. Context Confusion:**

Two or more tools have ambiguously worded or overly similar descriptions, making it difficult for the model to distinguish between them and select the appropriate one.

**4. Context Distraction:**

Irrelevant information or details from unrelated tasks fill up the context window, distracting the model from the actual task.

These failures are not necessarily caused by the model itself; they can result from the quality and organization of the context provided to it.

The goal is to provide the model with relevant, accurate, and unambiguous information.

## Context Rot

As the context grows, the model's ability to effectively use all the information may degrade.

Potential consequences include:
- **Reduced attention:** Information that appears in the middle of a long context or is mentioned infrequently may be harder to retrieve and use.
- **Increased cost:** More input tokens generally mean higher inference costs.
- **Increased latency:** Processing larger contexts generally takes more time.

**Context Window:**

The maximum number of tokens a model can process in a single request, including the input context and, depending on the model, the generated output.

**Effective Context Window:**

The amount of context a model can use while still maintaining an acceptable level of performance and response quality.

The effective context window can be significantly smaller than the advertised context window. Some studies have demonstrated substantial performance degradation even when using only a fraction of the available context. The exact threshold depends on the model, task, and context structure; it is not a universal percentage.

### Context Failure Modes vs. Context Rot

An important distinction:

- **Context Failure Modes:** Problems with the quality of the information entering the context (incorrect, conflicting, ambiguous, or irrelevant information).
- **Context Rot:** Degradation in the model's ability to effectively use information as the context grows, even if the information itself is correct.

However, the larger the context becomes, the more likely it is to contain irrelevant, redundant, or conflicting information, potentially increasing the likelihood of context failure modes.

---

## Hooks vs. Tools

**Hook:**

A function that is executed automatically by the harness before or after a specific operation.

Hooks are generally invisible to the model. The harness determines when to execute them, rather than the model deciding to call them.

Examples:
- Logging before and after tool execution.
- Validating tool arguments.
- Modifying or filtering tool outputs.
- Tracking execution time.

**Tool:**

An action or function exposed to the model. The model decides whether to call it and which tool to use based on its instructions and the current task.

The general flow:

1. The model decides to call a tool.
2. The model generates the tool call and its arguments.
3. The harness executes the tool.
4. The tool returns its output.
5. The harness appends the output to the context.
6. The model receives the updated context and continues execution.

## Spans vs. Traces

**Span:**

A record representing a single unit of work during execution, such as a tool call, an LLM request, or a database query.

A span typically contains:
- Operation name.
- Start and end timestamps.
- Input and output metadata.
- Execution status.
- Parent-child relationships with other spans.

**Trace:**

A collection of related spans representing an entire execution or workflow.

For example, an agent trace might contain:
- User input.
- Model requests and responses.
- Tool calls and their outputs.
- Execution steps and timing.
- Internal harness operations and other metadata.

A trace allows us to understand and debug the complete execution flow.

---

## How to Capture Traces

**1. Logging Hooks:**

Write hooks that execute before and after tool calls or other important operations.

These hooks can capture information such as:
- Tool name and arguments.
- Tool output.
- Execution time.
- Success or failure status.

Tracing frameworks such as Arize Phoenix and Langfuse provide functionality for collecting and visualizing these traces, but basic logging can also be implemented manually.

**2. Structured Logging from the Model:**

Ask the model to provide additional structured fields alongside its tool calls, such as:
- A short explanation of why it selected a particular tool.
- The intended purpose of the call.
- The expected result.

This can help with debugging and understanding tool-selection behavior.

Note: These explanations are model-generated justifications, not necessarily faithful representations of the model's internal reasoning. Prefer logging observable inputs, outputs, and execution events as the primary source of truth.

---

## Prompt Debt

Prompt debt occurs when we rely on repeatedly adding instructions and corrections to a prompt to fix problems in an agent's behavior.

For example:

1. We build an agent using a frontier model with a large context window.
2. The agent performs most tasks correctly.
3. We discover small edge-case bugs.
4. Instead of fixing the underlying issue, we keep adding instructions to the prompt telling the model how to handle each edge case.
5. Over time, the prompt becomes increasingly long, complex, and fragile.

**Why is this a problem?**

- The prompt becomes harder to maintain.
- New instructions can conflict with existing ones.
- Fixing one edge case may introduce another.
- The behavior becomes increasingly dependent on a particular model's interpretation of the prompt.
- Switching to another LLM may produce different behavior, requiring additional adjustments.

**The solution:**

Instead of continuously adding prompt instructions, identify the underlying cause of each problem and fix it at the appropriate level.

For example:
- Use deterministic code for operations that don't require an LLM.
- Improve tool descriptions and schemas.
- Validate inputs and outputs.
- Improve retrieval and context construction.
- Add automated evaluations and regression tests.
- Keep system prompts focused on instructions that genuinely require model judgment.

The goal is to build a reliable system rather than relying on an increasingly complicated prompt.
