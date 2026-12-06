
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


# Agentic Search

**Normal (Predefined) Search:**

A predefined search workflow consists of hardcoded steps, usually defined in the system prompt or application logic. The model follows these instructions and makes the specified tool calls to accomplish the task.

The search strategy and sequence of operations are largely predetermined.

**Agentic Search:**

Instead of providing a predefined sequence of steps, we provide the model with:
- The task it needs to accomplish.
- Available tool definitions.
- Relevant instructions and constraints.

The model then decides what information it needs, which tools to use, and how to approach the task.

It can autonomously take zero or more steps (an unspecified number of tool calls) to accomplish the task. We can also impose a maximum number of steps or tool calls to control execution.

This reasoning allows the model to:
- Fill gaps in the available information.
- Choose the most appropriate tools.
- Determine the order in which tools should be called.
- Adapt its search strategy based on previous results.
- Retrieve information from multiple data sources (databases, web search, APIs, etc.).

**Example:**

If we ask an agent to compare two products, it might:
1. Search the web for both products.
2. Retrieve their prices from a database.
3. Call an API to retrieve their specifications.
4. Search for customer reviews.
5. Combine the retrieved information and generate a comparison.

The model determines which steps are necessary rather than blindly following a predefined sequence.

**RAG vs. Agentic Search:**

RAG (Retrieval-Augmented Generation) typically uses a predefined retrieval pipeline:

1. Receive a user query.
2. Retrieve relevant chunks/documents from a knowledge base.
3. Optionally rerank and filter the retrieved results.
4. Add the retrieved information to the prompt.
5. Generate a response using the augmented context.

Agentic search gives the model more control over the retrieval process. It can decide which sources to query, which tools to use, and whether additional retrieval steps are necessary.

Note: RAG and agentic search are not mutually exclusive. An agent can use a RAG pipeline as one of its tools.

---

## Tips on Tool Definitions

Tool definitions are provided to the model either through the system prompt or through the dedicated tools field in the model API call.

Tool definitions should clearly specify:

- **Description:** What the tool does.
- **Inputs:** What arguments it accepts, their types, and expected formats.
- **Outputs:** What it returns and in what format.
- **When to use:** The situations in which the tool should be called.
- **When NOT to use:** Situations in which the tool is inappropriate.
- **Relationship with other tools:** Explain similarities and differences between tools to prevent confusion when selecting the appropriate one.

Clear tool definitions help the model select the correct tool and provide valid arguments.

---

## Tool Registries

When we have a very large number of tools, including all their definitions in every model call can:
- Consume a significant number of tokens.
- Fill up the context window with unnecessary information.
- Make it harder for the model to identify and select the appropriate tool.
- Increase the likelihood of tool-selection errors.

A possible solution is a **Tool Registry**, which acts as a search engine for available tools.

### How It Works

A tool registry generally consists of two main components:

**1. Tool Repository:**

A collection of available tool definitions and their descriptions. These can be stored in a database, vector store, or another searchable data structure.

**2. Tool Search Mechanism:**

A search tool that allows the model to search the repository for the tools it needs.

The general workflow:

1. The model receives the user's task and the tool-search tool definition.
2. The model searches the tool registry for the appropriate tools.
3. The registry retrieves the relevant tool definitions.
4. The harness makes those tools available to the model.
5. The model calls the selected tools to accomplish the task.

### Advantages

- Reduces the number of tool definitions included in the initial context.
- Makes systems with hundreds or thousands of tools more manageable.
- Helps the model focus on the tools relevant to the current task.

### Disadvantages

- Introduces additional latency because the model needs to search for tools before using them.
- Adds another retrieval mechanism that needs to be maintained.
- Poor tool retrieval can prevent the model from discovering the correct tool.

### When to Use a Tool Registry?

If we have a small number of tools and most of them are frequently used, including all their definitions in every model call is generally simpler and cheaper.

However, when we have a large number of tools and only a small subset is relevant to each task, a tool registry can reduce context consumption and improve tool selection.

The trade-off is between the additional retrieval overhead and the cost of including all tool definitions in every request.

