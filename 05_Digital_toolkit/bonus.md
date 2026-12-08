# Bonus Notes — Gen AI, Agentic AI & Emerging Technology Trends

> **Purpose:** At-a-glance reference notes based on the latest uploaded file, `new 9.txt`. The source combines the course wrap-up with selected McKinsey explainers and technology-trend research.  
> **Reading key:** Sections marked **Source notes** summarize the uploaded material. **Additional insight** adds a practical interpretation or external reference.

---

## 1. Gen AI learning journey: keep building beyond the course

### Core message
Gen AI capability is not a one-time qualification. The technology evolves quickly, so staying relevant requires continuous experimentation, applied learning, and collaboration across technical and non-technical roles.

### What to do next

| Action | What it looks like |
|---|---|
| Experiment with diverse tools | Explore tools according to the task: NotebookLM for interactive audio summaries of documents; Runway for AI video generation/editing; Zapier AI Agents for workflow automation. |
| Build a personal Gen AI playbook | Maintain a reusable record of effective use cases, prompts, workflows, and lessons learned. |
| Build existing knowledge | Take further courses; follow researchers and practitioners; listen to podcasts and track developments relevant to your sector. |
| Apply learning in daily work | Turn experimentation into repeatable, useful workflows rather than collecting tools without a clear purpose. |
| Collaborate across disciplines | Technical and non-technical colleagues need to work together to translate AI capability into business impact. |

**Important caution:** Tools listed in the course are illustrative examples, not endorsements or guarantees of security, effectiveness, or compliance. Conduct due diligence before adopting a tool.

### The course’s overall learning outcomes
- Identify digital advancements and understand how they affect people and organizations.
- Recognize Gen AI use cases and real-world applications with potential impact.
- Build a personal digital toolkit based on skills and knowledge worth developing.
- Bring together learning on data, technology, and new ways of working in a practical development plan.

### Human capabilities remain central
Technology creates potential; people determine how that potential is used. The course emphasizes:
- Problem-solving
- Empathy
- Connecting ideas and people
- Curiosity and a growth mindset
- Imagination and adaptability

**Key takeaway:** Digital transformation is not simply technology adoption. It is the combination of technology, human judgment, skills, and changed ways of working.

---

## 2. Agentic AI: six lessons for realizing business value

**Source:** McKinsey, *One year of agentic AI: Six lessons from the people doing the work* (12 September 2025).

### What is agentic AI?
Agentic AI refers to AI systems that can plan and execute multistep workflows with limited human direction. They can reason, interact with enterprise systems, coordinate with other agents, and adapt actions as context changes.

### Six implementation lessons

#### 1. Focus on the workflow, not the agent
- Business value comes from redesigning the end-to-end workflow—not from building an impressive standalone agent.
- Map the process, identify user pain points, and determine where people, rules, analytics, Gen AI, and agents each add value.
- Use feedback loops (such as user edits and corrections) to improve prompts, knowledge bases, and agent behavior over time.
- In complex workflows, agents can orchestrate tools and integrate outputs from different systems.

#### 2. Agents are not always the answer
Choose technology based on the work to be done—not because agents are fashionable.

| Task / workflow characteristics | Likely fit |
|---|---|
| Low variance + high standardization + predictable rules | Rules-based automation or conventional software may be simpler and more reliable. |
| Predictive task with structured historical data | Predictive analytics / machine learning. |
| A bounded language task with clear instructions | LLM prompting or a Gen AI assistant. |
| High variance + low standardization + multiple information-gathering and reasoning steps | Agentic AI may be useful. |

- Assess process standardization, task variability, required judgment, and the level of autonomy needed.
- Avoid a binary “agent versus no agent” mindset.
- The best solution may combine several approaches.

#### 3. Prevent “AI slop”: evaluate quality and build trust
- A system that looks impressive in a demo can still frustrate users in real work.
- Poor outputs reduce trust and adoption; quality failures can erase productivity gains.
- Treat agent development like onboarding a new employee:
  - Define a clear job description and boundaries.
  - Provide domain knowledge and examples.
  - Give continual feedback.
  - Test against expected and unacceptable outputs.
- Convert expert knowledge and standard operating procedures into detailed evaluation criteria (“evals”).
- Keep domain experts involved after deployment; avoid “launch and leave.”
- Compare agent recommendations with human judgment, investigate gaps, refine criteria, and retest.
- Ask follow-up “why” questions when an agent's reasoning or analysis is too generic.

#### 4. Track and verify every step
- Measuring only the final outcome makes it difficult to diagnose failures.
- Build observability, monitoring, and evaluation into each workflow step.
- Track inputs, intermediate outputs, decisions, handoffs, and final results.
- When accuracy drops, trace the failure to its source: data quality, formatting, parsing, prompt logic, or downstream dependencies.
- Use findings to correct upstream data collection and system logic.

#### 5. Reuse is often the best use case
- Creating a separate agent for every task can create duplication and unnecessary cost.
- Identify recurring actions shared across workflows (e.g., ingesting, extracting, searching, and analyzing).
- Build reusable agents, components, prompts, code, patterns, and training assets.
- Make validated capabilities easy for teams to discover and reuse through shared platforms or repositories.
- Reuse balances speed today with flexibility for future needs.

#### 6. Humans remain essential; roles evolve
- Agentic AI changes how work is divided; it does not remove the need for people.
- Humans remain important for goals, judgment, domain expertise, exception handling, accountability, and oversight.
- Teams need to redesign roles and skills around human-agent collaboration.
- The value comes from combining people, agents, and conventional tools effectively.

### Practical implementation sequence

`Map workflow → identify pain points → select the right technology → define human/agent responsibilities → build evaluations → deploy with monitoring → learn from feedback → reuse proven components`

**Main lesson:** Optimize the business process and the human-machine system—not the number of agents deployed.

---

## 3. Prompt engineering

### Definition
Prompt engineering is the practice of designing inputs for AI tools to produce more useful and appropriate outputs.

### Why it matters
- Prompts are the instructions and context provided to a model.
- Specific, clear instructions generally produce more useful results than vague requests.
- The same model can produce very different outputs depending on how the task is framed.
- Prompting is iterative: refine instructions based on the quality of the result.

### What makes a prompt effective?
- **Task:** State exactly what the model should do.
- **Context:** Supply the background and source material it needs.
- **Specificity:** Define the scope, audience, purpose, and level of detail.
- **Output requirements:** Specify format, structure, length, and tone.
- **Evidence:** Ask for references, quotations, or traceable source details where relevant.
- **Iteration:** Review the output, identify gaps, and refine the prompt.
- **Verification:** Check important claims; models can hallucinate or present false information confidently.

### Examples of specificity
A broad instruction such as “summarize this report” leaves many choices to the model. A more useful prompt can specify:
- The report and the intended audience.
- The main question to answer.
- The number and type of recommendations required.
- Specific statistics or evidence to extract.
- The output structure.

### Organizational adoption
Organizations can:
- Use off-the-shelf foundation models.
- Customize existing models using their own data.
- Integrate Gen AI into existing enterprise applications through APIs.
- Build internal assistants that search and synthesize organizational knowledge.

**Important:** Better prompts improve the chance of a useful answer, but do not guarantee factual accuracy. Verification and appropriate governance remain necessary.

---

## 4. Web3, blockchain, and distributed ledgers

### Web1 → Web2 → Web3

| Era | Defining characteristic | Typical user experience |
|---|---|---|
| **Web1** | Read-oriented, open-protocol internet | Users mainly read pages and communicate. |
| **Web2** | Interactive, user-generated content and platforms | Users create and share content; platforms often control data, functionality, and monetization. |
| **Web3** | An envisioned more decentralized internet using blockchain-based systems | Users may gain more direct control over digital assets, identity, and transactions. |

Web3 is a proposed direction, not a guaranteed replacement for Web2. Its promise includes decentralization and reduced reliance on central intermediaries, but usability, regulation, security, and real-world value remain important challenges.

### What is blockchain?
Blockchain is a type of distributed database or ledger shared across a network of participants. Updates are validated through a consensus mechanism and recorded in linked blocks.

**Core characteristics**
- **Distributed:** Multiple network participants maintain copies of the ledger.
- **Cryptographically secured:** Public/private key mechanisms help control access and authorization.
- **Append-only / tamper-evident:** New records are linked to previous records; changing historical data is difficult and detectable.
- **Shared:** Participants can work from a common record, subject to the network’s access model.
- **Consensus-based:** Network participants agree on valid updates before records are added.

### How a blockchain transaction is added
`Transaction / data proposed → network validation → consensus reached → new block created → block linked to chain → ledger copies updated`

- A block contains transaction records and cryptographic links/hashes.
- New blocks do not simply overwrite earlier records.
- The sequence creates an auditable history of transactions.
- Consensus mechanisms determine how participants agree on valid changes.

### Blockchain network types
- **Public:** Open participation; anyone may be able to read, transact, or participate in validation.
- **Private:** Access and participation are controlled by an organization.
- **Consortium:** Governance is shared by a defined group of organizations.
- **Hybrid:** Combines elements of public and private networks.

### Potential business applications
- Shared audit trails and transaction histories.
- Supply-chain provenance and product traceability.
- Secure data sharing among organizations.
- Automated contract execution using smart contracts.
- Reduced reconciliation and duplicated verification.
- Digital asset issuance and transfer.

### Business value and limitations
**Potential benefits**
- Greater transparency and traceability.
- Reduced manual reconciliation and transaction friction.
- Automated execution of agreed conditions.
- Shared records across organizations.
- Potential reduction in selected compliance and operational costs.

**Limitations / cautions**
- A distributed ledger is not automatically the best solution.
- Implementation can be complex; conventional databases may solve the problem more simply.
- Scalable business use cases remain more important than proof-of-concept demonstrations.
- Governance, regulation, privacy, interoperability, and user experience matter.

**Decision test:** Use blockchain when multiple parties need a shared, verifiable record and there is a meaningful reason not to rely on one central record keeper.

---

## 5. Consensus mechanisms: Proof of Work vs Proof of Stake

A consensus mechanism allows a decentralized network to agree on which transactions are valid and which updates should be added to the ledger.

### Proof of Work (PoW)
- Participants (“miners”) compete to solve a cryptographic puzzle.
- The first successful participant can validate the block and receive a reward.
- Requires significant computing power and electricity.
- Mining has become industrialized in major networks.

### Proof of Stake (PoS)
- Validators commit (“stake”) cryptocurrency as collateral.
- The protocol selects validators to propose or validate blocks; selection is influenced by the amount staked and protocol rules.
- Correct validation can earn rewards.
- Invalid behavior can result in loss of some staked assets (slashing, depending on protocol).
- Staking pools allow participants to combine stakes and share rewards.

| Dimension | Proof of Work | Proof of Stake |
|---|---|---|
| Validation basis | Computational work / cryptographic puzzle | Staked assets and protocol selection |
| Participant term | Miner | Validator |
| Resource emphasis | Computing power and electricity | Economic stake / collateral |
| Incentive | Block reward for successful work | Rewards for valid participation |
| Main concern highlighted | High energy consumption | Stake concentration and protocol-specific risks |

The source describes Ethereum’s September 2022 transition (“The Merge”) from Proof of Work to Proof of Stake as a major example.

---

## 6. Tokenization

### Meaning
Tokenization is the creation of a digital representation of an asset or other real-world item. In Web3, tokens can represent physical, financial, or intangible assets on a blockchain.

**Do not confuse three different uses of “tokenization”:**
1. **Web3 / asset tokenization:** Representing an asset digitally on a blockchain.
2. **Payment tokenization:** Replacing sensitive payment details with a token to reduce exposure and fraud risk.
3. **LLM tokenization:** Breaking text into tokens (words, word pieces, or characters) that a language model processes.

### What can be tokenized?
- Physical assets: real estate, art, commodities.
- Financial assets: equities, bonds, funds, loans.
- Intangible assets: intellectual property, identity, data.
- Digital collectibles and other digital assets.

### Typical asset-tokenization lifecycle
1. **Asset sourcing:** Identify the asset and determine its legal/regulatory classification.
2. **Digital issuance and custody:** Select the token, blockchain/network, custody arrangements, and compliance controls; issue the digital representation.
3. **Distribution and trading:** Distribute tokens to holders, typically through digital wallets and suitable trading venues.
4. **Asset servicing and reconciliation:** Manage reporting, tax/accounting, regulatory obligations, corporate actions, and ongoing records.

### Potential benefits
- **Programmability:** Smart-contract logic can automate actions when defined conditions are met.
- **Composability:** Tokens can interact with other assets and applications in the network.
- **Operational efficiency:** Automation and shared records can reduce manual processing.
- **Faster settlement:** Digital infrastructure may support near-continuous operation and faster transaction completion.
- **Transparency:** Shared ledgers and smart contracts can improve traceability.
- **Access:** Lower operational friction may make some assets easier to distribute to smaller investors.

### Important limitations
- Benefits at scale are not guaranteed.
- Legal ownership, custody, investor protection, regulation, and asset servicing remain essential.
- Tokenizing an asset does not automatically make the underlying asset liquid, safe, or valuable.

---

## 7. Quantum technologies

### What is quantum computing?
Quantum computing uses quantum-mechanical properties to process information in ways that differ from classical computing.

- **Classical bit:** Represents either 0 or 1.
- **Qubit:** Can exist in a quantum state involving combinations of 0 and 1; quantum effects enable specialized computational approaches.
- Quantum systems may offer advantages for selected problem classes, not a universal speed-up for every task.

### Potential business capabilities and use cases

| Capability | Potential application |
|---|---|
| **Quantum simulation** | Model complex molecules and materials; potentially accelerate chemistry, pharmaceuticals, and materials research. |
| **Optimization and search** | Help explore complex routing, scheduling, logistics, and resource-allocation problems. |
| **Quantum AI / machine learning** | Potentially accelerate or enable selected machine-learning computations. |
| **Prime factorization** | A sufficiently capable quantum computer running Shor’s algorithm could threaten some widely used public-key cryptography. |

### Quantum computing and AI: two-way relationship
**Quantum computing may help AI**
- Potentially accelerate selected computations and data-processing tasks.
- Support advanced optimization and learning methods.

**AI may help quantum computing**
- Quantum error correction and noise reduction.
- Quantum algorithm design and optimization.
- Hardware calibration and control.
- Qubit/resource management.
- Simulation, emulation, and benchmarking.
- Hybrid quantum-classical task allocation.

### Current technical challenges
- **Qubit instability / decoherence:** Quantum states are fragile and can be disturbed by the environment.
- **Error rates:** Reliable large-scale computation requires very high-fidelity operations and error correction.
- **Scaling:** Connecting and controlling large numbers of qubits is difficult.
- **Networking:** Connecting qubits across chips or quantum computers is challenging.
- **Cooling and environmental control:** Many hardware approaches require demanding operating conditions.
- **Manufacturing:** Producing and testing large-scale systems requires specialized processes.

### Hybrid quantum-classical computing
Near-term systems are expected to work alongside classical computers:
`Classical system frames problem → quantum processor explores selected computation → classical system processes/refines result`

Quantum systems may narrow a search space or handle a specialized calculation, while classical systems perform the remaining work.

### Other quantum technologies
- **Quantum communication (QComm):** Uses quantum principles to support secure communication and quantum-network capabilities.
- **Quantum sensing (QS):** Enables highly precise measurement of physical properties such as temperature, magnetic fields, and rotation.

The source presents QComm and QS as areas that may reach practical applications earlier than large-scale, general-purpose quantum computing.

### Talent and organizational readiness
The source highlights five talent lessons:
1. Define application and skill needs before hiring.
2. Invest in translators who connect business problems with engineering and scientific capabilities.
3. Build diverse talent pipelines to reduce blind spots and bias.
4. Improve technology literacy across the organization.
5. Develop and retain specialist talent—not just recruit it.

**Practical perspective:** For most organizations, quantum is a strategic horizon to understand and monitor; near-term work should focus on identifying relevant problem classes, building literacy, and tracking hardware and algorithm progress.

---

## 8. Technology trends shaping 2026

The uploaded material includes McKinsey’s 2026 technology-trends outlook. It groups 14 trends into four broad areas. The trend descriptions below are summarized from the source.

### A. The AI revolution

| Trend | What it covers |
|---|---|
| **1. Agentic software development** | LLM-powered systems that plan, write code, run tests, debug, and support deployment. Engineers increasingly supervise AI coding agents. |
| **2. Agentic AI** | Systems that plan and execute multistep workflows, interact with enterprise systems, coordinate agents, and adapt actions to context. |
| **3. AI for scientific discovery and engineering** | AI models, simulations, and agentic workflows that help generate hypotheses, design experiments, and automate research and engineering tasks. |
| **4. AI infrastructure and model architectures** | Foundation models, multimodal/reasoning/world models, data centers, cloud platforms, training frameworks, and data pipelines that enable AI at scale. |

### B. Compute and connectivity frontiers

| Trend | What it covers |
|---|---|
| **5. Application-specific semiconductors** | Purpose-built chips optimized for specialized workloads, including AI; designed alongside software, memory, networking, and data-center systems. |
| **6. Cybersecurity and trustworthy systems** | Technologies that secure networks and make digital interactions more verifiable, including AI-enabled security, zero-trust architectures, identity/access controls, blockchain, tokenization, and quantum-safe cryptography. |
| **7. Advanced connectivity** | 5G/6G, Wi-Fi 6/7, low-power IoT networks, fiber/optical transport, LEO satellites, direct-to-device services, and AI-managed networks. |
| **8. Immersive-reality technologies** | AR, VR, mixed reality, haptics, and AI-powered smart glasses that blend digital and physical experiences. |

### C. Cutting-edge engineering

| Trend | What it covers |
|---|---|
| **9. Quantum technologies** | Quantum computing, communication, sensing, and quantum-safe security. |
| **10. Future of robotics** | Physical AI: robots using AI, sensors, and motion control to navigate, understand environments, and work alongside people. |
| **11. Future of mobility** | Electric, autonomous, and software-defined vehicles; charging; shared mobility; drones; air taxis; and maritime systems. |
| **12. Future of space technologies** | Launch systems, spacecraft and orbital infrastructure, ground networks, connectivity, Earth observation, servicing, and orbital computing. |

### D. Life sciences and sustainability

| Trend | What it covers |
|---|---|
| **13. Future of life sciences and bioengineering** | AI combined with biology, chemistry, and engineering across pharmaceuticals, gene editing, cell therapies, diagnostics, synthetic biology, precision fermentation, agriculture, and industrial materials. |
| **14. Future of energy and sustainability technologies** | Cleaner electricity, energy storage, grid modernization, electrification, nuclear energy, hydrogen, e-fuels, and low-carbon infrastructure. |

### How the outlook assesses technology trends
The report describes several dimensions used to compare trends:
- **Innovation:** Signals such as patents and research publications.
- **Interest:** Signals such as news coverage and web searches.
- **Investment:** Equity investment associated with the trend.
- **Adoption:** A scale from frontier innovation to fully scaled use.

These dimensions are different signals; a high score in one does not automatically mean a technology is mature or widely adopted.

### What the outlook suggests
- AI is expanding beyond content generation into agents, software development, scientific discovery, and core infrastructure.
- Compute, connectivity, and cybersecurity are foundational enablers of digital transformation.
- Engineering-focused technologies—robotics, mobility, space, and quantum—are evolving alongside AI.
- Energy and sustainability remain major technology and investment themes.
- Trends increasingly converge: AI relies on semiconductors, cloud, connectivity, data, and security; robotics and mobility combine AI with sensors and physical systems.

---

## 9. Quick comparison: technologies that are easy to confuse

| Technology | Core idea | Main purpose |
|---|---|---|
| **Generative AI** | Models generate new text, images, code, audio, or other content. | Create, summarize, classify, explain, and transform information. |
| **Agentic AI** | AI plans and executes multistep actions using tools and systems. | Complete workflows with limited human direction. |
| **Predictive AI / analytics** | Models estimate outcomes from data. | Forecast, classify, detect, and optimize. |
| **Automation / rules engines** | Predefined logic executes repeatable steps. | Reliable handling of standardized processes. |
| **Blockchain / DLT** | Shared, distributed, consensus-based ledger. | Verifiable records and coordination across parties. |
| **Tokenization** | Digital representation of an asset or data element. | Represent, transfer, or automate handling of assets/data. |
| **Quantum computing** | Specialized computation using quantum states. | Potential advantage for selected simulation, optimization, and cryptographic problems. |
| **Digital twin** | Digital representation of a physical asset, process, or system linked to real-world data/models. | Simulate, monitor, analyze, and optimize the real-world counterpart. |

*Note: The digital-twin row is a short conceptual distinction included to help connect the technology landscape; it is not expanded as a standalone topic in the source notes above.*

---

## 10. Additional insight — turning the reading into practical judgment

### A. Start with the problem, not the technology
Before choosing Gen AI, an agent, predictive analytics, automation, blockchain, or quantum computing, ask:
1. What outcome needs to improve?
2. Where is the current process slow, costly, error-prone, or difficult?
3. Is the task standardized or variable?
4. What data, systems, and controls are available?
5. What level of human judgment and accountability is required?
6. How will value and risk be measured?

### B. Evaluate AI like an engineered system
A useful AI evaluation plan should define:
- **Acceptance criteria:** What counts as a correct, useful, and safe result?
- **Test cases:** Representative normal cases, edge cases, and failure cases.
- **Metrics:** Accuracy, completeness, groundedness, latency, cost, and user acceptance as appropriate.
- **Human review:** Which outputs require approval or escalation?
- **Monitoring:** How will drift, errors, user feedback, and incidents be detected after release?
- **Versioning:** Record model, prompt, data, and workflow changes so results can be reproduced.

This complements the source’s emphasis on evaluations, observability, feedback, and continuous improvement.

### C. Use a technology-selection ladder
A practical sequence from simplest to more autonomous:
1. Standard process → workflow/rules automation.
2. Data-driven prediction → analytics or machine learning.
3. Language/content task → LLM prompt or assistant.
4. Multi-step task with tools, decisions, and changing context → consider an agent.
5. Multi-party shared record with trust/reconciliation problems → assess whether DLT/blockchain is justified.
6. Specialized computational problem beyond classical methods → investigate quantum approaches, while validating maturity.

The more complex solution is not automatically better.

### D. Responsible AI is a lifecycle activity
NIST’s Generative AI Profile recommends governance, pre-deployment testing, ongoing monitoring, clear responsibilities, and human oversight. It also emphasizes capturing user feedback and managing risks throughout operation—not only before launch.

- NIST: [AI Risk Management Framework — Generative AI Profile (NIST AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- NIST: [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

### E. Keep a personal playbook that compounds
For every useful experiment, record:
- Problem / use case
- Tool and model used
- Prompt and input assumptions
- Output produced
- What worked / failed
- Verification performed
- Time or quality improvement
- Reusable prompt, workflow, or component
- Data/security constraints

Over time, this becomes a practical knowledge asset—not just a collection of prompts.

---

## 11. Final mental model

- **Digital transformation:** People + processes + data + technology.
- **Gen AI:** Makes it easier to generate and work with information.
- **Agentic AI:** Extends AI from responding to taking coordinated multistep actions.
- **Workflow redesign:** Converts isolated AI capability into measurable business value.
- **Evaluation and observability:** Make quality, reliability, and improvement measurable.
- **Emerging technologies:** Blockchain, tokenization, quantum, robotics, connectivity, and others solve different classes of problems; each must be assessed for maturity and fit.
- **Human skills:** Judgment, empathy, creativity, collaboration, and adaptability determine whether technology creates meaningful outcomes.

> **Bottom line:** Stay curious, experiment deliberately, solve real problems, measure outcomes, build reusable knowledge, and keep humans accountable for decisions that matter.

