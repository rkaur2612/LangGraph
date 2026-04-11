LangGraph Concepts

## Langgraph Execution Model Steps

1. LLM Workflows - Workflow that uses LLM in therir execution
  
TYPES

1. Prompt Chaining
2. Parallel Workflow
   ```mermaid
   graph LR
     A[Start] --> B[Node A]
     A --> C[Node B]
     B --> D[Final Node]
     C --> D
   ```

3. Conditional Workflow
   - **Intuition**: Based on a specific condition or the output of a node, the graph decides which node to visit next (logic similar to `if-else` or `switch`).
   - **Implemented by using**: `add_conditional_edges`

   **Visual Representation:**
   ```mermaid
   graph TD
     A[Node 1] --> B{Router}
     B -- Condition A --> C[Node 2]
     B -- Condition B --> D[Node 3]
   ```

   **Quick Example:**
   ```python
   # 1. Define the routing logic
   def router(state):
       return "path_a" if state["input"] == "valid" else "path_b"

   # 2. Add conditional edges to the graph
        # if router(python function) returns path_a return go to process node
        # if router(python function) returns path_a return go to error node
   workflow.add_conditional_edges(
       "start_node",
       router,
       {"path_a": "process_node", "path_b": "error_node"}
   )
   ```

4. Iterative Workflow
   - **Intuition**: A loop where the output of a node is refined multiple times until it meets a specific quality threshold or condition (e.g., Generate -> Critique -> Refine).
   - **Common Use Case**: Code generation, content writing, or multi-step reasoning.

   **Visual Representation:**
   ```mermaid
   graph TD
     A[Generate] --> B[Evaluate]
     B -- "Needs Fix" --> C[Optimize/Refine]
     C --> A
     B -- "Approved" --> D[End]
   ```


## Persistence in LangGraph

**Persistence** is the ability of a graph to save its state (snapshots) at every step of execution. It allows a workflow to "remember" its progress, making it possible to pause, resume, or recover from failures.

### Core Concepts
- **Checkpointer**: Think of this as the **"Save Button"**. It is a database (like SQLite or Postgres) that automatically captures a snapshot of the graph's state after every node execution.
- **Threads**: Think of these as **"Save Slots"**. A thread is a unique ID used to separate different conversations or tasks. By providing a `thread_id`, you tell LangGraph which specific state history to load.

### Benefits
1. **Short-term Memory**: Easily maintain chat history across multiple turns without manually passing messages back and forth.
2. **Human-in-the-loop**: Pause the graph to wait for human approval or input before continuing to the next node.
3. **Time Travel**: Rewind the graph to a previous state, modify the input, and re-run from that point (useful for debugging or "undo" features).
4. **Fault Tolerance**: If the server crashes or an API call fails, the graph can resume from the last successful checkpoint instead of starting from scratch.

**Quick Implementation:**
```python
from langgraph.checkpoint.memory import MemorySaver

memory = MemorySaver() # The checkpointer
config = {"configurable": {"thread_id": "1"}} # The thread

graph = workflow.compile(checkpointer=memory)
graph.invoke(input_data, config)
```
