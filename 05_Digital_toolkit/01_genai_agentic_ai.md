# Digital & AI Essentials — Part 2
## Generative AI, Agentic AI & the AI Ecosystem

> **Core idea:** AI transformation is not just about adopting new technology. It is about how people learn, adapt and work alongside AI. The strongest outcomes come from combining machine capability with human judgment.

---

## 1. Why Generative AI matters

Generative AI (Gen AI) is changing how work is performed across industries:

| Industry | Example of impact |
|---|---|
| Life sciences | Accelerating the discovery of new medicines |
| Manufacturing | Helping machines think and adapt |
| Media and design | Reshaping content creation |
| Finance | Changing how decisions are made |

AI is no longer relevant only to technology specialists. People across roles need to understand how to use it effectively and responsibly.

### Why now?
- The cost of using Gen AI has fallen significantly.
- AI capabilities are increasingly embedded in everyday applications.
- Tools are becoming more accessible, practical and scalable.

The goal is not simply to use AI for efficiency. It is to use it to augment human capability while keeping people involved in important decisions.

### Four mindsets for working with AI

| Mindset | What it means |
|---|---|
| **Curiosity** | Experiment, explore and remain open to new use cases |
| **Responsibility** | Consider the ethical impact of AI in your work |
| **Adaptability** | Respond to rapid change with resilience and flexibility |
| **Human-centred thinking** | Ensure AI enhances rather than replaces human judgment |

**Human-in-the-loop:** People should actively guide, oversee and validate AI systems. Human judgment remains essential, particularly where decisions have consequences.

---

## 2. The evolution of AI

AI has developed through successive waves of progress.

| Period | Development | What it does | Example from the module |
|---|---|---|---|
| 1950s | **Artificial Intelligence** | Broad concept of machines performing tasks that normally require human intelligence | A computer playing checkers and finding optimal moves |
| 1970s | **Machine Learning (ML)** | Learns patterns from data to make predictions or support decisions | Recommending movies from user ratings |
| 2000s | **Deep Learning** | Uses multi-layer neural networks to learn complex patterns | Face recognition to unlock a phone |
| 2020s | **Generative AI** | Creates new content based on learned patterns | Generating images, videos or music from prompts |
| 2020s | **Agentic AI** | Takes actions toward a goal by planning and using tools | Resolving a customer issue, including checking an order and issuing a refund |

### How the stages differ

- **AI** is the broad field: machines performing tasks associated with human intelligence.
- **Machine Learning** learns patterns from data and uses them to predict or decide.
- **Deep Learning** is a type of ML that uses layered neural networks to recognize complex patterns.
- **Generative AI** uses learned patterns to create new content.
- **Agentic AI** moves beyond generating a response and takes steps to achieve a goal.

---

## 3. Traditional AI vs Generative AI

| Traditional AI | Generative AI |
|---|---|
| Analyses data and recognizes patterns | Generates new content |
| Makes predictions or decisions based on rules or past examples | Creates outputs based on patterns learned during training |
| Examples: spam classification, product recommendations, fraud detection | Examples: text, reports, images, audio, code and videos |

**Simple distinction:** Traditional AI primarily analyses or predicts; Gen AI creates.

---

## 4. Generative AI vs Agentic AI

Gen AI and Agentic AI are related, but they are not the same.

### Generative AI — “Tell or show me”
- Performs individual tasks, such as drafting an email or summarizing a report.
- Is geared towards content creation.
- Typically needs human guidance and interaction for multi-step work.

### Agentic AI — “Do it for me”
- Works towards a goal rather than only answering a prompt.
- Can reason about and choose subsequent steps.
- Can plan, make decisions and execute actions.
- Can use tools to process information.
- Can use information from previous tasks to guide future actions.
- Can adapt to its environment.

| Scenario | Gen AI | Agentic AI |
|---|---|---|
| Travel | Creates an itinerary or suggests flights | Coordinates flights, hotels, activities and reminders |
| Customer support | Drafts a response to a customer | Checks an order, processes an eligible refund and sends confirmation |
| Marketing | Drafts a social media post | Coordinates research, drafting, review and follow-up |

### Multi-agent workflows

An Agentic AI system may use multiple specialized agents, coordinated by a supervisor agent.

**Example: daily industry newsletter**

1. **Research agent** — scans reports and articles and identifies relevant trends.
2. **Review agent** — selects the most relevant insights.
3. **Content agent** — converts selected insights into a short email for the target audience.
4. **Supervisor agent** — checks the result and either approves it or sends it back for further work.

Another example from the module is an automated social media update:

- **Research agent:** finds trending industry news and summarizes 3–5 key items.
- **Content agent:** drafts posts for different platforms and adjusts the tone.
- **Review agent:** checks grammar, tone and brand voice, and flags risky or unverified claims.

A human may still review the final output. The module emphasizes that successful Agentic AI depends on people who understand the process, define the business rationale and make judgments that machines cannot.

**Key distinction:** Gen AI helps with a task; Agentic AI can coordinate and execute a workflow.

---

## 5. How Generative AI works

### Large Language Models (LLMs)

Many Gen AI tools, such as chatbots and writing assistants, are powered by Large Language Models.

An LLM:
- Is trained on very large amounts of text from sources such as books and websites.
- Learns patterns in language.
- Predicts which words are likely to come next.
- Uses those predictions to generate a response that is relevant and natural-sounding.

In simple terms, when you ask a question, the model generates a best-guess response based on patterns learned during training. It is not simply retrieving a fixed answer from a database.

### Predictive, not deterministic

Gen AI is **predictive rather than deterministic**.

- The same prompt can produce different outputs on different attempts.
- The model predicts likely next words rather than following a fixed calculation.
- This variability supports flexibility and creativity.

A deterministic system, such as a calculator, produces the same result for the same input: 2 + 2 = 4.

### What this means when using Gen AI

- Do not rely on it blindly for precise information; verify important facts and sources.
- A different answer to the same prompt is not necessarily a malfunction.
- Compare outputs and apply your own judgment to decide what is suitable for your context.

---

## 6. The Gen AI ecosystem

A Gen AI application may look simple to the user, but it depends on several layers of technology and services.

| Layer | Role |
|---|---|
| **Models and research** | LLMs trained on large datasets; these act as the “brains” behind AI tools. Models may be open source or accessed through paid APIs. |
| **Data, AI platforms and tooling** | Tools for organizing data, fine-tuning models and monitoring performance after deployment. |
| **Computing services and infrastructure** | Cloud services and databases that store and process information. |
| **Hardware and power** | Chips, physical machines, data centres, cooling and electricity needed to run AI models. |
| **AI-enabled applications** | Products built using AI for general productivity, specific industries or new use cases. |
| **AI development tools** | Tools that help users build software and digital solutions by describing what they want, generating code and fixing problems. |
| **Service providers** | Consulting firms and specialists that help organizations design, customize and deploy AI solutions. |

**Important:** The tools and providers mentioned in the course are illustrative examples, not endorsements or verification of their security, effectiveness or compliance. Organizations should perform their own due diligence before selecting tools.

---

## 7. Applying the ideas to engineering and simulation

*Illustrative applications based on the concepts in the module — these are examples, not specific use cases stated in the source.*

| Work area | Possible Gen AI application | Possible Agentic AI workflow |
|---|---|---|
| Simulation reporting | Summarize solver results and draft a report | Collect results, prepare comparisons, draft the report and route it for review |
| Model documentation | Generate an initial description of model components and assumptions | Gather model metadata, create documentation and flag missing information |
| Test-data analysis | Explain trends in measurement data or help draft analysis notes | Run a defined analysis sequence, compile plots and prepare a review package |
| Knowledge management | Summarize technical procedures and project notes | Search approved knowledge sources, assemble relevant guidance and route uncertain cases to an engineer |

The human role remains important: define the engineering question, validate assumptions, check results and approve decisions.

---

## 8. Practical checklist for responsible AI use

Before using an AI tool, ask:

- [ ] What problem am I trying to solve?
- [ ] Is Gen AI suitable for this task, or does it require a more deterministic method?
- [ ] Have I provided clear context and instructions?
- [ ] Are the output and any factual claims verified?
- [ ] Could the result create ethical, confidentiality or business risks?
- [ ] Is a human reviewing and validating the outcome?
- [ ] If using an agentic workflow, are the actions, tools and approval points clear?

---

## 9. One-minute summary

- **Gen AI** creates new content such as text, images, audio, code and reports.
- **Agentic AI** goes further by planning and taking actions to achieve a goal.
- AI evolved from broad artificial intelligence concepts through ML and deep learning to Gen AI and Agentic AI.
- LLMs generate language by predicting likely next words from patterns learned during training.
- Gen AI is predictive, not deterministic, so the same prompt may produce different outputs.
- AI depends on an ecosystem of models, platforms, infrastructure, hardware, applications and service providers.
- Effective AI adoption requires curiosity, responsibility, adaptability and human-centred thinking.
- The aim is to augment human judgment, not remove human accountability.

> **Remember:** Use Gen AI to create and accelerate. Use Agentic AI to coordinate and act. Keep people responsible for the purpose, oversight and final judgment.
