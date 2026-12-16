# Lecture 09 - AI Security

## Lecture Notes

### Probabilistic Software
- Traditional software is deterministic, so it can be secured with input validation, filters and signatures.
- LLMs sample the next token among the likely candidates, so the same input can yield different outputs, and neither the natural-language inputs nor the outputs can be reliably filtered.

### Training Phases
- **Pre-training:** the model ingests text crawled from the web, so whoever controls that data influences the output.
- **Fine-tuning:** specialises the model on a task, and can also bias it.
- **RLHF:** human feedback teaches the model to refuse harmful requests. This safety sits in the weights, so rephrasing a request can bypass it.

### Why Injection Works
- The context window mixes instructions and data in one token stream (system prompt, `AGENTS.md`, user prompt, tool results), and nothing marks which is which.
- Prompt injection is SQL injection without the fix: SQL has placeholders to keep data apart from commands, while an LLM has no equivalent.

### Agents
- An agent runs the model in a loop: the model asks for a tool, the harness runs it and feeds the result back, until the model just answers or a limit on time, calls or cost is hit.
- Every tool result can carry an injection, and one injected sentence can turn into many tool calls and a huge bill.
- Priority between instructions is only a convention, so the controls belong in the harness, as real code.

### Attacks Against the Model
- **Direct injection:** the user input overrides the system prompt, e.g. "Ignore previous instructions".
- **Indirect injection:** hidden text in a web page, email or file, executed with the user's permissions.
- **Jailbreaking:** roleplay (DAN, a movie script) or a different shape of the request (base64, translation, splitting across turns). Guardrails match surface patterns, while meaning survives re-encoding.
- **Model inversion:** crafted queries make the model reveal training data, such as PII, or its system prompt.
- **Data poisoning:** manipulated training data introduces bias or a backdoor.

### Attacks Using the Model
- **Polymorphic malware:** the code is rewritten every time, which defeats signature-based detection.
- **Phishing:** cheap, tailored to each person and with perfect grammar in any language.
- **Deepfakes:** fake voice or video for vishing and CEO fraud.
- **Vulnerability discovery:** zero-days are found in open-source code faster than defenders can fix them.

### Development Risks
- LLM output is untrusted user input: fed into `eval`, a browser or a database, it becomes code execution, XSS or SQL injection.
- **Hallucination squatting:** attackers publish malicious packages under the names LLMs invent, so a suggested package needs a check of its page, history and usage.

### Defenses
- **Sandwich defense and LLM guardrails:** framing the input with instructions, or scanning input and output. Both are only mitigations, since they share the weaknesses of the model.
- **Least privilege, sandbox and allow-lists:** only the tools, files and network access the task needs.
- **Human in the loop:** a person approves anything irreversible, e.g. deleting or sending data. Too many prompts lead to approval fatigue.
- **Secrets:** the system prompt should be assumed to leak, so it holds none.

### Societal Impact
- **Privacy:** a trained model is a leaky database of its training data, which GDPR erasure cannot reach without retraining.
- **Bias:** a moderation model trained mostly on English misses threats in other languages.
- **Sybil attacks:** thousands of AI personas, each with its own style, fake public support.
- **Liar's dividend:** real evidence is dismissed as AI-generated; signed provenance (C2PA) is the counter.
- **Model collapse:** models trained on AI output lose variance and touch with reality.

**Main takeaway:** an LLM cannot separate instructions from data, so security must be enforced by the code around it.

## Further Studies 
Analyze the 2024 Hong Kong Deepfake Scam. What happened? In general, how can cases like these be prevented? What are the security risks that come with the existence (and easy creation) of deepfakes for a) individuals, b) organizations and c) society as a whole?

In January 2024 a finance employee in the Hong Kong office of Arup, a British engineering firm, received a message from the CFO asking for a secret transaction. He suspected phishing, but was then invited to a video call where the CFO and several colleagues he recognised were all deepfakes, made from public footage on YouTube. Convinced, he made 15 transfers to five bank accounts, HK$200 million in total (~US$25.6 million), and the fraud was discovered only a week later when he checked with the head office. No system was breached: it was social engineering with a better disguise. https://hongkongfp.com/2024/02/05/multinational-loses-hk200-million-to-deepfake-video-conference-scam-hong-kong-police-say/

Since a good deepfake cannot be spotted reliably, the controls must verify identity through a channel the attacker does not control: calling the requester back on a known number, requiring a second approver for large transfers, and never skipping the process for "secret" or "urgent" requests. Questions about private shared knowledge help too: in 2024 a Ferrari executive stopped a call from a cloned voice of the CEO by asking which book the CEO had recently recommended. https://www.ic3.gov/PSA/2025/PSA250515 https://fortune.com/2024/07/27/ferrari-deepfake-attempt-scammer-security-question-ceo-benedetto-vigna-cybersecurity-ai/

Deepfakes are now cheap to make: 3 seconds of audio give a usable voice clone with free tools. Individuals face voice-clone "family emergency" scams, sextortion with fake explicit images made from ordinary photos, and identity theft by bypassing voice or face verification. Organizations face CEO fraud like Arup's, fake job candidates who face-swap in video interviews to get hired as insiders, and fake images that move stock prices. Society faces election manipulation, such as the 2024 fake Biden robocall telling voters to skip the primary, and the liar's dividend, where real evidence is dismissed as AI-generated. https://www.ic3.gov/PSA/2024/psa241203

## Terminology
Token: the unit of text an LLM reads and produces, roughly a word long.

Context window: the single stream of tokens the model receives, holding both instructions and data.

Prompt injection: instructions placed in a part of the input meant to be read as data, overriding the original ones.

Jailbreaking: bypassing the refusals a model learned through RLHF (Reinforcement Learning from Human Feedback).

Agent: a model run in a loop with tools, which turn its text into real actions.

Harness: the software around the model that builds the context window and runs the tool calls it requests.

MCP (Model Context Protocol): a protocol for how a harness talks to tools, possibly over the network.

Confused deputy: an attack that tricks the model into using its own abilities against the user.

Backdoor: a behavior trained into the model that a specific crafted prompt triggers.

Sybil attack: one actor controlling many fake identities to bypass reputation-based security.

C2PA: a standard for signed provenance that travels with a file, so later modifications are detectable.

## Online Resources

**OWASP Top 10 for LLM Applications**

https://genai.owasp.org/llm-top-10/

Lists the most common security risks when deploying LLMs and agents, starting with prompt injection.

*Tags: LLM Security, Prompt Injection*

**Extracting Training Data from Large Language Models (Carlini et al.)**

https://arxiv.org/abs/2012.07805

Shows that targeted queries can make a model output personal data it memorized during training.

*Tags: Privacy, Memorization*

**The Curse of Recursion (Shumailov et al.)**

https://arxiv.org/abs/2305.17493

Explains model collapse, i.e. what happens when models are trained on AI-generated content.

*Tags: Model Collapse, Training Data*

**C2PA**

https://c2pa.org/

The standard for signed content provenance, a partial counter to deepfakes and the liar's dividend.

*Tags: Deepfakes, Provenance*
