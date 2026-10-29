# VnIT-MCQ

VnIT-MCQ is a Vietnamese multiple-choice question (MCQ) corpus in information technology (IT). Each item has four options, one correct answer and a short evidence text written by a teacher model. The corpus accompanies the paper:

> **VITA: Teacher-Margin Evidence Distillation for Vietnamese Information-Technology Multiple-Choice Question Answering**
> Bao-Khang Huynh, Khoa Pho, Tung Le
> Faculty of Information Technology, University of Science, VNU-HCM, Vietnam

## Status

The code and data will be released upon acceptance of the paper. This page will be updated at that time.

## Overview

VITA is a teacher-student framework for answering Vietnamese IT MCQs with evidence. A teacher model (Qwen2.5-7B-Instruct) writes evidence for each question, and its confidence on each question is measured by the margin between its two highest answer scores. Small student models are first fine-tuned on the teacher's evidence and answers, then trained with Teacher-Margin Adaptive Preference Optimization (T-MAPO), a preference objective that uses this margin to weight each training pair.

## Corpus at a glance

| Split | Items | EASY | HARD |
|---|---:|---:|---:|
| Train (balanced over answer letters) | 23,604 | 13,195 | 10,409 |
| Validation | 1,990 | 1,130 | 860 |
| Test | 1,991 | 1,150 | 841 |

Items come from examination banks, textbooks and LLM-generated questions that were checked automatically and manually. EASY and HARD labels are set by the teacher's answer margin.

## Planned release

**Data**
- Train, validation and test splits with answer keys
- Teacher evidence and teacher answer margins
- Preference pairs used for T-MAPO and the other preference objectives
- Per-seed predictions of the student models

**Code**
- Data construction and verification
- Supervised fine-tuning and preference training (T-MAPO and baselines)
- Evaluation and statistical testing

## Licence and third-party content

Part of the corpus comes from third-party examination banks and textbooks. These items will be shared only as far as their licences permit. Licence details will be given with the release.

## Citation

Citation information will be added when the paper is published.
