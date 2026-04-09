TOPICS COVERED

Langgraph Execution Model Steps

1. LLM Workflows - Workflow that uses LLM in therir execution
  
TYPES

1. Prompt Chaining
2. Parallel Workflow

3. Conditional Workflow
   - **Intuition**: Based on a specific condition or the output of a node, the graph decides which node to visit next (logic similar to `if-else` or `switch`).
   - **Implemented by using**: `add_conditional_edges`

   **Quick Example:**
   ```python
   # 1. Define the routing logic
   def router(state):
       return "path_a" if state["input"] == "valid" else "path_b"

   # 2. Add conditional edges to the graph
   workflow.add_conditional_edges(
       "start_node",
       router,
   )
   ```
