
# LLamaIndex

* [官方教程](https://docs.llamaindex.ai)
* [LLamaIndex + LLama.cpp](https://docs.llamaindex.ai/en/stable/examples/llm/llama_2_llama_cpp.html)

* [Multimodal Ollama Cookbook](https://docs.llamaindex.ai/en/stable/examples/multi_modal/ollama_cookbook/)


## Document and Node
* [Documents / Nodes](https://docs.llamaindex.ai/en/stable/module_guides/loading/documents_and_nodes/)

A Document is a generic container around any data source - for instance, a PDF, an API output, or retrieved data from a database.   

A Node represents a "chunk" of a source Document, whether that is a text chunk, an image, or other. Similar to Documents, they contain metadata and relationship information with other nodes.

Nodes are a first-class citizen in LlamaIndex. 

* [Document Management CRUD](https://docs.llamaindex.ai/en/stable/module_guides/indexing/document_management/)


* [Building Multi-Tenancy RAG System with LlamaIndex
](https://www.llamaindex.ai/blog/building-multi-tenancy-rag-system-with-llamaindex-0d6ab4e0c44b)



## Storing


* Document Store: raw documents and metadata  
* Index Store: indexed data for efficient querying  
* Vector Store: dense vector representations for similarity searches and vector-based operations

* [Vector Stores](https://docs.llamaindex.ai/en/stable/module_guides/storing/vector_stores/)

    * [Postgres Vector Store](https://docs.llamaindex.ai/en/stable/examples/vector_stores/postgres/)

* [Document Stores](https://docs.llamaindex.ai/en/stable/module_guides/storing/docstores/)
    * [Redis Document Store](https://docs.llamaindex.ai/en/stable/module_guides/storing/docstores/)

* [Index Stores](https://docs.llamaindex.ai/en/stable/module_guides/storing/index_stores/)


* [Chat Stores](https://docs.llamaindex.ai/en/stable/module_guides/storing/chat_stores/)

* [Key-Value Stores](https://docs.llamaindex.ai/en/stable/module_guides/storing/kv_stores/)


## Querying

* [Retrieve](https://docs.llamaindex.ai/en/stable/module_guides/querying/retriever/)


## Agent
* [Multi-Document Agents¶](https://docs.llamaindex.ai/en/stable/examples/agent/multi_document_agents/)