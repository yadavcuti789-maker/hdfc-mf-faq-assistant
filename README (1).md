# HDFC Mutual Fund FAQ Assistant (Prototype)

A lightweight, factual Retrieval-Augmented Generation (RAG) FAQ assistant for **HDFC Mutual Fund** scheme and investor disclosures.

The prototype answers factual questions using only public, official AMC, AMFI, and SEBI sources. Each response is limited to three sentences, includes one official source URL, and avoids investment advice and personally identifiable information (PII).

---

## 1. Project Scope

### Asset Management Company

- **AMC:** HDFC Asset Management Company (HDFC Mutual Fund)

### Schemes and Documents Covered

The intended document scope includes:

- HDFC Mutual Fund Scheme Information Documents (SIDs) and Key Information Memorandums (KIMs)
- Scheme categories such as:
  - Large Cap
  - Flexi Cap
  - ELSS Tax Saver
  - Mid Cap
  - Small Cap
- Investor FAQs
- Risk and liquidity disclosures, including Mid Cap and Small Cap stress-test disclosures
- Exit Load Addendums
- AMFI Investor Education resources, Knowledge Center, and regulatory FAQs

### Source Policy

- Uses public, official AMC, AMFI, and SEBI pages listed in `sources.csv`.
- Does not use third-party blogs or backend screenshots.
- Each answer must provide one verified official citation URL.

---

## 2. How to Run in Google Colab

No local development setup is required.

1. Open [Google Colab](https://colab.research.google.com/) and sign in with a Google account.
2. Select **File → Upload notebook**.
3. Upload `hdfc_mf_faq_assistant.ipynb`.
4. Select **Runtime → Run all** to:
   - Install the required dependencies.
   - Load the official source corpus.
   - Run the sample queries.
   - Export `sample_qa.csv`.
5. To launch the interactive interface:
   - Navigate to **Step 6** in the notebook.
   - Ensure the `demo.launch()` line is uncommented (remove the leading `#`, if present).
   - Run that cell.
   - Open the temporary `gradio.live` link printed by the cell, or use the embedded interface.
6. To download the output files:
   - In Colab, open the **Files** panel on the left.
   - Download `sample_qa.csv`.
   - Save the notebook using **File → Download → Download .ipynb**.

---

## 3. User Interface Disclaimer

The following disclaimer is used verbatim in the Gradio interface description:

> Welcome — ask factual scheme questions. Facts-only. No investment advice.

**Short disclaimer:** Facts-only. No investment advice.

---

## 4. Safety and Compliance Guardrails

### 4.1 PII Protection

The assistant automatically blocks queries containing patterns that may represent:

- PAN numbers
- Aadhaar-like 12-digit numbers
- Email addresses
- Mobile numbers
- Long account numbers

### 4.2 No Investment Advice or Return Claims

The assistant politely refuses requests involving:

- Whether a user should buy or sell a mutual fund scheme
- Personalized investment recommendations
- Return comparisons or claims intended to guide an investment decision

For these requests, the assistant directs users to official AMFI investor education resources.

### 4.3 Strict Grounding and Transparency

Every response must:

- Be grounded in the retrieved official source material.
- Contain no more than **three sentences**.
- Include exactly **one verified official citation URL**.
- End with a source freshness line in this format:

  `Last updated from sources: YYYY-MM-DD`

---

## 5. Technical Approach and Known Limitations

### 5.1 Retrieval Method

The prototype uses lightweight **TF-IDF vectorization and cosine similarity** to retrieve relevant source content.

**Limitation:** Keyword-based retrieval may fail to identify the best document when a question is heavily paraphrased or uses terminology that differs significantly from the source material.

### 5.2 Static Source Snapshot

The corpus is based on the official URLs included in `sources.csv`.

**Limitations:**

- The prototype does not fetch live NAV data.
- It does not provide real-time expense-ratio changes.
- It does not automatically capture daily scheme or disclosure updates.

Users should open the cited official document or page to verify the latest figures and disclosures.

### 5.3 Temporary Gradio Hosting

The interactive demo can be exposed through a temporary `gradio.live` share link.

**Limitations:**

- The link remains available only while the Colab session is running.
- The temporary share link expires after a limited period (up to one week, as applicable to the hosting session).

### 5.4 Source Expansion

The starter `sources.csv` contains **9 verified official AMC/AMFI URLs**.

The corpus can be expanded to approximately **15–25 official URLs** by adding relevant:

- Individual scheme factsheets
- Scheme-specific SIDs and KIMs
- Exit Load Addendums
- SEBI investor education and regulatory pages
- Additional AMFI investor education resources

All added URLs should be checked to ensure they are official and publicly accessible.

---

## 6. Submission Deliverables

| Deliverable | Description |
|---|---|
| `hdfc_mf_faq_assistant.ipynb` | Google Colab notebook containing the working prototype |
| `sources.csv` | List of verified public AMC/AMFI source URLs |
| `sample_qa.csv` | Sample queries, grounded answers, refusals, and citations |
| `README.md` | Project overview, setup instructions, scope, disclaimer, and known limitations |
| Demo video or live link | Demo video of no more than 3 minutes, or an active Gradio share link |

---

## 7. Important Usage Note

This prototype is intended for **factual information and investor education only**. It is not a substitute for the latest official scheme documents, regulatory disclosures, or professional financial advice. Users should verify time-sensitive information directly with HDFC Mutual Fund, AMFI, or SEBI.

---

## 8. Quick Project Summary

- **Project:** HDFC Mutual Fund FAQ Assistant
- **Type:** Lightweight RAG FAQ prototype
- **Interface:** Gradio
- **Execution environment:** Google Colab
- **Retrieval:** TF-IDF with cosine similarity
- **Knowledge sources:** Official HDFC AMC, AMFI, and SEBI public sources
- **Response limit:** Maximum 3 sentences
- **Citation requirement:** One official URL per answer
- **Safety:** PII blocking and refusal of investment-advice requests
