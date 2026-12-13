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
