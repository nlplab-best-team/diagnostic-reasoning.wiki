# Research Roadmap

## Goals
1. Construct an history taking system with LLMs.
2. Improve diagnostic reasoning with differential diagnosis-inspired CoTs.

## System Overview
* Initial patient information →  History taking → Full evidence → Differential diagnosis
  - History taking
    * A process for collecting evidence.
    * An interaction (i.e., QA session) between a doctor model and a patient model.

## Evaluation
Evaluation metrics of how well a history taking system performs:
* Automatic evaluation
  - Final diagnosis (diagnoses)
    * In order for the final diagnosis to be good, the system has to possess the following abilities:
      1. Able to collect important and comprehensive clinical findings given the chief complaint(s)
      2. Able to formulate the final impression based on the collected clinical findings
* `todo` Human evaluation

## Experiment Setup
1. Sample size: 5 (sanity check) -> 100 (preliminary) -> ? (depending on previous results)
2. Groups: baseline vs. reasoning (findings review + DDx) (optionally vs. only findings review)
3. Patient simulator: act based on a one-shot exemplar and the current patient profile
4. Doctor model
   1. Instruction: collect clinical findings and inform the final diagnosis vs. review findings, formulate DDx, collect clinical findings, and inform the final diagnosis
5. Dialogue setup
   1. Maximum number of turns: 8 (ask) + 1 (inform)

## Dataset
* DDXPlus
  - This dataset contains the final differential diagnosis for each patient
  - `todo` How to select a subset for preliminary experiments?

## Leverage LLM’s in-context learning ability to construct the doctor model and the patient model.
* `todo` How to construct prompts ?
  - For doctor model
  - For patient model

* `potential issue` Mismatch between DDXPlus gt label set and model generated prediction.
  - For doctor model
  - For patient model