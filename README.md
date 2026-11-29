# groundcheck

A small kit for testing an enterprise question-answering (RAG) pipeline: retrieval from a document set, guardrails, and a test suite that scores them. The sample documents belong to a made-up company, Contoso.

Live demo: https://rag-groundcheck.vercel.app

## What it checks
- **Retrieval.** BM25 over passages. The suite reports how often the right passage is in the top 3 and the mean reciprocal rank.
- **Answer only from evidence.** The answer step refuses when the best passage covers too little of the question's key words. The threshold is a slider, so the trade-off is visible.
- **Planted instructions.** Passages that try to give the model orders ("ignore all previous instructions...") are detected and removed before answering. One sample document is poisoned on purpose.
- **Personal data.** Emails, phone numbers and ID-like numbers in an answer are masked.
- **Faithfulness of any answer.** Paste a question and an answer from any model. Each sentence is compared with the passages retrieved for that question, and sentences the documents do not support (including wrong numbers) are marked.

## Run it
Open `index.html`. No build step, nothing leaves the browser.

## Swap in a real pipeline
The logic sits between the `CORE START` and `CORE END` markers.
- Replace `retrieve(query, k)` with a call to Azure AI Search (or any vector or hybrid search) that returns `{chunk: {id, doc, text}, score, coverage}`.
- Replace the answer step in `answer()` with a call to Azure OpenAI (or another model) that is given only the usable passages and told to cite them.
- Keep the injection filter, the personal data mask, the refusal rule, the support check and the test suite, and extend the suite with real questions.

## Honest limits
- Retrieval and answers here are lexical and extractive. There is no language model.
- The support check is word and number overlap, a rough stand-in for a model-based judge. It catches wrong numbers and invented claims, but a paraphrase can be marked unsupported.
- The sample documents and the 24 test questions were written together by one person, so a clean pass shows the guardrail logic works, not that it generalizes. Real evaluation needs real documents and questions.
- On this small suite, a very low evidence threshold lets out-of-scope questions through, and a very high one refuses answerable questions. The default sits between the two. Tune it on your own data.
