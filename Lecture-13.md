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

**What Is an Agent**

An agent is a system where a large language model (LLM) decides the control flow of an application. The core is a short loop:
1. Send the messages to the LLM.
2. If the reply asks for tools, run them, add the results to the messages and repeat.
3. Otherwise return the text.

Tools, memory, planning and multiple agents are additions around this loop.