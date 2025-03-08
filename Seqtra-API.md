# Seqtra

## Overview 
Retrieval Augmented Generation (RAG) combats LLM hallucination by enriching model responses with relevant external knowledge. This approach works by using the user's query to search knowledge repositories (including traditional databases, vector databases, or graph databases) for pertinent information chunks. These retrieved pieces serve as contextual grounding that the LLM incorporates when generating answers.
Since the LLM treats this retrieved context as authoritative, ensuring its accuracy and completeness is crucial. While structured tabular data generally provides complete information within individual rows, the greater challenge lies in transforming unstructured information into structured formats that facilitate more precise and comprehensive retrieval.

One approach to data storage involves maintaining content in its raw format—essentially as collections of text files—and then feeding entire file contents to the LLM as context for answering queries. However, this method encounters a significant limitation known as the "Lost in the Middle" phenomenon, where LLMs struggle to effectively utilize information embedded deep within lengthy contexts. Research has demonstrated that performance peaks when relevant information appears either at the beginning or end of extended contexts, with middle-positioned details often overlooked or underutilized.
This limitation necessitates developing more sophisticated data partitioning strategies that enable targeted retrieval of only the most pertinent information segments. Rather than overwhelming the LLM with excessive context, these approaches aim to extract and present precisely the information needed to address specific queries.

## Seqtra API Solution

One way to conceptualize this challenge is to view the unstructured text repository as divisible into segments, each capable of answering particular questions. These questions naturally arrange themselves into a hierarchical structure based on their specificity level – ranging from broad, overarching inquiries at the top to highly specific questions at lower levels. This hierarchical organization creates a framework where general questions branch downward into increasingly detailed and specialized sub-questions.

![Hierarchical Chunking](https://drive.google.com/file/d/1T-jLwug3NAuV5ttn8pjrrIwd3RWjEtwe/view?usp=sharing)

## Benchmarks

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-bff5a4ed-7fff-8299-0577-fca64125c4c4"><div dir="ltr" style="margin-left:0pt;" align="left">
Query type ⬇️\ mAP@k ➡️ | mAP@2 | mAP@5 | mAP@10
-- | -- | -- | --



compositional | 0.202 | 0.293 | 0.357
inference | 0.083 | 0.244 | 0.334
Total | 0.162 | 0.289 | 0.372
Method: Chunking by Seqtra (Ours)
bridge_comparison | 0.699 | 0.650 | 0.763
comparison | 0.531 | 0.662 | 0.728
compositional | 0.714 | 0.801 | 0.836
inference | 0.708 | 0.769 | 0.790
Total | 0.663 | 0.720 | 0.779

</div></b>
