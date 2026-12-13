# Loop-engineering-with-LangChain---Notes
My notes on Loop engineering course on deeplearning.ai


# Loop Engineering

## The Four Layers of Agent Engineering

There are four layers in agent engineering:

1. **Prompt Engineering:** Optimizing the instructions or prompts given to the agent.

2. **Context Engineering:** Making sure the model gets the right information, in the right format, at the right time (e.g., memory management, skills, retrieval).

3. **Harness Engineering:** Shaping the system surrounding the model and defining the environment in which it operates (e.g., workflows, filesystem, code execution, tools, permissions, and guardrails).

4. **Loop Engineering:** Shaping how the system repeatedly acts, evaluates its results, and improves over time. It focuses on designing the feedback and control loops surrounding the agent.

## The Four Main Loops in Agents

There are four main loops in agent systems:

1. **Agent Loop:** Executes the actual task through a repeated observe → reason/decide → act cycle. The agent observes its environment, decides what to do, and calls tools when necessary. This continues until the task is completed or a stopping condition is reached.

2. **Verification Loop:** Evaluates the output of the agent loop and checks whether the task is completed and the result meets the required criteria. If verification fails, it can provide feedback and prompt the agent loop to try again. It should have bounded retries and clear termination conditions.

3. **Event-Driven Loop:** Determines when an agent should run by triggering the agent loop in response to external events, such as receiving a Slack message or creating a GitHub issue. It can also incorporate approval gates before executing certain actions.

4. **Hill-Climbing (Self-Improvement) Loop:** Analyzes execution traces and evaluation results to identify areas for improvement, such as tool calls, system prompts, skills, and workflows. It proposes changes to the agent system, which should be evaluated before deployment to ensure they actually improve performance without introducing regressions.

## Human-in-the-Loop

Human-in-the-loop mechanisms can exist in any of these loops:

- **Agent Loop:** Human approval may be required before executing a particular action or calling a sensitive tool.
- **Verification Loop:** A human may be required to review and verify the agent's output before considering the task complete.
- **Event-Driven Loop:** Human approval may be required before triggering or authorizing an action, such as merging a pull request or sending a Slack notification.
- **Hill-Climbing Loop:** A human may review and approve proposed improvements to the agent system before they are implemented.


# LangChain Agents and Middleware

LangChain provides a simple ReAct agent that calls tools in a loop until the task is completed.

The agent can have **middleware**, which is code inserted at specific points in its lifecycle, such as before/after model calls, before/after tool calls, or around agent execution.

## Middleware Capabilities

Middleware can provide several capabilities:

1. **Execution Environment:** Provides the agent with a workspace to interact with, including:
   - Filesystem: Allows the agent to read, write, edit, and organize files.
   - Code Interpreter: Allows the agent to execute code.
   - Tools: Allows the agent to interact with external systems.

2. **Delegation:** Allows the agent to plan tasks and delegate subtasks to subagents.

3. **Context Management:** Manages the context window and information available to the agent:
   - Compaction: Summarizes conversation history to reduce context usage.
   - Truncation: Removes unnecessary information from the context.
   - Memory: Stores and retrieves information across interactions.
   - Skills: Loads reusable instructions and domain knowledge when needed.
   - Prompt Caching: Reuses previously processed prompt content across model calls to reduce latency and input-token costs.

4. **Steering:** Controls agent behavior through:
   - Human-in-the-loop: Requires human approval before certain actions.
   - Rubrics: Provides criteria for evaluating the agent's output.

## Filesystem in Agents

Having a filesystem means the agent has tools that allow it to decide which files to read, create, edit, or search.

This is different from custom tools that internally read or write files chosen by the developer. In that case, the model only interacts with the predefined tool and doesn't directly control file operations.

A filesystem gives the agent its own workspace, which it can use to store intermediate results, plans, and information across execution steps.

## Deep Agents vs. Simple Agents

Deep Agents build on the same basic agent loop but provide a more complete, preconfigured harness.

They include capabilities such as:
- Filesystem access.
- Instructions loaded from files (skills).
- Planning and task decomposition.
- Subagent delegation.
- Context management.

A simple agent can also have these capabilities by adding the appropriate middleware.

Deep Agents also provide execution traces that can be accessed through LangSmith.


## Event-Driven Loop

An event-driven loop is a separate process or service that listens for external events and triggers an agent when specific conditions are met.

For example, when a user sends a Slack message:
1. Slack sends an event to your application through a webhook or event subscription.
2. An event listener receives the event and determines whether an agent should be triggered.
3. The agent loop executes the task, potentially using Slack tools to interact with the platform.
4. The result can be sent back to Slack.

The event listener can run locally, on a cloud server, or in a background worker. The agent itself doesn't necessarily run inside the external system (e.g., Slack, GitHub, or Confluence).
