# Week 8 — Day 4: Text Preprocessing & Tokenization

## Goal
Build robust intuition for *text in the wild* by implementing preprocessing and tokenization from scratch:
- normalization (unicode, whitespace, casing)
- word-level tokenization (incl. punctuation)
- character-level tokenization
- a small **BPE-style** subword tokenizer

This is a framework-free lab designed to expose edge cases that show up in production and in interviews.

## Outcome
By the end you will be able to:
- Explain why preprocessing is data-dependent and task-dependent
- Implement safe normalization steps and reason about tradeoffs (e.g., lowercasing)
- Write a deterministic tokenizer with clear invariants
- Explain O(n) tokenization vs expensive regex pitfalls
- Implement and apply a toy BPE tokenizer

## How to Start
Open:
- `tok_student_lab.ipynb`

Run cells top-to-bottom.

## Lab Rules
- No hardcoding outputs.
- Deterministic seeds.
- Keep invariants explicit via `check()`.

## Out of Scope
- Full HuggingFace tokenizers
- WordPiece vs SentencePiece implementation details
- Training a full NLP model (next days)

## Notebook Rules
- Must run top-to-bottom.
- Do not rename notebooks.

## Dataset + Why
We use a small built-in corpus (a list of strings) to:
- avoid downloads
- focus on correctness and edge cases

---

## Sections / Tasks (Student Notebook)

### Section 0 — Normalization
- Implement `normalize_text()` using:
  - unicode normalization
  - lowercasing (optional)
  - whitespace collapse

### Section 1 — Word tokenization
- Implement `tokenize_words()` that:
  - keeps punctuation as separate tokens
  - preserves numbers
  - handles contractions reasonably

### Section 2 — Character tokenization
- Implement `tokenize_chars()` and `detokenize_chars()`.

### Section 3 — Subword tokenization (BPE-style)
- Implement:
  - `get_pair_counts()`
  - `merge_pair_in_word()`
  - `learn_bpe_merges()`
  - `bpe_encode_word()`

### Section 4 — Compare tokenizers
- Show how vocabulary size / OOV behavior differs for word vs char vs BPE.

---

## Checkpoint Questions
1. Why can aggressive normalization hurt downstream performance?
2. What are typical sources of tokenization bugs in production systems?
3. Why do subword tokenizers reduce OOV issues?
4. What is the time complexity of BPE training (high-level)?

## Interview Angles / Gotchas
- Unicode (accented characters, different quotes/dashes) can silently break equality checks.
- Tokenization must be deterministic.
- Avoid leaking validation/test data into tokenizer training.

## Submission Expectations
- Completed notebook
- Short answers to checkpoint questions

## Stretch Problems
- Add URL/email normalization.
- Add a simple `UNK` handling strategy for word tokenization.
- Measure token length distributions (avg, p95) for each tokenizer.
