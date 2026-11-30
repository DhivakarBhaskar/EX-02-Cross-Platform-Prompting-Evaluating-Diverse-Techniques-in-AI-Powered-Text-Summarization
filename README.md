# EX-02: Cross-Platform Prompting — Prompt Structures for Text Summarization

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/prompt-progression.svg" alt="Prompt progression from basic to structured" width="100%"></p>

<p align="center"><strong>Experiment 02 · Prompt Engineering · Text Summarization</strong></p>

## AIM
To design prompts using different prompt structures and observe how progressive instructions influence the quality, relevance and format of AI-generated text summaries.

## OBJECTIVE
Practice one application—summarizing a technical article—using:
1. Basic Prompt
2. Role Prompt
3. Context Prompt
4. Constraint Prompt
5. Output Format Prompt

## APPLICATION / SCENARIO
An educational platform prepares short summaries of technical topics for undergraduate students. The selected topic is **The Basics of Blockchain Technology**. The same source article is used for all five prompts to make the comparison meaningful.

## SOURCE ARTICLE: THE BASICS OF BLOCKCHAIN TECHNOLOGY
Blockchain is a type of distributed digital ledger used to record transactions across a network of computers. Instead of storing records in one central database, copies of the ledger are maintained by multiple participating computers called nodes. These nodes communicate to share and verify new records.

Transactions are grouped into blocks. Each block contains transaction information and a reference, usually a cryptographic hash, to the previous block. This connection forms a chain. If information in an earlier block is changed, its hash changes and affects the links to later blocks. This makes unauthorized modification easier to detect, although security depends on the blockchain design and its consensus mechanism.

Before a new block is added, participating nodes must agree on its validity. This process is called consensus. Different networks use different mechanisms. Proof of Work requires computational work, while Proof of Stake selects validators partly based on cryptocurrency committed to the network. These methods have different energy, performance and security trade-offs.

A blockchain is often described as decentralized because record maintenance is distributed among participants rather than controlled by one central authority. The degree of decentralization varies. Public blockchains allow broad participation, while private or permissioned blockchains restrict participation to approved users or organizations.

Blockchain is associated with cryptocurrencies such as Bitcoin, but it can also be used to track products through supply chains, maintain shared records, support digital identity systems and execute smart contracts. A smart contract is code deployed on a blockchain that runs when predefined conditions are met. For example, a supply-chain contract could release a payment after a delivery confirmation is recorded.

Blockchain has limitations. Public networks may process transactions more slowly than centralized systems. Some consensus mechanisms require significant computing resources. Confirmed records can be difficult to correct, and public blockchains may expose transaction information even when identities are represented by addresses. Legal requirements, privacy, governance and integration with existing systems must also be considered.

In summary, blockchain provides a shared way to record and verify digital transactions using linked data blocks and network agreement. It can improve transparency and reduce dependence on a single record keeper in suitable situations. However, it is not automatically the best solution for every database problem. Its value depends on the use case, network design, security requirements and cost.

---

# EXPERIMENT / ALGORITHM

## Step 1: Basic Prompt
A basic prompt gives the AI a direct task without specifying a role, detailed audience, restrictions or output structure.

**Prompt**
```text
Summarize the following article about Blockchain Technology.

[Paste the source article here.]
```

**Illustrative example output**
> Blockchain is a distributed digital ledger that stores transactions in linked blocks across multiple computers. Network participants use consensus to verify records. Blockchain supports applications such as cryptocurrency, supply-chain tracking and smart contracts. However, it can face challenges involving speed, energy use, privacy and governance.

**Observation:** This captures the general idea, but the prompt does not specify the target reader, desired length or exact structure.

## Step 2: Role Prompt
A role prompt assigns a perspective or expertise to guide the response style.

**Prompt**
```text
Act as an experienced technology educator.
Summarize the following article about Blockchain Technology.
Explain the important concepts in simple language for a beginner.

[Paste the source article here.]
```

**Illustrative example output**
> Blockchain is like a shared digital record book. Many computers keep a copy of the records and work together to check new transactions. Records are stored in blocks connected using cryptographic links. This helps the network detect unwanted changes. Blockchain is used in cryptocurrency and can also help organizations track products or manage shared records.

**Observation:** The educator role encourages a simpler explanation and an accessible analogy.

## Step 3: Context Prompt
A context prompt explains the situation, intended audience and purpose.

**Prompt**
```text
You are preparing study material for first-year undergraduate students
who are learning Blockchain Technology for the first time.

Summarize the article to help students understand the basic idea,
how blockchain works and where it is used. Assume readers have no
prior technical knowledge.

[Paste the source article here.]
```

**Illustrative example output**
> Blockchain is a digital record system shared across many computers. When a transaction occurs, it is checked by the network and stored in a block. Each block is linked to the previous one, helping the network identify changes to earlier records. Blockchain is used in digital currencies, supply-chain tracking and smart contracts. It can improve shared record keeping, but it may have limitations such as slower processing and privacy concerns.

**Observation:** The response is focused on what a beginner needs to understand.

## Step 4: Constraint Prompt
A constraint prompt adds explicit rules for length, language, scope and required content.

**Prompt**
```text
Summarize the following Blockchain Technology article for undergraduate beginners.

Follow these constraints:
- Write between 100 and 130 words.
- Use simple English.
- Include the meaning of blockchain and how blocks are linked.
- Mention consensus and one real-world application.
- Include at least one limitation.
- Do not add facts that are not present in the article.
- Avoid unnecessary technical jargon.

[Paste the source article here.]
```

**Illustrative example output**
> Blockchain is a shared digital ledger that stores transaction records across multiple computers. Transactions are grouped into blocks, and each block contains a cryptographic reference to the previous block. This creates a chain that helps the network detect unauthorized changes. Before a block is added, participants use consensus to agree that its records are valid. Blockchain is used in cryptocurrencies and supply-chain tracking. Smart contracts can run predefined actions when conditions are met. However, some networks process transactions slowly, and certain consensus methods require significant computing resources. Blockchain is useful when multiple parties need shared records, but it is not suitable for every database problem.

**Observation:** Length and required-content rules make the result easier to check against the task.

## Step 5: Output Format Prompt
An output-format prompt defines how the response should be organized. It can be combined with role, context and constraints.

**Prompt**
```text
Act as a technology educator preparing study notes for undergraduate
students who are new to Blockchain Technology.

Summarize the article using this format:
1. Title
2. Short introduction (2 sentences)
3. How blockchain works (3 bullet points)
4. Main applications (3 bullet points)
5. Limitations (2 bullet points)
6. Final takeaway (1 sentence)

Requirements:
- Use simple English.
- Keep the complete response between 120 and 160 words.
- Use only information from the source article.
- Explain technical terms briefly.
- Do not add unsupported claims.

Source article:
[Paste the article here.]
```

**Illustrative example output**

### Blockchain Technology: A Beginner's Summary
Blockchain is a shared digital record system maintained by multiple computers. It helps participants record and verify transactions without relying on one central record keeper.

**How it works**
- Transactions are grouped into blocks.
- Each block contains a cryptographic link to the previous block.
- Network participants use consensus to agree on valid records.

**Main applications**
- Digital currencies such as Bitcoin.
- Tracking products through supply chains.
- Smart contracts that run predefined instructions.

**Limitations**
- Some networks process transactions slowly.
- Certain consensus methods use significant computing resources.

**Final takeaway:** Blockchain is useful for shared records when its security, cost and design fit the problem.

**Observation:** The fixed structure makes the result easier to scan and reuse as classroom notes.

## Step 6: Prompt Progression and Comparison
<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/prompt-anatomy.svg" alt="Anatomy of a structured prompt" width="100%"></p>

| Prompt type | What is added | Expected effect |
|---|---|---|
| Basic | Direct task | General summary |
| Role | Persona or expertise | More suitable explanation style |
| Context | Audience and purpose | More relevant content |
| Constraint | Length and content rules | More controlled response |
| Output format | Required structure | Consistent, readable result |

## Step 7: Cross-Platform Evaluation
Run the same five prompts and source article on each available platform. Do not change prompt wording between platforms.

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/workflow.svg" alt="Cross-platform prompt evaluation workflow" width="100%"></p>

**Platforms to test:** ChatGPT, Google Gemini, Claude and Microsoft Copilot.

### Evaluation Criteria
<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/evaluation-rubric.svg" alt="Evaluation rubric" width="100%"></p>

Score each generated summary from 1 (poor) to 5 (excellent).

| Criterion | What to check |
|---|---|
| Accuracy | Are statements faithful to the source? |
| Coverage | Are the important points included? |
| Clarity | Can a beginner understand it? |
| Conciseness | Is it focused and appropriately short? |
| Format adherence | Did it follow the requested structure? |

### Results Recording Template
Fill this table only after running the prompts. Record model/version and date separately.

| Platform | Prompt type | Accuracy /5 | Coverage /5 | Clarity /5 | Conciseness /5 | Format /5 | Total /25 |
|---|---|---:|---:|---:|---:|---:|---:|
| ChatGPT | Basic | — | — | — | — | — | — |
| ChatGPT | Role | — | — | — | — | — | — |
| ChatGPT | Context | — | — | — | — | — | — |
| ChatGPT | Constraint | — | — | — | — | — | — |
| ChatGPT | Output format | — | — | — | — | — | — |
| Gemini | Basic | — | — | — | — | — | — |
| Gemini | Role | — | — | — | — | — | — |
| Gemini | Context | — | — | — | — | — | — |
| Gemini | Constraint | — | — | — | — | — | — |
| Gemini | Output format | — | — | — | — | — | — |

Add equivalent rows for other platforms tested.

### Fair Testing Procedure
1. Use the exact same source article on each platform.
2. Copy each prompt without changing its wording.
3. Start a fresh chat for each prompt version.
4. Record the platform, model name if available, date and response time.
5. Save each complete output.
6. Score all outputs using the same rubric.
7. Explain differences using examples from the actual responses.

## FINAL COMBINED PROMPT
This final prompt combines all five structures.

```text
ROLE:
Act as an experienced technology educator.

CONTEXT:
Prepare study notes for undergraduate students learning Blockchain
Technology for the first time.

TASK:
Summarize the supplied article about Blockchain Technology.

CONSTRAINTS:
- Use simple English.
- Keep the summary between 120 and 160 words.
- Include the meaning of blockchain and how it works.
- Mention important applications and limitations.
- Use only information from the source article.
- Do not invent facts.

OUTPUT FORMAT:
1. Title
2. Introduction
3. How it works (3 bullet points)
4. Applications (3 bullet points)
5. Limitations (2 bullet points)
6. Final takeaway (1 sentence)

SOURCE ARTICLE:
[Paste the article here.]
```

## RESULT
Five prompt structures—Basic, Role, Context, Constraint and Output Format—have been designed for summarizing a Blockchain Technology article. The prompts show how instructions can be progressively refined to guide an AI system toward summaries that are more relevant, controlled and consistently structured.

**Experiment status:** Prompt designs and illustrative outputs are included. Actual cross-platform responses and scores must be recorded after running the prompts on the selected AI applications. The sample outputs in this report are examples, not measured platform results.
