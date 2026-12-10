# Lecture 13 AI Agents

## Lecture Notes

### AI Whistlestop Tour

**AI is not just one computer technique**

Techniques include:
- Reinforcement learning
- Evolutionary programming and genetic algorithms
- Feedback learning
- Deep learning
- Human-in-the-loop (HITL)
- Retrieval-augmented generation (RAG)

**Rapid evolution over the last 10 years**

- Artificial Intelligence (AI) is the broad umbrella: learning, reasoning, planning, perception and action.
- Machine Learning (ML) sits inside it: learning from data and experience.
- Deep Learning (DL) sits inside machine learning: Multilayer neural networks.
- Fields such as natural language processing, robotics, computer vision and agents cross these boundaries.

**Data has grown at the same time**

Sources include:
- Computer logs, photographs, film, subtitles and sensor data.
- The Icelandic parliament, whose sessions are recorded and transcribed, a source for local efforts to train Icelandic models.
- Pirated books and papers (Sci-Hub, torrents), and purchased and scanned second-hand books.
- Public databases such as court cases, and GitHub.

The composition of the Pile (a public training corpus) is split into academic, internet, prose, dalogue and miscellaneous text.

**Companies also mine...**

- Conversations with AI
- Data requested from users
- A/B tests with humans in the loop
- Internal data sources (RAG)
- Ansible collections of system scripts (bash, PowerShell)
- Exam and problem set databases (Chegg)
- Standards, CVEs, PowerPoint presentations
- Input from paid experts

### AI "Training"

Many companies hire people to annotate data and evaluate models, for example Rise Data Labs, Appen, Mercor, Micro1, SuperAnnotate, TransPerfect and Gloz.

**Back-of-the-envelope estimate**
- Expert rates range from $10-$250 an hour. Assume an average of $100.
- If $1 billion all went to experts, that is about 5,000 full-time workers, or 10,000-15,000 part-time.
- Similar projects are spread over several companies.

**Questions raised:** 
- What if an expert's answer is wrong, or not quite right?
- How many people created the existing web content in comparison?
- How is all this kept up to date?

AI is a crystallised intelligence of a particular moment.

### Eternal November: Coding Agents

**What an Agent Is**

An agent is a system where a large language model (LLM) decides the control flow of an application. The core is a short loop:
1. Send the messages to the LLM.
2. If the reply asks for tools, run them, add the results to the messages and repeat.
3. Otherwise return the text.

Tools, memory, planning and multiple agents are additions around this loop.

**Taxonomy of agents by autonomy level**

| Level | Behaviour | Examples |
|:--- | :--- | :--- |
| L1 Chatbot | Answers questions, no tools | Basic ChatGPT |
| L2 Tool user | Calls tools when asked | Claude with search |
| L3 Task solver | Solves defined tasks on its own | SWE-agent, Aider |
| L4 Autonomous | Sets own goals, acts proactively | OpenClaw heartbeat, Hermes |
| L5 Self-improving | Improves its own capabilities over time | Hermes self-evolution |

**Tokens**

In English, 1 token is about 4 characters or three quarters of a word. Counting tokens is a crude way to measure load.

- Customers can be charged by usage.
- Companies can compare input with the cost of serving it, detect looping, and monitor and reduce costs.
- Hidden reasoning tokens also count.
- Users create different loads, so companies could encourage or discourage heavy users, for example with usage resets.

**Agents and security**

- **CyberGym** evaluates agents on real-world vulnerability analysis. It warns to deploy it only locally.
- **ARTEX** is an open-source agent harness that automates penetration testing from plain-language goals. A planner agent breaks down the goal, worker agents run tools, and shared state records discoveries.
- It targets web and API flaws. It was released in July 2026 for authorised testing, and the original repository was removed in October 2026 after widespread abuse. Active forks remain.

**Safety warning: ** many of the roughly 1,500 GitHub clones have probably been backdoored. Do not run ARTEX on a computer you care about or on your home network.

**Harness design**

The Microsoft Research paper on FreeHand (December 2026) argues that frontier models do better when the harness decides less: give the model a shell, its own memory and a meter. The authors report that it beat the first-party harnesses at lower cost, while those harnesses still won with lower-tier models.

### AI or UI?

A lookup table is not intelligent, and neither is a natural language user interface, but such an interface does make computers easier to use.

## Terminology

### AI and learning

**Artificial intelligence (AI):** The broad field of systems that learn, reason, plan, perceive or act.

**Machine learning:** Methods that learn patterns from data or experience.

**Deep learning:** Machine learning using neural networks with many layers.

**Reinforcement learning:** Learning by trial and error to maximise a reward.

**Evolutionary and genetic algorithms:** Search methods that improve candidate solutions by selection, mutation and crossover.

**Feedback learning:** Improving a system using feedback on its outputs.

**Large language model (LLM):** A large neural network trained on text to predict and generate language.

**Human in the loop (HITL):** People review, correct or approve what the system does.

**Retrieval-augmented generation (RAG):** Fetching relevant documents and giving them to the model as context for its answer.

***

### Training and data

**Training data:** The examples a model learns from.

**Data annotation:** People labelling or rating data for training or evaluation.

**Supervised fine-tuning (SFT):** Further training a model on example inputs paired with desired outputs.

**A/B testing:** Comparing two versions to see which performs or is preferred.

**Token:** The unit of text a model processes, often part of a word.

***

### Agents

**Agent:** A system in which a LLM decides what happens next, often by calling tools.

**Tool call:** A model's request to run something, such as a search or shell command.

**Agent harness:** The software around the model that supplies prompts, tools, memory and the loop.

**Coding agent:** An agent that reads, changes and tests code.

**Heartbeat:** A scheduled wake-up where an agent checks for work.

**Real-time program:** A program whose correctness depends on meeting timing deadlines.

**MCP (Model Context Protocol):** An open standard for connecting models to tools and data.

**The Bitter Lesson:** The idea that general methods using more computation eventually breat built-in human knowledge.

***

### Security

**Yara rule:** A pattern used to identify and classify malware.

**XXE:** Abuse of an XML parser through external entities.

**SSRF:** Tricking a server into making requests on the attacker's behalf.

## Further Studies / QNA

### QNA

**Q: Beyond text already published on the web, which of these supplied material for the training corpora? (Select all that apply)**

A: Sessions of the Icelandic parliament, recorded and transcribed. Second-hand books bought and scanned. A large collection of pirated books and papers.

***

**Q: A newspaper article carries a publication date, a named author and a corrections column. What stands in for these in an answer a model gives you?**

A: Nothing: a snapshot of one moment that nobody keeps current.

***

**Q: The finance training samples record the web address of the company report each answer was taken from. Someone asking a chat model the same question gets only the answer. What follows from that?**

A: Whoever built the training data can trace an answer to its source; the user cannot.

***

**Q: What distinguishes an agent from an ordinary application?**

A: A language model decides the control flow of the application.

***

**Q: Which of these solves defined tasks on its own but sets no goals of its own?**

A: SWE-agent.

***

**Q: A model is billed by the token: for the question that goes in, for the answer that comes out, and for the internal reasoning before either. What interest does that give the company selling it?**

A: Longer answers and longer deliberation, whether they are better or not.

***

**Q: CyberGym scores agents on real-world vulnerability analysis. Its documentation carries a warning - deploy everything locally, expose no part of it to the internet. Why would a benchmark need a warning like that?**

A: It is a live attack tool with vulnerable targets, not a scoring script.

***

**Q: ARTEX turned plain-language goals into penetration tests. What happened to it?**

A: The repository was removed after abuse and forks remain in use.

***

**Q: The Freehand harness replaces the usual multi-thousand-word prompt and preset tool suite with a prompt of about two hundred words and a single shell, leaving the workflow, the timeouts and the memory to the model. What did that change?**

A: It beat the presets on frontier models; on weaker ones the presets won.

***

**Q: Which statement about a lookup table and a natural-language interface is correct?**

A: Neither is intelligent, though the interface is easier to use.