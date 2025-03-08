# Seqtra

## Overview 
Retrieval Augmented Generation (RAG) combats LLM hallucination by enriching model responses with relevant external knowledge. This approach works by using the user's query to search knowledge repositories (including traditional databases, vector databases, or graph databases) for pertinent information chunks. These retrieved pieces serve as contextual grounding that the LLM incorporates when generating answers.
Since the LLM treats this retrieved context as authoritative, ensuring its accuracy and completeness is crucial. While structured tabular data generally provides complete information within individual rows, the greater challenge lies in transforming unstructured information into structured formats that facilitate more precise and comprehensive retrieval.

One approach to data storage involves maintaining content in its raw format—essentially as collections of text files—and then feeding entire file contents to the LLM as context for answering queries. However, this method encounters a significant limitation known as the "Lost in the Middle" phenomenon, where LLMs struggle to effectively utilize information embedded deep within lengthy contexts. Research has demonstrated that performance peaks when relevant information appears either at the beginning or end of extended contexts, with middle-positioned details often overlooked or underutilized.
This limitation necessitates developing more sophisticated data partitioning strategies that enable targeted retrieval of only the most pertinent information segments. Rather than overwhelming the LLM with excessive context, these approaches aim to extract and present precisely the information needed to address specific queries.

## Seqtra API Solution

One way to conceptualize this challenge is to view the unstructured text repository as divisible into segments, each capable of answering particular questions. These questions naturally arrange themselves into a hierarchical structure based on their specificity level – ranging from broad, overarching inquiries at the top to highly specific questions at lower levels. This hierarchical organization creates a framework where general questions branch downward into increasingly detailed and specialized sub-questions.

![Seqtra Hierarchical Chunking](https://github.com/user-attachments/assets/8ffed4ba-19c5-4b5b-8361-b58127000248)

## Benchmarks

<img width="602" alt="Screenshot 2025-03-08 at 14 10 32" src="https://github.com/user-attachments/assets/4c294b71-4e6b-4570-90b4-5a9b99091ac5" />



