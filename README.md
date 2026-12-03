# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm

1. Basic Prompt
PROMPT: Summarize the following 500-word article on "The Basics of Blockchain Technology"

OUTPUT: A blockchain is a distributed digital ledger that stores transaction records across a network of computers, making past data virtually impossible to change. Every block holds a batch of transactions, a timestamp, and a cryptographic hash linking it to the preceding block. Rather than trusting a central authority like a bank, the network relies on consensus protocols—such as Proof of Work or Proof of Stake—to validate new entries. Beyond its origins in cryptocurrencies like Bitcoin, blockchain is widely applied in supply chain logistics, healthcare data management, and automated smart contracts.

2. Role Prompt
PROMPT: Act as a Computer Science university professor who specializes in simplifying emerging technologies for undergraduate students. Summarize the following 500-word article on "The Basics of Blockchain Technology"

OUTPUT: Imagine a public Google Doc that thousands of computers around the world keep an exact copy of, except nobody can hit "delete" or edit old lines. Whenever new transactions happen, they are grouped into a "block," time-stamped, and sealed to the previous block with a unique digital fingerprint called a hash. Because the entire network must agree before adding any new block, no single hacker or institution can rewrite history. While this technology first made headlines by powering Bitcoin without traditional banks, it is now transforming how companies track global shipping, protect patient records, and run automated digital agreements.

3. Context Prompt
PROMPT: Act as a Computer Science university professor who specializes in simplifying emerging technologies. You are creating study notes for an educational platform used by first- and second-year undergraduate students who have no prior background in cryptography or distributed systems. Summarize the following 500-word article on "The Basics of Blockchain Technology" so they can quickly grasp why it matters and how it works

OUTPUT: If you are new to distributed systems, the simplest way to understand blockchain is by contrasting it with a traditional bank. Normally, one central institution controls the official record of transactions. Blockchain eliminates that middleman by giving every computer in a peer-to-peer network an identical copy of the ledger. New transactions are packaged into blocks and chained together using cryptographic hashes—mathematical fingerprints that instantly expose any attempt to alter old records. Before a block is added, the network verifies it using a shared agreement process called consensus, creating a transparent, tamper-proof system useful for supply chains, medical records, and automated contracts.

4. Constraint Prompt
PROMPT: Act as a Computer Science university professor who specializes in simplifying emerging technologies. You are creating study notes for an educational platform used by first- and second-year undergraduate students with no prior background in cryptography or distributed systems. Summarize the following 500-word article on "The Basics of Blockchain Technology" under these rules: Keep the total summary between 120 and 150 words. Rely strictly on facts stated in the article without adding external concepts. Replace technical jargon with plain language, or define any essential term in parentheses.

OUTPUT: Blockchain is a decentralized digital ledger shared across a network of independent computers rather than managed by one central organization. Transactions are gathered into blocks, and each block connects to the previous one through a cryptographic hash (a unique digital fingerprint created from the block's information). If someone tries to change old data, that fingerprint shifts, breaking the link and alerting the network. Before any new block becomes permanent, computers on the network must validate it using a consensus mechanism (a shared rule for confirming transactions). Originally designed to power cryptocurrencies, blockchain also secures medical records, tracks products across supply chains, and executes automated digital agreements without intermediaries.

5. Output Format Prompt
PROMPT: Act as a Computer Science university professor who specializes in simplifying emerging technologies. You are creating study notes for an educational platform used by first- and second-year undergraduate students with no prior background in cryptography or distributed systems. Summarize the following 500-word article on "The Basics of Blockchain Technology" under these rules: Keep the total summary between 120 and 150 words. Rely strictly on facts stated in the article without adding external concepts. Replace technical jargon with plain language, or define any essential term in parentheses. Avoid introductory filler like "Here is a summary." Format the response using this exact structure: Core Idea: One-sentence takeaway (max 25 words). Key Mechanisms: 3 bullet points explaining how the technology works. Real-World Significance: 1 short sentence on why it is useful. Key Terms: 2–3 essential terms from the text with one-line definitions.

OUTPUT: Core Idea: Blockchain is a decentralized, tamper-proof digital ledger that tracks transactions across a computer network without a central middleman.
Key Mechanisms:
Transactions are grouped into blocks and locked together in order using hashes (unique digital fingerprints).
Thousands of independent computers store identical copies of the ledger, eliminating single points of control.
Participating computers validate every new block through consensus rules (shared agreement protocols) before adding it permanently.
Real-World Significance: It powers cryptocurrencies while securing healthcare records, tracking supply chains, and automating agreements without third-party intermediaries.
Key Terms:
Cryptographic Hash: A digital fingerprint generated from block data that immediately reveals any unauthorized edits.
Consensus Mechanism: The automated verification rule a network uses to approve new transaction blocks.
Smart Contract: A self-running digital agreement on the blockchain that executes automatically once conditions are met.

## Result

Result
All five iterative prompt engineering techniques were systematically tested and benchmarked across multiple AI models for summarizing the 500-word Blockchain article, producing the comparative performance metrics below:


| Prompt Type      | Accuracy  | Coherence | Simplicity | Speed  | User Experience |
| :--------------- | :-------: | :-------: | :--------: | :----: | :-------------: |
| 1. Basic         | High      | Medium    | Medium     | Fast   | Basic           |
| 2. Role          | High      | High      | High       | Fast   | Good            |
| 3. Context       | High      | High      | Very High  | Fast   | Good            |
| 4. Constraint    | Very High | High      | High       | Medium | Very Good       |
| 5. Output Format | Very High | Very High | Very High  | Medium | Excellent       |


In conclusion, the experiment achieved all intended objectives, confirming that sequentially combining persona assignment, audience context, strict boundaries, and structured formatting yields the clearest, most reliable, and most scannable educational summary for undergraduate students while maintaining practical generation speed.


