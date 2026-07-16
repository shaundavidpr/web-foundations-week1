# Understand RAG (Retrieval-Augmented Generation) fundamentals

- It's a way to make an AI chatbot answer questions using your own documents whereas in a regular LLM it just gives what it memorized during training and if you ask it something it doesn't know, it might just make up a confident-sounding but wrong answer.
- RAG can fail if retrieval pulls the wrong or incomplete chunks and the LLM ignores the given context and hallucinates anyway or the source documents themselves are outdated or poorly parsed and the link chain breaks the final answer.
- RAG works best when you have a large frequently changing knowledge base and need grounded citable answers from data the model wasn't trained on.   
- Fine-tuning is better when you want to change the model's behavior, tone or output style rather than adding new data.


## RAG PIPELINE

```mermaid
flowchart LR
    A1["DATA"] --> B1["CHUNKING"] --> C1["EMBEDDING MODEL"] --> D1["VECTOR STORE"]
    A2["QUERY"] --> B2["PROMPT + RESPONSE"] --> C2["LLM"] --> D2["RESPONSE"]
    D1 <--> B2
```

## Embedding
- An embedding model takes a chunk of text and converts it into a vector which is a long list of numbers that represents the semantic meaning of that text.

## Chunking
- Chunking in RAG is the process of breaking large documents into smaller pieces before embedding them, since you can't embed a large document as one vector.

## Vector Database
- A vector database is where all the embedded chunks get stored so they can be searched by meaning instead of by keyword.
- It does a different kind of search called similarity search nearest neighbor search rather than like other databases that search the specific item.

## Top-k retrieval
- Top-K retrieval is the step where the system picks the K most similar chunks where k is the value which you give to the user's query from the vector database, instead of returning everything.

## Citation / Grounding
- This is what makes an LLM's answer trustworthy in RAG, it means the response is tied back to the actual retrieved source chunks  instead of the LLM just generating an answer from its own knowledge.
- The LLM tags which chunk supported each part of the answer so the user can trace it back to the source.

