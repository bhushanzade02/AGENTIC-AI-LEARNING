# What is Agentic AI?

## 1. Introduction

**Agentic AI** refers to AI systems that can independently work toward achieving a given goal with minimal human guidance.

Unlike traditional reactive chatbots, Agentic AI systems can plan actions, make decisions, execute tasks, adapt to changing situations, and request human assistance when necessary.

Understanding its characteristics and core components provides the foundation for building Agentic AI applications.

## 2. Topics Covered

1. Definition of Agentic AI
2. Generative AI vs. Agentic AI
3. Real-world Example: AI HR Recruiter
4. Six Key Characteristics of Agentic AI
5. Five Core Components of Agentic AI
6. Autonomy Control and Planning-Execution Cycle

## 3. Detailed Notes

### 3.1 What is Agentic AI?

**Agentic AI** is a type of AI system that accepts a task or goal from a user and works toward completing it independently with minimal human guidance.

It can:
- Plan actions to achieve a goal.
- Execute multiple steps independently.
- Adapt to changing conditions.
- Make decisions during execution.
- Request human assistance only when necessary.

#### Generative AI vs. Agentic AI

| Generative AI | Agentic AI |
|---|---|
| Reactive in nature. | Proactive and autonomous. |
| Responds to specific user prompts. | Accepts high-level goals. |
| Does not take independent initiatives. | Takes initiative to achieve objectives. |
| Focuses on generating responses. | Focuses on decision-making and execution. |

### 3.2 Example: AI HR Recruiter

Consider an HR recruiter who wants to hire a **Backend Engineer** with 2–4 years of experience for a remote position.

An Agentic AI system can manage the recruitment process through the following stages:

#### 1. Goal Setup

The user provides a high-level goal:

"Hire a backend engineer with 2–4 years of experience for a remote position."

#### 2. Planning

The AI analyzes the goal and develops a step-by-step plan:

- Drafting a job description.
- Posting the job on recruitment platforms.
- Monitoring applications.
- Screening candidates.
- Scheduling interviews.
- Sending offer letters.

#### 3. Execution

The agent autonomously executes the planned steps using external tools such as:

- APIs for job portals.
- Resume parsing tools.
- Calendar management tools.

#### 4. Adaptability

If the number of applications is low, the agent can proactively suggest changes to improve recruitment results.

Examples:
- Modifying the job description from Backend Engineer to Full Stack Engineer.
- Running paid advertisements to attract more candidates.

### 3.3 Key Characteristics of Agentic AI

Agentic AI has six essential characteristics.

#### 1. Autonomy

**Autonomy** is the ability to make decisions and take actions independently without requiring step-by-step human instructions.

It involves:

- **Execution autonomy:** Performing tasks independently.
- **Decision-making autonomy:** Making decisions during task execution.
- **Tool usage autonomy:** Using available tools independently.

#### 2. Goal Oriented

Agentic AI operates with a persistent objective.

- The goal acts as a **compass** for all actions.
- Every decision and action is directed toward achieving the defined objective.

#### 3. Planning

**Planning** is the ability to break a high-level goal into a structured sequence of smaller sub-goals.

It involves:

1. Generating multiple candidate plans.
2. Evaluating the available plans based on:
   - Efficiency.
   - Tool availability.
   - Cost.
3. Selecting the best plan to achieve the goal.

#### 4. Reasoning

**Reasoning** is a cognitive process used during both planning and execution.

During planning, reasoning helps with:
- Goal decomposition.
- Tool selection.

During execution, reasoning helps with:
- Decision-making.
- Error handling.
- Determining when human involvement is necessary.

#### 5. Adaptability

**Adaptability** is the ability to modify plans or strategies in response to unexpected conditions while remaining aligned with the original goal.

Examples of unexpected conditions include:

- Tool failure.
- External feedback.
- Changes in the goal.

The agent adjusts its strategy based on these conditions.

#### 6. Context Awareness

**Context Awareness** is the ability to understand and utilize relevant information through memory.

This information may include:

- Past interactions.
- User preferences.
- Environment state.

Memory helps the agent maintain context and make relevant decisions.

### 3.4 Core Components of Agentic AI

An Agentic AI system consists of five core components.

#### 1. Brain

- Typically an **LLM (Large Language Model)**.
- Acts as the intelligence behind the agent.
- Handles:
  - Goal interpretation.
  - Planning.
  - Reasoning.
  - Communication.

#### 2. Orchestrator

- Acts as the **manager of the workflow**.
- Example: LangGraph.
- Controls how different tasks are executed and coordinated.

Responsibilities include:

- Task sequencing.
- Conditional routing.
- Retries.
- Loops.

#### 3. Tools

Tools connect the AI agent to the external world and enable it to perform actions.

Examples include:

- API calls.
- Email.
- Knowledge bases for RAG.

#### 4. Memory

Memory manages the state and stored information of the AI agent.

It consists of two types:

**Short-term Memory**

- Stores current session details.
- Tracks information relevant to the ongoing interaction.

**Long-term Memory**

- Maintains information from past interactions.
- Stores user preferences.
- Stores hard constraints and policies.
- Helps maintain high-level goals.

#### 5. Supervisor

The supervisor implements **Human-in-the-Loop (HITL)** mechanisms.

Its responsibilities include:

- Managing approvals.
- Enforcing guardrails.
- Handling escalations for edge cases.

It ensures that human oversight is available when required.

## 4. Important Points

### 4.1 Autonomy Control

Complete autonomy can be risky in certain situations.

Examples:
- Making unauthorized salary offers.
- Conducting biased candidate screening.

To control these risks, the system requires:

- **Human-in-the-Loop:** Human involvement for important decisions and approvals.
- **Guardrails:** Mechanisms to control the agent's actions.
- **Policies:** Defined rules and constraints that guide execution.

### 4.2 Planning-Execution Cycle

Agentic AI follows a continuous planning and execution cycle.

- The agent creates a plan to achieve the goal.
- It executes the planned steps.
- If a step fails, the agent may return to the planning stage.
- It revises its strategy and continues execution.

This allows the agent to handle failures and adapt its approach while working toward the original goal.

### 4.3 Memory Types

| Memory Type | Purpose |
|---|---|
| **Short-term Memory** | Tracks details and information from the current session. |
| **Long-term Memory** | Maintains past interactions, high-level goals, user preferences, and constraints. |

## 5. Quick Revision

### Definition

Agentic AI is an AI system that works toward achieving goals autonomously with minimal human assistance.

### Six Characteristics

| No. | Characteristic | Description |
|---|---|---|
| 1 | Autonomy | Makes decisions and performs actions independently. |
| 2 | Goal Oriented | Works toward a persistent objective. |
| 3 | Planning | Breaks goals into structured sub-goals. |
| 4 | Reasoning | Supports planning, decision-making, and error handling. |
| 5 | Adaptability | Modifies strategies when conditions change. |
| 6 | Context Awareness | Uses memory to understand relevant information. |

### Five Core Components

| No. | Component | Responsibility |
|---|---|---|
| 1 | Brain (LLM) | Goal interpretation, planning, reasoning, and communication. |
| 2 | Orchestrator | Manages workflow execution and coordination. |
| 3 | Tools | Enables interaction with external systems. |
| 4 | Memory | Maintains current and historical information. |
| 5 | Supervisor | Handles human approvals, guardrails, and escalations. |

## 6. Key Takeaways

1. Agentic AI differs from Generative AI because it focuses on achieving goals rather than simply responding to prompts.
2. Agentic AI is not just about LLMs; it also requires workflow orchestration to enable autonomous execution.
3. The six essential characteristics are Autonomy, Goal Orientation, Planning, Reasoning, Adaptability, and Context Awareness.
4. The five core building blocks are Brain, Orchestrator, Tools, Memory, and Supervisor.
5. Human oversight, guardrails, and policies are essential for controlling autonomy and managing risks.
6. The planning-execution cycle allows an agent to revise its strategy when a step fails and continue working toward its goal.