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
  - Programs that follow explicit logic or search trees to play games, route tasks, or trigger basic alerts without learning from new data.
  - Examples:
    - Rule-based systems and chess engines
    - Keyword spam filters (filters using fixed if-then rules)
    - ChatGPT, Claude, and Gemini
    - Navigation and routing

**Machine learning:** Methods that learn patterns from data or experience.
  - Models trained on evolving data rather than relying only on static rules.
  - Examples:
    - Recommendation engines (predicting what you like based on history)
    - Banks flagging unusual transactions

**Deep learning:** Machine learning using neural networks with many layers.
  - Examples:
    - Face recognition and visual search
    - Speech recognition and noise removal
    - LLMs

**Reinforcement learning:** Learning by trial and error to maximise a reward.

**Evolutionary and genetic algorithms:** Search methods that improve candidate solutions by selection, mutation and crossover.

**Feedback learning:** Improving a system using feedback on its outputs.

**Large language model (LLM):** A large neural network trained on text to predict and generate language.
  - Trained on large amounts of text, code or other media to understand, summarize, translare and generate human-like language.
  - Predicts the most likely next token (a word, subword or character) given the surrounding context.

**Human in the loop (HITL):** People review, correct or approve what the system does. The system stops and waits for a person to approve, edit or reject before proceeding.
  - Compared to:
    - Human on the loop (HOTL): automation runs on its own while someone monitors a dashboard and intervenes by exception.
    - Human out of the loop: full autonomy with no real-time human check.

**Retrieval-augmented generation (RAG):** Fetching relevant documents and giving them to the model as context for its answer.
  - It is a technique that lets a large language model look up relevant external information before writing an answer, so responses stay accurate, current and grounded in specific sources.

***

### Training and data

**Training data:** The examples a model learns from.
  - Text, images, audio, video, code, etc.

**Data annotation:** People labelling or rating data for training or evaluation.
  - People label raw data (like text, images, audio, video or code) so that AI and ML models can learn to recognize patterns and make accurate predictions.
  - AI companies rely on human contractors to create and evaluate training data.

**Supervised fine-tuning (SFT):** Further training a model on example inputs paired with desired outputs.
  - SFT adapts a pre-trained model to teach it to match a specific style or handle tasks more reliably than raw pre-training alone.
  - Further refines helpfulness, reasoning, and safety.

**A/B testing:** Comparing two versions to see which performs or is preferred.
  - Used to evaluate a specific change.
  - Part of traffic is sent to version A and rest to version B at the same time, randomly.

**Token:** The unit of text a model processes, often part of a word.
  - Understanding and counting tokens: https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens

***

### Agents

**Agent:** A system in which an LLM decides what happens next, often by calling tools.
  - An autonomous software system that uses artificial intelligence to pursue goals, make decisions and execute tasks using external tools and memory.
  - This is different from standard chatbots that only respond to prompts.
  - Agents can plan and take action independently within set guardrails.

**Tool call:** A model's request to perform external actions instead of relying only on text generation.
  - Examples:
    - Querying a database
    - Searching the web
    - Running code
    - Updating records
  - The application executes the tool and feeds the result back to the model so it can finish the task (loop).

**Agent harness:** The software around the model that supplies prompts, tools, memory and the loop.
  - Model provides reasoning
  - Harness runs the loop, manages state and enforces boundaries
  - Structured vs. minimalist?
    - Freehand harness leaves the decisions to the model: https://microsoft.github.io/FreeHand/

**Coding agent:** An agent that reads, changes and tests code.
  - Does so to achieve a goal with minimal human intervention.
  - They actively run terminal commands, edit multiple files, observe errors, and self-correct.

**Real-time program:** A program whose correctness depends on meeting timing deadlines.

**MCP (Model Context Protocol):** An open standard for connecting models to tools and data.
  - https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro

**The Bitter Lesson:** The idea that general methods using more computation eventually breat built-in human knowledge.

***

### Security

**Yara rule:** A pattern used to identify and classify malware.
  - Pattern matching to identify and classify files, memory dumps, or threat artifacts.
  - Uses text strings, hex sequences, regular expressions and boolean logic.

## Further Studies / QNA

### Further Studies

**ARTEX**

  - What could it do for an organisation testing its own services, and what does it do worse than a human team?
  - Which property made it worth having and also made it impossible to leave available?
  - Around 1500 clones remain on GitHub, many probably backdoored. Who is running it now, and on whose machines?