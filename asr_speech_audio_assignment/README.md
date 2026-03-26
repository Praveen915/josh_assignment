# Hindi ASR Assignment Workspace

This project is organized question-wise under one repository.

## Directory Layout

- `q1_finetune_eval/` - Whisper-small fine-tuning and evaluation on FLEURS Hindi.
- `q2_cleanup_pipeline/` - post-ASR cleanup (number normalization + English word tagging).
- `q3_word_quality/` - unique-word spelling correctness classification.
- `q4_lattice_eval/` - lattice-based WER evaluation.
- `common/` - shared helpers (I/O, normalization, metrics).

## Input Data Mapping

- Q1 + Q2 source data: `d:/Josh_assignment/FT Data - data.csv`
- Q3 source data: `d:/Josh_assignment/Unique Words Data - Sheet1.csv`
- Q4 source data: `d:/Josh_assignment/Question 4 - Task.csv`

