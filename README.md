# DataCite: LLM-based classifier to identify papers whose primary citation impact is via data reuse

DataCite is a tool designed to identify research papers where the primary scientific contribution and citation impact are driven by data reuse rather than traditional analysis. This repository contains the code and models used to classify these papers.

## Overview
This project uses fine-tuned LLMs (Large Language Models) like SciBERT and BioLinkBERT to classify papers based on their metadata and abstracts. It specifically targets edge cases where traditional models might fail, such as genomics consortia and cohort profiles.

## Key Features
- **Multiple Model Support**: Includes SciBERT, PubMedBERT, and BioLinkBERT.
- **Improved Edge Case Handling**: Uses oversampled edge cases and lower learning rates to improve accuracy on difficult-to-classify papers.
- **Overfitting Prevention**: Implements label smoothing and weight decay.
- **Efficient Training**: Supports FP16 mixed precision for faster training on GPUs.

## Contents
- `data-paper-classification-with-scibert.ipynb`: Main Jupyter notebook for training and evaluation.

## Getting Started
To run the classification, follow the instructions in the `data-paper-classification-with-scibert.ipynb` notebook.

## Outputs
- `metadata.json`: Training configurations and results.
- `edge_case_results.csv`: Detailed results for edge case analysis.
- `predictions.csv`: Predictions for the validation and test sets.
