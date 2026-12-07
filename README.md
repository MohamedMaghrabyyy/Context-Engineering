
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

# Context Management

Context management is just as important as having good search tools to retrieve information.

It involves maintaining, formatting, and organizing the context over time, as well as deciding what information should be sent to the model at each step.

Simply appending everything to the context and sending it to the model each time can result in:
- Repeated information.
- Conflicting information.
- Unnecessarily long context.
- Stale information (information that is no longer relevant, such as flawed code that has already been fixed).
- Irrelevant information from previous tasks.

All of these can contribute to **context rot** and context failure modes (context poisoning, clash, confusion, and distraction).

### How to Manage Context

Instead of blindly appending everything, we can optimize tool outputs and manage the existing context using several techniques:

1. **Selective Tool Outputs:** Send only the relevant fields from a tool's output instead of its entire response.
2. **Summarization:** Send a summary of the tool output while keeping the full data available elsewhere for future retrieval.
3. **Truncation:** Maintain a fixed-size context window by removing older portions of the context.
4. **Compaction:** Replace a large portion of the context with a summary containing the important information needed to continue the task.
5. **Removing Redundant Information:** Remove or shorten tool calls and outputs that are no longer needed, such as duplicate tool calls.

Removing unnecessary information from the context is generally referred to as **pruning**.

---

## Pruning

Pruning is the process of removing irrelevant or redundant information before injecting it into the model's context.

It is typically performed after retrieval and before context construction, often using hooks in the harness.

There are two important pruning techniques:

### 1. Deduplication

Preventing duplicate documents or information from entering the context.

This can be done using several approaches:

**Exact Matching:**
- Check document IDs and remove documents that have already been retrieved.
- Compare exact text to identify duplicates.

**Normalized Text Matching:**
- Normalize text by removing unnecessary whitespace and applying other normalization techniques.
- Compare the resulting text to identify duplicates.

**Semantic Similarity:**
- Use embedding models to calculate the semantic similarity between documents.
- Remove documents whose similarity exceeds a predefined threshold.

Multiple techniques can be combined to improve deduplication.

### 2. Extraction

Instead of injecting an entire document into the context, extract and inject only the relevant portions of its text.

This can be done using:

**Embedding Models:**
- Calculate the similarity between document chunks and the query.
- Retrieve the most relevant chunks based on their similarity scores.
- Apply a predefined threshold to filter out irrelevant chunks.

Embeddings are generally faster and cheaper, but similarity scores don't necessarily capture the broader task requirements.

**LLM-as-a-Judge:**
- Use an LLM to evaluate which portions of a document are relevant.
- The LLM can consider the broader task and context instead of relying exclusively on similarity to the current query.

This approach is generally more expensive and slower but can provide better contextual judgments.

**Cross-Encoders:**

Cross-encoders can evaluate the relevance of a query-document pair by processing both together. They generally provide more accurate relevance scoring than embedding similarity but require more computation.

Extraction reduces the number of tokens injected into the context, helping prevent context rot and context failure modes.

However, combining extraction with deduplication introduces an important problem.

**The Problem with Document-Level Deduplication:**

Imagine the following scenario:

1. We retrieve document A.
2. We extract lines 10–20 because they are relevant to the current task.
3. We store its document ID in the list of already retrieved documents.
4. Later, we need different information from document A, specifically lines 50–60.
5. The deduplication mechanism sees that document A has already been retrieved and removes it entirely.

As a result, we lose potentially relevant information from a document simply because we retrieved a different portion of it earlier.

**Solution:**

Instead of tracking retrieved documents using only their document IDs, associate the document ID with the extracted sections or line numbers.

For example:
- Document A, lines 10–20.
- Document A, lines 50–60.

This allows us to track which portions have already been retrieved without excluding the entire document.

Scratch pads can also help solve this problem by keeping the full document available for future reference.

---

## Truncation

Truncation is the process of removing an entire portion of the context, usually from the beginning, to reduce its size.

When truncating, we should:
- Preserve the system prompt and necessary tool definitions.
- Remove complete turns rather than cutting through the middle of a turn.
- Preserve important task state and information required for continuation.

A useful approach is removing reasoning fields and intermediate outputs from previous tasks or queries because once those tasks are completed, their intermediate reasoning is often no longer needed.

However, we should distinguish between removing intermediate reasoning and removing important conclusions or decisions. The latter may still be necessary for future steps.

Truncation is relatively simple, but it comes with a major drawback: the model loses the removed information entirely unless it has been preserved somewhere else.

Sometimes, instead of truncating information and continuing without any knowledge of it, it is better to summarize the context and preserve the most important information.

This leads us to **Compaction**.

---

## Compaction

Compaction is the process of replacing a large portion of the context with a shorter summary that preserves the important information needed to continue the task.

Instead of keeping every previous interaction, we retain:
- Important steps already completed.
- Relevant information and findings.
- Current task state.
- Important decisions and constraints.
- Remaining goals and next steps.

### How to Trigger Compaction

There are two common approaches:

**1. Automatic Compaction Using Hooks:**

The harness automatically triggers compaction when a predefined condition is met.

For example:
- The context exceeds a certain token limit.
- The remaining context budget becomes too small.
- A particular execution stage is completed.

**2. Agent-Initiated Compaction Using Tools:**

We provide the agent with a compaction tool and allow it to decide when compaction is necessary.

This can result in more task-oriented compaction because the agent can consider the current task state and determine what information is important for continuation.

### Important Considerations

- The compaction prompt is extremely important because it determines what information gets preserved and what gets discarded.
- We should use standardized, reusable compaction prompts rather than creating inconsistent summaries.
- We need to decide when compaction should happen to avoid waiting until the context is already too large.
- The summary must preserve important constraints, decisions, and task state, not just summarize the conversation chronologically.

Coding agents such as Codex and Claude Code use context-management mechanisms to preserve important information while controlling context growth.

---

## Evaluation

Evaluation here follows the same general principles discussed in the previous evaluation notes.

However, one particularly important aspect is evaluating the quality of extraction.

We can compare the actual retrieved and extracted information against **golden examples** containing the information that should be available to answer a particular query.

We can then measure Recall to determine how much of the required information was successfully retrieved.

The objective is to find a balance:

- Too much information increases context size and the likelihood of context rot and context failure modes.
- Too little information means we might miss important details that affect the answer.

### False Positives vs. False Negatives in Extraction

When evaluating extraction, we need to distinguish between false positives and false negatives.

Consider the following scenario:

We have a document containing 10 relevant pieces of information and 90 irrelevant pieces of information for a particular task.

The extraction mechanism should ideally extract all 10 relevant pieces and exclude the other 90.

**1. False Positive (FP):**

An irrelevant piece of information is incorrectly classified as relevant and included in the context.

Example:
- The document contains information about database configuration and frontend styling.
- Our task is to debug a database issue.
- The extraction mechanism includes frontend styling information even though it is irrelevant.

**Impact:**
- Increases context size unnecessarily.
- Introduces noise and potentially distracting information.
- Can contribute to context distraction and context rot.

**2. False Negative (FN):**

A relevant piece of information is incorrectly classified as irrelevant and excluded from the context.

Example:
- We are debugging a database issue.
- A document contains an important configuration detail buried in a section that doesn't appear directly related to the query.
- The extraction mechanism excludes it.

**Impact:**
- Important information is missing from the context.
- The model might produce an incorrect answer.
- The model might make unnecessary tool calls to retrieve the missing information.
- It can lead to incomplete reasoning or incorrect decisions.

### Precision and Recall

These two types of errors are reflected in Precision and Recall:

**Precision:**

Out of everything we extracted, how much was actually relevant?

\[
Precision = \frac{TP}{TP + FP}
\]

**Recall:**

Out of everything that was actually relevant, how much did we successfully extract?

\[
Recall = \frac{TP}{TP + FN}
\]

Where:
- TP (True Positive): Relevant information correctly extracted.
- FP (False Positive): Irrelevant information incorrectly extracted.
- FN (False Negative): Relevant information incorrectly excluded.

**The Trade-off:**

- High Precision means less irrelevant information enters the context.
- High Recall means less relevant information is accidentally discarded.

We generally want both to be high, but there can be a trade-off depending on the task.

For context management, missing an important piece of information (FN) can sometimes be more damaging than including a little irrelevant information (FP).

**An Important Problem: Query-Level vs. Task-Level Relevance**

A piece of information might be irrelevant to the current query but relevant to the overall task.

For example:

- Overall task: Debug a failing payment workflow.
- Current query: Investigate why the database transaction is failing.
- Retrieved document: Contains both database transaction details and payment validation rules.

Payment validation rules might not be directly relevant to the current database query, but they could become important when investigating the overall payment workflow.

If extraction only considers the current query, it might discard information needed in a later step.

Therefore, extraction should consider the broader task whenever possible, not just the immediate query.

---

## Scratch Pads

Sometimes an agent retrieves a portion of a document using extraction but doesn't get the intended result.

It might decide to search for the document again and retrieve another portion.

Repeated retrieval can be expensive and introduce additional latency, especially when multiple tool calls are involved.

A **Scratch Pad** can solve this problem by acting as an external memory store for information that the agent might need later.

### How It Works

1. The agent retrieves a document.
2. It extracts the relevant portion and stores the full document in a scratch pad.
3. It keeps a description, document ID, or another pointer to identify the stored document.
4. If it needs more information from that document later, it can retrieve it from the scratch pad instead of searching for the document again.

The scratch pad essentially allows the agent to preserve information outside the main context window and retrieve it when needed.

### Important Considerations

**1. Keeping Information Updated:**

Scratch pads must be maintained properly.

Outdated information can:
- Poison the context with incorrect information.
- Introduce conflicting information.
- Become irrelevant as the task progresses.

For example, if a scratch pad stores an old version of a code file after the agent has already modified it, retrieving that old version can lead to incorrect decisions.

**2. Tool Call Overhead:**

Accessing a scratch pad is itself a tool call.

Repeatedly retrieving the same information from the scratch pad can introduce unnecessary latency and tool-call overhead.

If some information is frequently needed in the current task, it might be better to keep it directly in the context instead of repeatedly retrieving it.

**3. Choosing What to Store:**

Scratch pads are most useful for information that:
- Is too large to keep in the context.
- Might be needed again later.
- Is expensive to retrieve from its original source.
- Can be identified and retrieved using a stable reference or pointer.

The goal is to balance context size against the cost of retrieving stored information.

---

## Summary: Context Management Techniques

| Technique | Purpose | Main Trade-off |
|---|---|---|
| Selective Tool Outputs | Include only necessary output fields | May discard useful details |
| Deduplication | Remove repeated information | Can accidentally remove needed information |
| Extraction | Include relevant portions of documents | Can miss information (false negatives) |
| Truncation | Remove older context | Permanently loses removed context unless preserved elsewhere |
| Compaction | Replace large context with a summary | Important details may be lost during summarization |
| Scratch Pads | Store large information externally for later retrieval | Additional retrieval latency and maintenance |

The overall goal of context management is to maintain a context that is **small, relevant, accurate, and sufficient for the current task**, without discarding information that might be needed later.


# Scratch Pads vs. Memories

**Scratch Pads:**

Scratch pads are usually flat files (JSON, Markdown, etc.) containing raw data that can be accessed by the agent when needed.

- Usually not indexed.
- Not necessarily maintained across sessions.
- Useful for storing large amounts of information temporarily during a task.
- Can store full documents and provide pointers (document IDs, descriptions, etc.) for later retrieval.

**Memories:**

An alternative is storing persistent memories in a vector database.

- Persistent across different sessions.
- Can be accessed by different agents.
- Supports semantic search to retrieve relevant memories.
- Stores curated information rather than necessarily keeping all previous interactions.

However, not every piece of information should be stored in memory. We should only store information that is likely to be useful in future tasks.

---

## Memory Architecture

A typical memory system can have three data sources:

**1. AGENTS.md:**

A file containing important instructions, rules, and information that should be available in every session.

- Loaded automatically at the beginning of each session using a hook.
- Always included in the context.
- Should be short and simple because it consumes context in every session.
- Usually maintained manually by the user or development team.

**2. Vector Database:**

Contains curated memories from previous sessions.

- Persistent across sessions.
- Not loaded entirely into context.
- The agent searches for relevant memories when needed.
- Contains both memory data and metadata.

**3. Message History:**

Contains previous conversations and messages, even if they were not converted into memories.

It can be searched using lexical search (e.g., grep) when the agent needs information that was not considered reusable enough to store in memory.

For example, a temporary instruction might not deserve a persistent memory, but it could still be useful to retrieve it from the message history.

**General Workflow:**

1. The agent checks AGENTS.md, which is automatically loaded at the start of the session.
2. It checks whether an available tool can retrieve the required information.
3. Before taking an action, it searches the memory database if the task involves people, projects, or previous decisions.
4. If necessary, it searches the message history or asks the user instead of making assumptions.

The agent can also search memories again during execution if it encounters repeated errors, confusing behavior, or realizes that previous context might be relevant.

---

## Memory Structure and Metadata

Memories should contain structured data and metadata.

**Memory Data:**

The actual information stored in the memory. It should be self-contained and understandable without the original conversation.

Markdown formatting can help organize information into sections such as:
- Preferences.
- Reusable knowledge.
- Rules.
- Common failures.
- Decisions and results.
- Exact references.

**Memory Metadata:**

Metadata helps filter and rerank retrieved memories.

Some useful fields:

| Metadata | Purpose |
|---|---|
| `time_created` | When the memory was created. |
| `last_accessed` | When it was last retrieved. |
| `access_count` | How many times it has been retrieved. |
| `source` | Where the information came from. |
| `type` | Whether it represents a fact, rule, or artifact. |
| `effective_date` | When a particular rule or instruction becomes effective. |
| `scope` | The context in which the memory applies. |

The `source` field can distinguish between:
- `user_direct`: Explicit information or instructions provided directly by the user.
- `user_indirect`: Preferences or rules inferred from the user's messages.
- `model`: Information inferred from the model's own execution, reasoning, and tool outputs.

Generally, `user_direct` is more reliable than `user_indirect`, which is more reliable than `model`.

The `access_count` field can also help identify useful memories versus memories that are rarely or never retrieved, making it useful for evaluation.

---

## Reading Memories

Memory reading is the process of retrieving relevant memories from the vector database and injecting them into the context.

**When should we read memories?**

Ideally, just before the agent takes an action.

The system prompt can instruct the agent to search memories when a task involves:
- People.
- Projects.
- Previous decisions.
- User preferences.
- Earlier instructions.

For clearly self-contained tasks, memory retrieval might not be necessary.

The agent should generally have two opportunities to retrieve memories:

1. Before its first action (the ideal time).
2. During execution, if it encounters errors or realizes previous context might be relevant.

The retrieved memories are added to the context along with selected metadata, helping the model understand the information and its origin.

**Important:**

Memories can conflict with each other, causing context clash.

For example, one memory might instruct the agent to star emails from a particular person, while another instructs it to archive marketing emails from that person.

Possible solutions:
- Search for additional memories that clarify the situation.
- Search the message history for the original instructions.
- Ask the user when the conflict cannot be resolved reliably.

The agent should not simply guess when important instructions conflict.

---

## Writing Memories

Writing memories is the process of extracting reusable information from the current session and storing it for future sessions.

A recommended approach is to use a hook that writes memories after the session becomes idle, rather than continuously writing them during execution.

This prevents temporary instructions or changing preferences from being prematurely stored.

For example, an instruction that applies only to the current week shouldn't necessarily become a permanent memory.

### The Two Phases of Memory Writing

**Phase 1: Extracting Candidate Memories**

The hook reads the message history, usually processing only the messages added since its last write.

It then extracts or summarizes useful information into candidate memory records.

When deciding what to store, focus particularly on user interventions, such as:
- Repeated requests.
- Corrections to how tasks were performed.
- Stopping an incorrect action.
- Asking for a follow-up the agent should have anticipated.

These are particularly useful because they reveal where the agent's behavior failed to meet the user's expectations.

**Extraction vs. Summarization:**

- Extraction is useful for facts and rules.
- Summarization is useful for artifacts, long results, and complicated decisions.

The resulting memory must make sense on its own without requiring the original conversation.

For example:

Good: "If the sender is Robert, star the email."

Bad: "If he is the sender, star the email."

We also populate the metadata fields, such as `source`, `type`, and `time_created`.

**Phase 2: Comparing with Existing Memories**

We shouldn't immediately add every candidate memory to the vector database because existing memories might already contain the same information or even conflict with it.

Instead:

1. Search the vector database for memories related to the new candidate.
2. Retrieve a subset of potentially related memories.
3. Compare their metadata and content.
4. Decide whether to ADD, UPDATE, or do nothing (NO-OP).

This prevents duplicate, stale, and inconsistent information from accumulating.

### Memory Writing Operations

**1. ADD:**

Create a new memory when the information doesn't already exist.

**2. NO-OP:**

Do nothing when the new memory duplicates existing information without adding anything useful.

This prevents unnecessary duplicate records.

**3. UPDATE:**

Modify an existing memory when the new information adds details, clarifies an instruction, or changes its scope.

UPDATE can be performed in two ways:

- **MERGE:** Add new information to the existing memory without removing the previous information.
- **OVERRIDE:** Replace the existing memory with the updated version.

For example, if the user changes an instruction, the newer instruction can override the older one.

However, OVERRIDE is a lossy operation because the old version is replaced.

**Versioning:**

An alternative to OVERRIDE is keeping both versions of the memory and using metadata to distinguish between them.

Useful metadata includes:
- `effective_date`: When a particular instruction became valid.
- `user`: Which user the memory applies to.
- `scope`: Which context or data source the memory applies to.

This is useful when instructions change over time or when the same agent handles multiple contexts with different rules.

For example, an email assistant might have different rules for work and personal inboxes.

---

## Evaluating Memory

We can reuse evaluation techniques from previous sections to evaluate memory retrieval and writing.

**1. Reading Evaluation:**

Evaluate whether the correct memories are retrieved for a given task.

We can measure:
- Precision: How many retrieved memories are actually relevant?
- Recall: How many of the relevant memories were successfully retrieved?
- Whether the retrieved memories contain conflicting or outdated information.

We should also evaluate whether memories are retrieved at the right time and whether they actually improve the agent's decisions.

**2. Writing Evaluation:**

Evaluate whether the agent correctly extracts and maintains memories.

We can measure:
- Whether useful information was extracted.
- Whether metadata was populated correctly.
- Whether duplicate memories were identified.
- Whether ADD, UPDATE, and NO-OP operations were selected correctly.
- Whether outdated or conflicting memories were handled properly.

Logging every operation is important, including NO-OP operations.

We should capture:
- New candidate memories from Phase 1.
- Relevant existing memories retrieved in Phase 2.
- The resulting operation (ADD, UPDATE, or NO-OP).
- The reason behind the selected operation.

These traces help identify problems in memory writing and improve the system over time.

**3. Ablation Testing:**

We can disable the entire memory component in the harness and compare the agent's performance with and without memory.

This allows us to evaluate whether memory actually improves the agent's behavior and task completion.

We can also compare:
- Performance with memory enabled.
- Performance without memory.
- Performance with different memory retrieval and writing strategies.

The goal is to ensure that memory improves the agent rather than introducing unnecessary complexity or context failure modes.

---

## Summary

- **Scratch Pads:** Temporary storage for raw data, usually in flat files, useful within a task.
- **AGENTS.md:** Short instructions and information automatically loaded at the beginning of every session.
- **Vector Database:** Persistent, searchable storage for reusable memories.
- **Message History:** Previous conversations that can be searched when information wasn't stored as a memory.
- **Reading Memories:** Retrieve relevant memories before taking actions.
- **Writing Memories:** Extract reusable information from previous sessions and maintain the memory database.
- **ADD:** Create a new memory.
- **UPDATE:** Merge or override an existing memory.
- **NO-OP:** Do nothing when the information is already stored.
- **Versioning:** Preserve different versions of memories using metadata.
- **Evaluation:** Measure retrieval quality, writing accuracy, and the actual impact of memory on agent performance.

The goal is to store only reusable information, retrieve it when needed, and keep it accurate and consistent across sessions.
