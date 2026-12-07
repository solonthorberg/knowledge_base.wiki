# Lecture 09 - AI Security

## Lecture Notes

### Probabilistic Software
- LLMs sample the next token, so the same input can yield different outputs, and neither the natural-language inputs nor the outputs can be reliably filtered.

### Why Injection Works
- The context window mixes instructions and data in one token stream (system prompt, `AGENTS.md`, user prompt, tool results): prompt injection is SQL injection without the fix.

### Agents
- In the agent loop, every tool result the harness feeds back can carry an injection.
- Priority between instructions is only a convention, so the controls belong in the harness: allow-lists, a sandbox, least privilege and human approval for anything irreversible.

### Attacks Against the Model
- Jailbreaking through roleplay (DAN) or by changing the shape of the request (base64, translation, splitting across turns): guardrails match surface patterns, while meaning survives re-encoding.
- Indirect injection: hidden text in a web page or file, executed with the user's permissions.

### Attacks Using the Model
- GenAI lowers the barrier for attackers: polymorphic malware, flawless phishing, deepfakes and faster zero-day discovery.

### Development Risks
- LLM output is untrusted user input: fed into `eval`, a browser or a database, it becomes code execution, XSS or SQL injection.
- Hallucination squatting: attackers publish malicious packages under the names LLMs invent.

### Defenses
- Sandwich defense and LLM guardrails are only mitigations; the system prompt should be assumed to leak, so it holds no secrets.

### Societal Impact
- A trained model is a leaky database of its training data that GDPR erasure cannot reach; deepfakes, sybil attacks and model collapse add risks beyond security.

## Further Studies 
Analyze the 2024 Hong Kong Deepfake Scam. What happened? In general, how can cases like these be prevented? What are the security risks that come with the existence (and easy creation) of deepfakes for a) individuals, b) organizations and c) society as a whole?

In January 2024 a finance employee in the Hong Kong office of Arup, a British engineering firm, received a message from the CFO asking for a secret transaction. He suspected phishing, but was then invited to a video call where the CFO and several colleagues he recognised were all deepfakes, made from public footage on YouTube. Convinced, he made 15 transfers to five bank accounts, HK$200 million in total (~US$25.6 million), and the fraud was discovered only a week later when he checked with the head office. No system was breached: it was social engineering with a better disguise. https://hongkongfp.com/2024/02/05/multinational-loses-hk200-million-to-deepfake-video-conference-scam-hong-kong-police-say/

Since a good deepfake cannot be spotted reliably, the controls must verify identity through a channel the attacker does not control: calling the requester back on a known number, requiring a second approver for large transfers, and never skipping the process for "secret" or "urgent" requests. Questions about private shared knowledge help too: in 2024 a Ferrari executive stopped a call from a cloned voice of the CEO by asking which book the CEO had recently recommended. https://www.ic3.gov/PSA/2025/PSA250515 https://fortune.com/2024/07/27/ferrari-deepfake-attempt-scammer-security-question-ceo-benedetto-vigna-cybersecurity-ai/

Deepfakes are now cheap to make: 3 seconds of audio give a usable voice clone with free tools. Individuals face voice-clone "family emergency" scams, sextortion with fake explicit images made from ordinary photos, and identity theft by bypassing voice or face verification. Organizations face CEO fraud like Arup's, fake job candidates who face-swap in video interviews to get hired as insiders, and fake images that move stock prices. Society faces election manipulation, such as the 2024 fake Biden robocall telling voters to skip the primary, and the liar's dividend, where real evidence is dismissed as AI-generated. https://www.ic3.gov/PSA/2024/psa241203

## Terminology
Prompt injection: instructions placed in a part of the input meant to be read as data, overriding the original ones.

Jailbreaking: bypassing the refusals a model learned through RLHF (Reinforcement Learning from Human Feedback).

Harness: the software around the model that builds the context window and runs the tool calls it requests.

Confused deputy: an attack that tricks the model into using its own abilities against the user.
