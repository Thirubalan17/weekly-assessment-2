
Task 1: Support Ticket Data Cleaning, Classification & Clustering (pandas & scikit-learn)

• Data Audit & Cleaning: Processed tickets_raw.csv (46 rows across Billing, Technical, and Account) by dropping 5 null rows, standardizing text/category casing, and removing 6 exact duplicates to export tickets_clean.csv (35 clean rows).
• Supervised Classification (80/20 Split): Trained on TF-IDF features (stop_words="english"):
	• Baseline (most_frequent): 28.57% accuracy | 0.15 Macro F1
	• TF-IDF + Logistic Regression: 85.71% accuracy | 0.87 Macro F1
• Unsupervised Clustering (KMeans, k=3): Grouped 28 of 35 short tickets into a single cluster due to sparse keyword overlap, motivating dense semantic embeddings in Task 2.

Task 2: Semantic vs. Keyword FAQ Search (sentence-transformers & NumPy)

• Setup: Embedded 12 internal FAQs across HR, IT, and Payroll using all-MiniLM-L6-v2 and implemented custom NumPy cosine_similarity(a, b) against an exact-token keyword_search baseline.
• Retrieval Comparison on Paraphrased Queries:
	• "I cannot log in" → Keyword search failed (No match found), whereas Semantic Top-1 matched IT ("How do I reset my forgotten VPN or SSO password?").
	• "when is salary credited" → Keyword search failed (No match found), whereas Semantic Top-1 matched Payroll ("On which date of the month is monthly pay disbursed?").
	• "work from home rules" → Keyword search failed (No match found), whereas Semantic Top-1 matched HR ("What is the company policy on remote work and hybrid attendance?").

Task 3: LLM Tokenization, Cost & Reliability Benchmarks

• Tokenization Efficiency: Plain English averaged 0.92 words/token, whereas Python code (0.37) and numbers/symbols (0.31) consumed up to ~2.4x more tokens per word.
• Monthly Cost Projection: openai/gpt-oss-20b ($2.81/mo) vs. openai/gpt-oss-120b ($5.48/mo).
• Determinism & Guardrails: temperature=0.0 produced 100% identical outputs across 5 runs (temperature=1.0 produced 5 unique variants). Adding an explicit "Say 'I don't know' if unsure" instruction eliminated false-premise hallucinations.

Task 4: Solution Decision Framework & RAG Proposal

• Decision Matrix (solution_decision_table.pdf): Evaluates 5 business problems across latency, cost, and explainability—explicitly prohibiting AI for GST calculation and leave balance math, and enforcing human review for resume ranking, contract Q&A, and sales forecasting.
• Technical Proposal (contract_qa_proposal.pdf): Designs a Citation-Grounded RAG system for 60-page contracts targeting ≥92% Recall@5, ≥98% Faithfulness, and <4s latency over a 4-week build, paired with a 3-minute pitch answering "Why not just ask ChatGPT?"

Quickstart
pip install pandas numpy scikit-learn sentence-transformers python-dotenv weasyprint
bas
pip install pandas numpy scikit-learn sentence-transformers python-dotenv weasyprint
