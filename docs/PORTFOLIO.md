# PolicyLens: cited EU AI Act answers for AI vendors

PolicyLens is an open-source Python tool I built to answer one question: "What does the EU AI Act say about my AI product, and where does it say it?" The EU AI Act (Regulation (EU) 2024/1689) is the European Union's law for artificial intelligence systems. It is for AI software vendors, especially AI hiring and HR-tech companies, that must answer AI Act questionnaires from large European buyers. It reads the vendor's own documents and the law, then drafts answers in which every claim points to a source. With no evidence, it writes `[NEEDS INPUT]` instead of guessing. It runs fully offline; an optional large language model (LLM) only improves wording.

## The problem

When an AI vendor sells to a large European company, the buyer's procurement team often sends a due-diligence questionnaire before the deal closes. Typical questions are: Is your system high-risk under the AI Act? Do you keep technical documentation? How do humans oversee the system? How do you report serious incidents?

Answering takes days. Someone has to read a long legal text, find the right Articles, and match them to what the company actually does. A slow answer can stall a deal. A wrong answer, such as claiming a control the company does not have, creates legal risk. Hiring software is the clearest case: Annex III point 4(a) lists AI for "the recruitment or selection of natural persons" as high-risk, so HR-tech vendors get the hardest questions.

## The solution and how a user uses it

PolicyLens follows one core rule: **no claim without a citation.**

- Company facts come only from the vendor's own documents, cited as `[doc: file § n]`.
- Law facts come only from Article or Annex text that was retrieved from the Act.
- Missing evidence becomes `[NEEDS INPUT]`, never a guess.

How a vendor uses it:

1. Put your product documents (Markdown or text) in a folder.
2. Save the buyer's questionnaire as a `.md`, `.txt` or `.csv` file.
3. Run one command, or upload both in the web UI.
4. Get a risk classification with verbatim law quotes, a gap table, a cited draft for each question, and outlines for missing documents.
5. Fill in each `[NEEDS INPUT]`, have counsel review, and send.

## How it works

PolicyLens has six main parts that share one index of the law.

**1. Law index.** I extract the official PDF of the Act, clean off page headers and footers, and split it into 126 chunks: 113 Articles and 13 Annexes. The embedding model reads only about 512 tokens, so long chunks are split into 843 pieces that keep their parent Article number. Each piece becomes a 384-number vector from `BAAI/bge-small-en-v1.5`. Search mixes meaning similarity with a small keyword bonus. This retrieve-then-answer pattern is called RAG (retrieval-augmented generation). The index is built once and committed under `data/`.

**2. Classifier.** A rule-based first pass with 27 rules (`policylens/risk_rules.py`): 8 for Article 5 prohibited practices, 16 for Annex III high-risk areas, 2 for Article 50 transparency and 1 for general-purpose AI (GPAI). Each rule carries a verbatim law quote. Sentences saying what the product is *not* for are removed first. Semantic "near-miss" hints are shown but not charged by default.

**3. Evidence Pack** (`policylens/pack.py`). It checks the vendor's documents against 14 buyer-expected obligations, each tied to a real Article, and marks each Evidenced, Partial or Missing by keyword triage. For each question it gathers company passages and law excerpts, drafts an answer, and runs deterministic guards. It also writes "fix-first" blueprints, which are outlines for missing documents. An optional LLM only improves wording; the pack works without an API key.

**4. Evidence Tribunal** (`policylens/tribunal.py`). A deterministic checker built as a contest between roles. The **Prosecutor** files charges from the classifier. The **Defense** files motions for known exceptions: biometric verification, financial fraud detection, and medical or safety reasons. The **Auditor** drops any charge whose Article or quote is not in the Act. A final role (the Clerk in the code) labels rows VERIFIED, CHALLENGED or DROPPED and builds the verdict, with a confidence level, only from VERIFIED and CHALLENGED rows. It replaced an earlier free-form LLM agent.

**5. Code scanner** (`policylens/scanner.py`). Flags AI Act risk patterns in a repository, such as an emotion-recognition import or automatic rejection with no human step. Each finding has a file, line, Article and fix. It uses only the standard library, so a GitHub Action can run it with nothing installed.

**6. MCP server and web UI.** MCP (Model Context Protocol) is a standard way to give tools to AI editors such as Cursor and Claude. `policylens/mcp_server.py` exposes nine tools, including `search_law`, `classify_product` and `evidence_tribunal`. The Gradio UI (`policylens/ui.py`) has Evidence Pack, Evidence Tribunal and Classify tabs. There is also a landing page at `web/index.html` and a `Dockerfile`.

More recently I added a model-free proof gate (`policylens/proof.py`) that accepts an agent's finding only if its code quote and law quote really exist, plus a pull-request "legal drift" check (`policylens/drift.py`).

Evidence Pack data flow:

```text
vendor docs/ ──► passages ("file § n") ──┬──► classifier (27 rules + verbatim quotes)
                                         └──► gap analysis (14 obligations: Evidenced / Partial / Missing)
questionnaire ──► questions
                     │
   for each question ▼
   match obligation ──► company passages + law excerpts (from the law index)
                     ──► draft (LLM, or offline template)
                     ──► guards: missing-evidence, claim flags, citation check, doc-reference check
                     ──► status: ready | needs_input | review
                     ▼
   evidence_pack.md / .html / .json, gaps.csv, ai_act_position.md
```

## Key technical decisions and why

| Decision | Reason | Trade-off |
|---|---|---|
| Deterministic guards run *after* the LLM | LLMs invent claims. Plain code checks every citation, document reference and "we do not" sentence, whatever the model wrote. | More answers land in "review", so a human does more work. |
| Offline mode is a first-class path | Vendor documents can be sensitive. With `--no-llm` nothing leaves the machine. | Offline drafts are templates, not prose, and are never marked READY. |
| Replace the free-form agent with the Tribunal | A chatty agent produced confident claims I could not check. A fixed ledger of charges, defenses and audits can be tested. | Less flexible on unusual products. It only knows the patterns I encoded. |
| Conservative by design: it flags, it never clears | A false "you are fine" is the most harmful output a compliance tool can give. | Some false alarms, such as near-misses and cautions, that a person has to dismiss. |
| Rules with verbatim quotes, checked by evals | Every rule must quote text that is really in the Act, so a rule can never cite law that does not exist. | Keyword rules can miss unusual wording. |
| The proof gate stays model-free | An LLM must never decide whether a claim is grounded. | It checks that quotes exist, not that the reasoning is sound. |

## Safety and trust

The model is treated as untrusted. The no-guess rule is enforced in code, not only in the prompt:

- **Missing-obligation guard.** If no document supports the matched obligation, the answer is forced to include `[NEEDS INPUT]`, whatever the model said.
- **Citation check** (`policylens/laws.py`). Any cited Article that does not exist in the Act (for example "Article 999") is flagged. So is any real Article that was never shown to the model.
- **Document reference check.** Every `[doc: ...]` must be a passage the model was actually given.
- **Claim guards.** Negative claims ("we do not..."), forward promises ("we will...") and uncited "we/our" sentences are flagged for a human.
- **Status.** An answer is READY only if every check passes. Offline mode never produces READY.

I ran the offline suite (`evals/evidence.py`, which also runs `evals/gate.py`) on 7 December 2026: **164 of 164 checks passed**, with no API key. It covers the citation checker; that all 27 rule quotes exist in the Act; classification of 19 sample products plus false-positive and "never clear a real use" cases; gap detection, including hostile wording such as "no CE marking"; the offline pack; adversarial mock-model outputs (an invented logging claim, a fake Article 999, a negative claim, a fabricated document reference, an uncited company claim); detection of 7 planted code problems; the Tribunal and blueprints; and the proof gate and drift check.

## Problems I hit and how I fixed them

- **The model invented claims.** On the first live run it claimed technical documentation the sample company did not have, wrote "our system does not log events" and "we do not infer emotions" with no support, and made forward promises. Each now triggers a guard or review flag. This is also why I replaced the free-form agent with the Tribunal.
- **"ats" matched inside "chats".** The hiring rule looked for "ATS" (applicant tracking system). Without word boundaries, "a conversational agent that chats with customers" became high-risk hiring software. I changed it to `\bats\b` and added an eval for that sentence.
- **Gradio 6 moved `theme` and `css` to `launch()`.** My styling was silently ignored until I moved both into `demo.launch(...)`.
- **Dark mode made text unreadable.** My CSS keyed off a `dark` class on `<html>`, but Gradio puts it on `<body>`. The rules now use `body.dark` and `body:not(.dark)`.
- **Uncited "we" sentences passed as READY.** An answer could cite one document and add other unsourced company claims. A guard now flags any "we/our" sentence of five or more words without a `[doc: ...]` citation.
- **The company name came from the folder name.** A folder called `docs` produced a company called "Docs". The name now comes from the document title, with an eval.
- **A caution downgraded real charges.** The Tribunal's Article 6(3) caution weakened a clear hiring charge. Cautions are now advisory only.
- **The scanner flagged its own comments.** Scanning this repository gave 10 CRITICAL findings, 9 of them false. Detection now reads code (imports and syntax), not words in comments or strings.

## Results

These all ran on my machine on 7 December 2026:

- **Evals:** `python -m evals.evidence` printed `164/164 passed`.
- **Evidence Pack, offline, on the fictional "Acme Talent AI" (4 documents, 14 questions):** HIGH-RISK (Annex III point 4(a)) with verbatim quotes from Annex III and Article 6. Readiness: 6 Evidenced, 1 Partial, 7 Missing out of 14. Missing were Articles 9, 11, 12, 17, 43, 49 and 73 (risk management, technical documentation, logging, quality management, conformity assessment, registration, incident reporting). All 14 answers were `needs_input`, as expected offline.
- **Tribunal, "CV screening software for HR teams":** HIGH-RISK, high confidence. The Annex III 4(a) charge was VERIFIED; the Article 6(3) caution was shown but did not weaken it.
- **Tribunal, "Face recognition used to verify identity at login":** HIGH-RISK, medium confidence. The Annex III 1(a) charge was CHALLENGED by the verification defense.
- **Code scanner on `examples/sample_repo`:** 7 findings, each with file:line, Article and fix. The first is CRITICAL: Article 5, `app.py:4`, `from deepface import DeepFace`.

## Limits and what it is not

- It is **not legal advice**. Drafts need review by qualified counsel.
- The gap status is keyword-based triage. It is not a compliance finding.
- The classifier uses keyword rules plus near-miss hints. It can miss unusual wording, and it does not model every exception.
- Post-2024 dates depend on a Digital Omnibus note in `policylens/omnibus.py` that I have **not** verified against the Official Journal.
- The law text is the 2024 PDF. Later amendments are not in the index.
- The proof gate checks that quotes exist, not that a statement follows from them.
- **No real customer has used it yet.**

## Business status and next steps

My market check found that free EU AI Act risk checkers already exist (from the European Commission, the Future of Life Institute and TÜV SÜD), so classification alone is not a product. The paid pain is the buyer questionnaire. That is why the Evidence Pack is the core and hiring is the first niche. A web search reported that questionnaire-automation tools charge roughly $500 to $1,300 per month (for example, Wolfia from about $500 per month); I have not verified these prices.

Customer interviews are planned but **not yet run**: 15 founders, CTOs or product leads at AI hiring and HR-tech companies. The stop rule is set in advance: if fewer than 5 of the 15 have faced a real questionnaire, I stop.

Next, in order:

1. Run the 15 interviews (`docs/CUSTOMER_DISCOVERY.md`).
2. If they pass the stop rule, test PolicyLens on a real questionnaire with written consent.
3. Add a retry loop to drafting, so that a draft that fails a guard goes back to the model with the reason.
4. Deploy the web UI publicly.

## Tech stack

- Python 3.10+ (package version 0.3.0, Apache-2.0 license)
- sentence-transformers with `BAAI/bge-small-en-v1.5` (384-dimensional embeddings) and numpy
- pypdf for extracting the law PDF
- Gradio for the web UI
- MCP Python SDK for editor tools
- Optional LLM through an OpenAI-compatible client via OpenRouter, or the Anthropic SDK
- Docker, and a GitHub Action for the drift check

## How to run it

```bash
git clone https://github.com/bhushan-01/policylens.git && cd policylens
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e . --no-deps
cp .env.example .env          # optional: OPENROUTER_API_KEY or ANTHROPIC_API_KEY
```

```bash
make test           # 164 offline safety evals, no API key
make demo-offline   # Evidence Pack on the fictional sample company
make tribunal       # Evidence Tribunal on "CV screening software for HR teams"
make scan           # code scanner on examples/sample_repo
make ui             # Gradio web UI
make mcp            # MCP server over stdio
make docker         # build the container image
```

Direct use:

```bash
python -m policylens.pack --docs examples/sample_company --questionnaire examples/sample_questionnaire.md --no-llm
python -m policylens.tribunal "Talent acquisition ranking for applicants"
python -m policylens.scanner examples/sample_repo
```

## What I learned

- **Do not trust the model, check it.** Prompts reduce invented claims but do not stop them. Plain code after the model does.
- **Check data limits early.** 52 of the 126 law chunks were longer than the embedding model reads, so their endings were silently ignored until I split them.
- **Evals are the spec.** Every bug above became an eval, so it cannot come back quietly.
- **Small regex details matter.** One missing word boundary turned a chatbot into hiring software.
- **Validate demand before building more.** The code was the easy part. Finding people who feel the pain is the real test.

## Links

- GitHub repository: https://github.com/bhushan-01/policylens
- Landing page: [`web/index.html`](https://github.com/bhushan-01/policylens/blob/main/web/index.html). Open it locally in a browser.
- Documentation folder: [`docs/`](https://github.com/bhushan-01/policylens/tree/main/docs). Start with `ARCHITECTURE.md` and `SAFETY_AND_LIMITS.md`.
