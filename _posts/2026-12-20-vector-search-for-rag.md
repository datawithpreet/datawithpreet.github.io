---
layout: daily-post
title: "Vector search for RAG: the index is not the hard part"
description: "Vector search for RAG on Databricks: Delta Sync indexes, chunking, metadata filters, and why retrieval quality, not the model, decides whether answers are right."
date: 2026-12-20
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Vector search for RAG: the index is not the hard part

Picture a team building a question-answering assistant over its own documents.

The demo works in an afternoon. Documents go in, a question comes back with a sensible answer, everyone is impressed. Then real users arrive with real questions, and the answers turn vague, outdated, or confidently wrong.

The team blames the language model. Usually the model is innocent. It answered from whatever passages retrieval handed it, and retrieval handed it the wrong passages.

That is the part people skip. In RAG, vector search is not a storage detail. It is the part that decides what the model is allowed to know.

![diagram 65-1](/assets/img/databricks-edu-series/diagram-65-1-rag-flow.svg)

Start with the basic idea, because it is genuinely simple.

An embedding model turns a piece of text into a list of numbers, called a vector. Text with similar meaning gets vectors that sit close together, even when the words are different.

So "how do I reset my password" and "I forgot my login details" can land near each other, while a passage about invoice payments lands far away. That is the whole trick. Meaning becomes distance.

Vector search is then just nearest-neighbour search. Embed the question the same way, find the stored vectors closest to it, and return the passages they came from. Those passages go into the prompt, and the model writes an answer grounded in them.

On Databricks this is a managed service, now called AI Search and formerly Vector Search. You get an endpoint, which is the compute that serves indexes, and an index, which holds the embeddings plus metadata and answers the queries.

The important design choice is how the index stays in sync with your documents.

A Delta Sync index watches a source Delta table and updates itself as that table changes. Databricks can compute the embeddings for you from a text column, or you can compute them yourself and store them in the table.

A Direct Vector Access index is the manual option. You push vectors in and update them yourself through the API or SDK. More control, and every update is now your job to remember.

For most teams, Delta Sync is the boring correct answer. Documents land in a Delta table through a normal pipeline, and the index follows. Nobody writes a separate sync job that quietly falls behind.

Here is the shape of creating one with managed embeddings.

```python
from databricks.vector_search.client import VectorSearchClient

client = VectorSearchClient()

index = client.create_delta_sync_index(
    endpoint_name="rag_endpoint",
    index_name="main.rag.document_index",
    source_table_name="main.rag.documents",
    pipeline_type="TRIGGERED",
    primary_key="chunk_id",
    embedding_source_column="chunk_text",
    embedding_model_endpoint_name="databricks-bge-large-en",
)
```

And here is querying it at answer time.

```python
results = index.similarity_search(
    query_text="How do I reset my password?",
    columns=["chunk_id", "chunk_text", "source_doc"],
    num_results=5,
)
```

Notice what is not in that code. There is no chunking logic, no document parsing, no decision about what a passage even is. The index happily embeds whatever rows you give it, good or bad.

That is where RAG systems actually succeed or fail.

![diagram 65-2](/assets/img/databricks-edu-series/diagram-65-2-chunking.svg)

Chunking is the unglamorous decision that decides answer quality.

Feed the index whole documents and each vector becomes an average of everything in the document. A long policy document about ten topics matches every question a little and no question well.

Cut documents into tiny fragments and each chunk loses its context. A chunk that says "the limit is 30 days" is useless if the sentence naming what the limit applies to ended up in the previous chunk.

The practical middle is chunks that carry one complete idea, with enough surrounding context to stand alone. Headings help. So does keeping the source document, section, and date as metadata columns you can filter and cite.

Metadata is the second thing teams underuse. Similarity alone returns passages that sound relevant. Filters return passages that are allowed to be relevant.

A question about a current policy should not retrieve last year's version because it phrased things similarly. A user in one department should not retrieve another department's restricted documents because the vectors were close.

Filters on metadata columns handle both cases, and they run as part of the search, not as an afterthought you bolt on in application code.

The third trap is mixing embedding models. Vectors from one model and vectors from another live in different spaces. Distances between them mean nothing.

So if you change the embedding model, you re-embed everything. Queries and documents must always come from the same model, or your nearest neighbours are nearest by accident.

Hybrid search exists for a related reason. Pure vector search is good at meaning and sometimes bad at exact terms, like product codes, error messages, or names. Combining keyword search with vector search covers both, and Databricks supports that hybrid mode on its indexes.

A few practical rules help teams get this right.

- Chunk for meaning, not for a fixed character count. One complete idea per chunk, with its heading and context attached, beats uniform slices.

- Keep metadata you will filter and cite. Source document, section, date, and access group belong in the table from day one, not added after the first wrong answer.

- Use Delta Sync unless you have a real reason not to. A source Delta table plus automatic sync removes an entire class of stale-index bugs.

- Treat an embedding model change as a full rebuild. Re-embed the documents, rebuild the index, and never query across models.

- Filter before you trust similarity. Current versions only, permitted documents only, then let distance rank what remains.

- Test retrieval on its own. Before judging final answers, check whether the right passages come back for questions you already know the answer to.

![diagram 65-3](/assets/img/databricks-edu-series/diagram-65-3-rules.svg)

That last rule deserves emphasis, because it changes how you debug.

When an answer is wrong, do not start by swapping the language model. Print the retrieved passages first. If the right passage is not there, no model can cite it, and the bug is in chunking, metadata, filters, or the embedding model.

If the right passage is there and the answer is still wrong, then it is a prompting or model problem. That split saves teams weeks of guessing.

The honest summary is simple. Vector search on Databricks gives you a governed index that syncs from your Delta tables and answers nearest-neighbour queries fast. That part is solved.

What is not solved for you is what goes into the index. Chunking, metadata, freshness, and access filters decide whether retrieval returns the passage that answers the question or five passages that merely sound like it.

So before your team tunes the model again, ask the plain question.

For your ten most common questions, does retrieval actually return the right passages, and have you looked?
