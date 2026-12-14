# Hi, I'm Mohsen Mohammadian 👋

**Senior Full Stack AI/ML Engineer** in finance, banking and insurance · Jersey City, NJ

I build production generative AI systems for regulated industries: agentic workflows, RAG, document intelligence and the full-stack apps around them. I have 13+ years of experience shipping enterprise software, from .NET and Angular to LLM agents on AWS and Azure.

### What I work on
- **Agentic systems:** LangGraph multi-agent orchestration, memory and state, human-in-the-loop guardrails, MCP servers
- **RAG at scale:** ingestion, chunking, hybrid search and reranking over 100K+ documents
- **LLM evaluation:** task-level and end-to-end evals, LLM-as-judge, regression gates in CI/CD
- **Secure GenAI in regulated environments:** OAuth 2.0, encryption, audit trails, compliance controls
- **Full stack:** Python/FastAPI, C#/ASP.NET Core (.NET 10), Angular 20

### Featured projects

**[Enterprise Search and Advanced RAG](https://github.com/msnmhdn1127/enterprise-search-and-advanced-rag)**: an enterprise knowledge assistant that answers questions over documents, Jira tickets, Confluence pages, Slack threads, email and SharePoint, with numbered citations to the source passages. Retrieval combines dense vectors (Qdrant or pgvector) and BM25 (Elasticsearch) with RRF fusion, query rewriting and cross-encoder reranking, and every query enforces document-level access control inside the search engine. A FastAPI backend with JWT roles, an Angular streaming chat UI, a Redis answer cache and OpenTelemetry/Langfuse tracing round it out, and a benchmark harness scores each configuration with Recall@K, MRR, NDCG, RAGAS and DeepEval.

![Enterprise Search: documents page](images/enterprise-search-documents.png)

![Enterprise Search: answering handbook questions with cited sources](images/enterprise-search-ask.png)

**[Enterprise AI Document Intelligence](https://github.com/msnmhdn1127/ai-document-intelligence)**: turns contracts, invoices and insurance forms into validated, structured data with OCR plus Claude multimodal extraction. It includes confidence scoring, grounding-based hallucination checks, human-in-the-loop review, an Angular dashboard, Docker/Azure deployment and a CUAD benchmark comparing OCR and multimodal extraction.

**[Conversation Intelligence Platform](https://github.com/msnmhdn1127/Conversation-Intelligence-Platform)**: turns recorded business meetings into speaker-labelled transcripts and actionable insights. Faster-Whisper transcribes the audio and pyannote separates the speakers, then Claude writes the summary and pulls out decisions and action items with owners and deadlines, which export as PDF or Word minutes. A FastAPI backend with a Redis job queue and worker, PostgreSQL with pgvector and an Angular app run the pipeline, and every stage is evaluated on the AMI Meeting Corpus with WER, CER, DER, real-time factor and action-item and decision F1.

![Conversation Intelligence: meeting list](images/conversation-intelligence-meetings.png)

![Conversation Intelligence: meeting detail with insights and transcript](images/conversation-intelligence-meeting-detail.png)

### Tech stack
`Python` `FastAPI` `LangGraph` `PyTorch` `scikit-learn` `C#` `ASP.NET Core` `Angular` `TypeScript` `AWS Bedrock` `SageMaker` `Azure` `Docker` `SQL Server` `Oracle`
LLM providers: `Anthropic Claude` `Amazon Bedrock`

### Connect
[LinkedIn](https://www.linkedin.com/in/msn-mhdn/)
