# Clinical NER: Fine-Tuning Mistral-7B for Structured Medical Extraction

This repository contains  the Natural Language Understanding (NLU) course. The project focuses on transforming **Mistral-7B-Instruct** into a high-precision Clinical Named Entity Recognition (NER) system using **QLoRA**.

## Project Overview
The primary goal is to adapt a general-purpose Large Language Model (LLM) to reliably extract clinical entities (Diseases) and output them in a strictly formatted **JSON structure**.


## Dataset
We utilized the **NCBI Disease Dataset**, which consists of 793 PubMed abstracts annotated for disease mentions.
* **Source:** [NCBI Disease Dataset Repository](https://github.com/cambridgeltl/MTL-Bioinformatics-2016)
* **Pre-processing:** Token-level IOB annotations were converted into Instruction-Input-Output templates to facilitate generative fine-tuning.

## Technical Specifications
* **Base Model:** Mistral-7B-Instruct-v0.2
* **Fine-tuning Technique:** LoRA (Rank 32, Alpha 64) with 4-bit NormalFloat (NF4) quantization.
* **Infrastructure:** Developed and trained using Kaggle's NVIDIA T4 GPUs.

## Key Deliverables
* **`clinical-ner-mistral-lora.ipynb`**: The complete training and evaluation pipeline.
* **`Presentation.pptx`**: Detailed slides covering the project vision, methodology, and results.

## Performance Highlights
* Successfully reduced training loss from **1.61 to 0.26**.
* Enforced valid JSON output schema, eliminating conversational noise from the model's responses.
* Conducted an **Ablation Study** to compare different LoRA ranks (r=8, 16, 32), finding r=32 to be optimal for this task.
