# Execution Plan (Question-wise)

## Phase 0 - Project Setup
- [ ] Create and verify question-wise directory structure.
- [ ] Add requirements and environment setup notes.
- [ ] Add shared helper modules in `common/`.

## Phase 1 - Q1 (Fine-tune + Evaluate)
- [ ] Parse `FT Data - data.csv` and validate required columns.
- [ ] Download audio/transcription JSON files and cache locally.
- [ ] Extract transcript text robustly from transcription JSON.
- [ ] Build train/validation datasets.
- [ ] Run baseline inference with pretrained `whisper-small`.
- [ ] Fine-tune `whisper-small` on FT data.
- [ ] Evaluate baseline and fine-tuned models on FLEURS Hindi test.
- [ ] Produce structured WER comparison table.
- [ ] Sample at least 25 non-cherry-picked errors (stratified by severity).
- [ ] Build error taxonomy with 3-5 examples per category.
- [ ] Identify top 3 frequent error types and propose actionable fixes.
- [ ] Implement at least one fix and produce before/after targeted results.

## Phase 2 - Q2 (Cleanup Pipeline)
- [ ] Generate raw ASR outputs from pretrained `whisper-small` on FT data.
- [ ] Pair raw output with human reference transcripts.
- [ ] Implement number normalization (simple + compound + edge cases).
- [ ] Implement English-word detection/tagging in transcript output.
- [ ] Measure where cleanup helps and where it hurts.
- [ ] Document 4-5 successful conversions and 2-3 tricky edge-case judgments.

## Phase 3 - Q3 (Word Correctness)
- [ ] Load `Unique Words Data - Sheet1.csv`.
- [ ] Normalize forms (Unicode/Devanagari consistency).
- [ ] Classify each word as correct/incorrect with confidence + reason.
- [ ] Produce required 2-column deliverable (word + label).
- [ ] Review 40-50 low-confidence words and report right vs wrong.
- [ ] Document 1-2 unreliable word categories and why they fail.

## Phase 4 - Q4 (Lattice WER)
- [ ] Load `Question 4 - Task.csv` and identify model output columns.
- [ ] Build alignment strategy (word-level first).
- [ ] Construct lattice bins from model alternatives + human reference.
- [ ] Implement trust-agreement-over-reference rule.
- [ ] Compute standard WER and lattice-based WER per model.
- [ ] Show which models improved unfair penalties and which stayed unchanged.

## Deliverables Checklist
- [ ] Q1 report and artifacts (WER table, sampled errors, taxonomy, fix impact).
- [ ] Q2 pipeline outputs and edge-case writeup.
- [ ] Q3 labeled sheet-ready CSV and low-confidence audit.
- [ ] Q4 method note + WER comparison table.

