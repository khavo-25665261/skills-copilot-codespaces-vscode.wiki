```mermaid
flowchart TB
  subgraph Users
    Dev[Developer]
    Lead[Tech Lead]
  end

  subgraph Portal["Internal Portal (Repo Catalog + Docs)"]
    PAPI[Portal API]
  end

  subgraph AWS["AWS Account"]
    direction TB

    subgraph Ingest["Ingestion & Sync"]
      EB[EventBridge Schedule]
      PS[Lambda: portal_sync]
      DDB[(DynamoDB: RepoRegistry)]
      S3[(S3: Source Documents)]
      SI[Lambda: start_ingestion]
    end

    subgraph Vector["Vector Storage"]
      VB[(S3 Vectors: VectorBucket)]
      VI[(S3 Vectors: Index)]
    end

    subgraph Bedrock["Amazon Bedrock"]
      KB[Knowledge Base]
      RAG[RetrieveAndGenerate]
    end

    subgraph API["App API"]
      APIGW[API Gateway HTTP API + JWT Authorizer]
      CHAT[Lambda: chat_api]
      COG[Cognito User Pool]
    end

    subgraph UI["Chat UI"]
      WEB[React Web App]
    end

    EB --> PS
    PS --> DDB
    PS --> S3
    S3 --> SI
    SI --> KB
    KB --> VB
    KB --> VI
    CHAT --> RAG
    RAG --> KB
    APIGW --> CHAT
    COG --> APIGW
    WEB --> APIGW
  end

  Dev --> WEB
  Lead --> WEB
  PS -->|List repos & download docs| PAPI
```