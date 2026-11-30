# Generative AI vs Agentic AI

## 1. Introduction

This document covers the concepts of **Generative AI** and **Agentic AI**, explaining their differences and the evolution of AI systems.

The concepts are explained through a real-world HR recruitment scenario to understand how AI systems progress from basic chatbots to autonomous AI agents.

## 2. Topics Covered

1. What is Generative AI?
2. Generative AI vs. Traditional AI
3. Applications of Generative AI
4. HR Recruitment Evolution:
   - Basic LLM
   - RAG-based Chatbot
   - Tool-augmented Chatbot
   - Agentic AI
5. Key Differences Between Generative AI and Agentic AI

## 3. Detailed Notes

### 3.1 What is Generative AI?

**Generative AI** is a class of AI models that create new content, including:

- Text
- Images
- Audio
- Code
- Video

The generated content resembles human-created data.

It represents a branch of Artificial Intelligence focused on generating new samples across different modalities.

### 3.2 Generative AI vs. Traditional AI

**Traditional AI**

- Focuses on identifying patterns or relationships between input and output data.
- Performs tasks such as:
  - **Classification:** Example: Spam detection.
  - **Regression:** Example: Predicting stock prices.

**Generative AI**

- Focuses on learning the **distribution of data**.
- Uses the learned distribution to create new and original samples that follow the same distribution.

### 3.3 Applications of Generative AI

| Application Area | Use Cases |
|---|---|
| **Creative and Business Writing** | Drafting blogs, emails, and summarizing documents. |
| **Software Development** | Auto-completion, code generation, and debugging. |
| **Customer Support** | Automated chatbots that support millions of users. |
| **Education** | Personalized learning, clarifying doubts, and creating study curricula. |
| **Designing** | Generating images, thumbnails, infographics, and video clips. |

### 3.4 HR Recruitment Evolution Scenario

The HR recruitment scenario explains the evolution from a basic LLM-based chatbot to a fully functional Agentic AI system.

#### 1. Basic LLM

**How it works:**

- Uses a simple chat interface powered by an LLM.
- Works in a purely **reactive** manner.
- The human must provide all instructions.

**Problems:**

- **No memory:** Cannot retain context or maintain context awareness.
- **Generic advice:** Provides general recommendations rather than company-specific information.
- **Cannot perform actions:** Cannot independently send emails or post job descriptions.

#### 2. RAG-based Chatbot

**How it works:**

- Uses **Retrieval Augmented Generation (RAG)** to connect the LLM with the company's internal knowledge base.
- The knowledge base may contain:
  - Previous job descriptions.
  - Salary bands.
  - Interview questions.

**Improvements:**

- Provides more specific and company-tailored advice.
- Uses internal company information to generate relevant responses.

**Problems:**

- Still reactive and requires human prompting.
- Has no memory.
- Cannot independently perform actions.

#### 3. Tool-augmented Chatbot

**How it works:**

- Integrates the chatbot with external tools through APIs.
- Examples of integrations include:
  - LinkedIn API.
  - Calendar.
  - Email API.
  - HR management software.

**Improvements:**

The chatbot can now perform actions such as:

- Posting job descriptions.
- Sending emails.
- Triggering onboarding processes.

**Problems:**

- Still reactive and requires human prompting for every step.
- Does not have true memory.
- Lacks adaptability.

#### 4. Agentic AI

**How it works:**

- The agent receives a **high-level goal** instead of instructions for every individual step.
- It possesses the following capabilities:
  - **Planning**
  - **Reasoning**
  - **Memory**
  - **Adaptability**

**Improvements:**

- **Proactive behavior:** Monitors progress without requiring constant human instructions.
- **Progress monitoring:** Identifies situations such as a low number of job applications.
- **Strategy adaptation:** Can suggest changes, such as broadening the Job Description (JD) to attract more applicants.
- **Autonomous execution:** Handles execution with minimal human oversight, requiring approval where necessary.

## 4. Important Points

- **Generative AI is about content creation, whereas Agentic AI is about goal achievement.**
- Agentic AI uses Generative AI (LLMs) as a building block for reasoning and planning.
- The evolution of AI systems involves moving:
  - From **reactive to proactive** behavior.
  - From being an **assistant to an autonomous operator**.
- RAG improves access to company-specific knowledge but does not independently provide memory or autonomous action.
- Tool-augmented systems can perform actions using external APIs but still depend on human prompting.
- Agentic AI combines planning, reasoning, memory, and adaptability to achieve high-level goals.

## 5. Quick Revision

### Generative AI vs. Agentic AI

| Feature | Generative AI | Agentic AI |
|---|---|---|
| **Goal** | Generate content | Achieve a goal |
| **Initiative** | Reactive | Proactive / Autonomous |
| **Structure** | Content-focused | Planning / Action-focused |
| **Scope** | Capability | Behavior |

### Evolution of AI Systems

| Stage | System | Main Capability | Limitation |
|---|---|---|---|
| 1 | Basic LLM | Generates responses through a chat interface. | No memory or action capabilities. |
| 2 | RAG-based | Uses internal knowledge to provide company-specific responses. | Still reactive and cannot perform actions. |
| 3 | Tool-augmented | Uses external APIs to perform actions. | Requires human prompting and lacks adaptability. |
| 4 | Agentic AI | Uses planning, reasoning, memory, and adaptability to achieve goals. | Requires minimal human oversight and approval. |

## 6. Key Takeaways

1. Understand the fundamental difference between **content generation** and **goal-oriented reasoning**.
2. Agentic AI is a broader system that integrates tools, memory, and planning.
3. The evolution of AI systems follows this progression:
   - Basic LLMs
   - RAG-based systems
   - Tool-augmented systems
   - Fully functional AI Agents
4. Agentic AI moves beyond simply responding to user instructions. It can monitor progress, adapt strategies, and execute actions to achieve a given goal.