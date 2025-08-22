## ECC_QA_RAG

This repository contains resources and experiments for Retrieval-Augmented Generation (RAG) applied to ECC QA tasks. 


- data/ : This folder contains the knowledge graphs, QA pairs, and supporting files. 
    - KGs/ 
        - kg1_AR, kg2_ECT, kg3_FR: Knowledge graphs created by previous work.
        - llm_kg_AR, llm_kg_ECT: Knowledge graphs created using LLM-based methods.
    - QA_pairs/  
        - aapl_qa/ : QA pairs derived from Apple earnings call transcripts.
        - whole_qa/ 
            - pure_qa/ : Raw QA pairs (no augmentation).
            - qa_with_extracted_kg1/ : QA pairs augmented with relevant terms retrieved from KG1.
            - qa_with_extracted_kg2/ : ... retrieved from KG2.
            - qa_with_extracted_kg3/ : ... retrieved from KG3.
    - financial_terms.txt: A list of financial terms used to support retrieval.

- embedding_search_result/ : Stores retrieval results using different embedding models.
    - aapl_qa/
        - Contains retrieval results from various embedding sizes/models.
        - Includes BM25-based and Qwen-based retrieval outputs.
        - Naming convention:
            - "com" = company-specific QA set.
            - "whole" = full QA set.
        - Dataset fields include: filename | question | answer | aapl_question | aapl_answer
        
- gen_answer/ : Generated answers with RAG assistance, using multiple LLMs (Gemini, GPT, LLaMA).
    - aapl_qa/ : Experiments on the Apple QA subset.
        - pure: Direct model-generated answers without RAG.
        - kg_rag: Answers with KG-assisted retrieval.
        - qa_rag: Answers with QA history-assisted retrieval.
        - gemini_grounding: Answers grounded with Gemini retrieval (can include news, reports, etc.). 

    - whole_qa/ : Experiments on the entire QA dataset, with results from three different KGs.
