# AWS Migration Assistant: A Retrieval-Augmented Generation (RAG) Project Using Amazon Bedrock

## 📌 Project Overview

This project demonstrates how to build a **knowledge-powered AI assistant** using **Retrieval-Augmented Generation (RAG)** with **Amazon Bedrock**.

The use case focuses on an **AWS Migration Initiative**, where organizations migrate on-premises applications and databases to the AWS Cloud while maintaining:

* Minimal downtime
* Strong security practices
* Cost optimization
* Access to up-to-date project knowledge

The assistant relies on a dataset containing:

* Internal project codes
* Leadership roles
* Repository information
* Project milestones
* Frequently Asked Questions (FAQs)

Instead of depending solely on the pre-trained knowledge of a Large Language Model (LLM), the solution retrieves relevant information from documents stored in **Amazon S3** and uses that context to generate accurate responses.

This approach significantly improves answer quality while reducing hallucinations.

---

## 🏗️ Solution Architecture

The RAG workflow consists of the following stages:

1. Documents are uploaded to Amazon S3.
2. Amazon Bedrock Knowledge Bases ingest the documents.
3. Documents are parsed and divided into chunks.
4. Text chunks are converted into embeddings using Amazon Titan.
5. Embeddings are stored in Amazon OpenSearch Serverless.
6. User queries retrieve relevant chunks from the knowledge base.
7. Amazon Bedrock generates grounded responses using retrieved context.

---
![alt text](<sns/Generated_Image.png>)

## 🔑 Key Technical Concepts

### 1. Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation (RAG) combines information retrieval with generative AI.

Instead of relying exclusively on an LLM's training data, RAG retrieves relevant documents from external knowledge sources before generating responses.

### Benefits

* Improves response accuracy
* Provides context-aware answers
* Uses the latest organizational knowledge
* Reduces hallucinations
* Eliminates the need for frequent model retraining

---

### 2. Tokens

A **token** is the basic unit of text processed by an AI model.

Tokens may represent:

* Entire words
* Parts of words
* Individual characters
* Punctuation marks

LLMs convert input and output text into tokens for processing.

---

### 3. Parsing Strategies

Parsing determines how Amazon Bedrock extracts information from source documents.

#### Default Parser *(Used in this project)*

* Extracts plain text from supported documents
* Ignores tables and images
* Most cost-effective option

#### Data Automation Parser

* Extracts text, tables, images, and charts
* Suitable for reports and complex documents

#### Foundation Models Parser

* Uses foundation models to understand relationships and context
* Ideal for legal, medical, and highly complex documents

---

### 4. Chunking Strategies

Chunking determines how documents are divided before being stored in the knowledge base.

#### Default Chunking *(Used in this project)*

* Automatically creates chunks of approximately 300 tokens

#### Fixed-Size Chunking

* Splits documents into predefined token sizes
* Example: 500 or 1,000 tokens

#### Hierarchical Chunking

* Organizes content into parent-child relationships
* Preserves document structure

#### Semantic Chunking

* Groups related content based on meaning and topic similarity

#### No Chunking

* Stores the entire document as a single block
* Useful when documents are already pre-segmented

---

### 5. Embeddings and Vector Stores

#### Embedding Model

This project uses **Amazon Titan Embeddings G1** to transform text chunks into numerical vector representations.

These embeddings capture semantic meaning, enabling similarity-based retrieval.

#### Vector Store

A vector database stores and searches embeddings efficiently.

This project uses **Amazon OpenSearch Serverless** as the vector store.

---

## 🛠️ Technologies Used

| Service                      | Purpose                                         |
| ---------------------------- | ----------------------------------------------- |
| Amazon Bedrock               | Knowledge Base creation and response generation |
| Amazon S3                    | Document storage                                |
| Amazon Titan Embeddings G1   | Embedding generation                            |
| Amazon OpenSearch Serverless | Vector database                                 |
| Amazon Nova Micro            | Response generation                             |
| AWS IAM                      | Access and permissions management               |

---

# 🚀 Deployment Steps

## Step 1: IAM Setup

> **Note:** Creating an Amazon Bedrock Knowledge Base is not supported using the root user.

1. Sign in to the AWS Management Console.
2. Navigate to **IAM**.
3. Create a new IAM user (for example, `rag-mig-2025-user`).
4. Enable AWS Management Console access.
5. Attach the `AdministratorAccess` policy.
6. Copy the sign-in URL.
7. Log in using the newly created IAM user.

---

## Step 2: Amazon S3 Configuration

1. Navigate to **Amazon S3**.
2. Create a new bucket in the **US East (N. Virginia)** region.
3. Upload the AWS Migration Initiative dataset to the bucket.

Example bucket name:

```text
rag-dataset-2025
```

---

## Step 3: Create the Bedrock Knowledge Base

1. Open **Amazon Bedrock**.
2. Navigate to **Knowledge Bases** under the **Build** section.
3. Click **Create**.
4. Select **Knowledge Base with Vector Store**.
5. Provide a name.

Example:

```text
MIG-25
```

6. Allow Bedrock to create a new service execution role automatically.
7. Under **Data Source**, select **Amazon S3**.
8. Specify the S3 URI of the uploaded dataset.
9. Choose:

   * Parser: **Default Parser**
   * Chunking Strategy: **Default Chunking**
   * Data Deletion Policy: **Retain**

---

## Step 4: Configure Storage and Embeddings

1. Select **Amazon Titan Embeddings G1**.
2. Keep the inference type set to **On-demand**.
3. Choose **Quick create a new vector store**.
4. Select **Amazon OpenSearch Serverless**.
5. Click **Create**.

> The setup process may take several minutes to complete.

---
![alt text](<sns/Screenshot 2026-06-16 at 3.52.39 PM.png>)
## Step 5: Test the Knowledge Base

### Synchronize the Data Source

1. Navigate to the **Data Source** section.
2. Select the S3 data source.
3. Click **Sync**.

### Configure Response Generation

1. Click **Test Knowledge Base**.
2. Under retrieval and response generation, select:

```text
Amazon Nova Micro
```

3. Apply the changes.

### Sample Queries

#### Query 1

**Prompt**

```text
What is our internal project code for the AWS migration?
```

**Expected Response**

```text
MIG 2025
```

---

#### Query 2

**Prompt**

```text
Who manages API documentation?
```

**Expected Response**

```text
Developer Experience Team
```
![alt text](<sns/Screenshot 2026-06-16 at 4.37.54 PM.png>)
---

### Keeping the Assistant Up-to-Date

As the project evolves, simply update the source documents stored in Amazon S3 and synchronize the knowledge base.

No model retraining is required.

---

## 🧹 Cleanup and Teardown

To avoid unnecessary AWS charges, perform the following cleanup steps.

### 1. Delete the Bedrock Knowledge Base

* Delete the Knowledge Base.
* Enable the option to delete associated vector data.

### 2. Delete OpenSearch Resources

Delete the following:

* OpenSearch Serverless collection
* Data access policies
* Encryption policies
* Network policies

### 3. Delete Amazon S3 Resources

* Delete all objects from the bucket.
* Delete the S3 bucket.

### 4. Delete IAM Resources

* Sign in using the root account.
* Delete the IAM user created for this project.

---
## 🏛️ Architecture Diagram

```mermaid
flowchart LR
    A["📄 AWS Migration Dataset<br/>(PDFs, FAQs, Project Documents)"]
    B["🪣 Amazon S3<br/>Document Storage"]
    C["🧠 Amazon Bedrock<br/>Knowledge Base"]
    D["✂️ Parsing & Chunking<br/>Default Parser<br/>Default Chunking"]
    E["🔢 Amazon Titan Embeddings G1<br/>Generate Vector Embeddings"]
    F["🔍 Amazon OpenSearch Serverless<br/>Vector Store"]
    G["💬 User Query"]
    H["🔎 Retrieve Relevant Chunks"]
    I["🤖 Amazon Nova Micro<br/>Response Generation"]
    J["✅ Grounded Response"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    G --> C
    C --> H
    H --> F
    F --> H
    H --> I
    I --> J
```

### Workflow Explanation

1. Project documents are uploaded to **Amazon S3**.
2. **Amazon Bedrock Knowledge Bases** ingest the documents.
3. The documents are parsed and divided into smaller chunks.
4. **Amazon Titan Embeddings G1** converts each chunk into vector embeddings.
5. The embeddings are stored in **Amazon OpenSearch Serverless**.
6. Users submit queries through the assistant.
7. The knowledge base retrieves the most relevant chunks from the vector store.
8. **Amazon Nova Micro** uses the retrieved context to generate accurate responses.
9. The user receives a grounded, context-aware answer based on organizational knowledge.


## ✅ Outcome

By implementing this solution, organizations can build a secure and scalable AI assistant capable of answering domain-specific questions using internal knowledge.

The architecture demonstrates how **Amazon Bedrock Knowledge Bases**, **Amazon Titan Embeddings**, and **Amazon OpenSearch Serverless** can be combined to create production-ready RAG applications that deliver accurate, contextual, and continuously updated responses without retraining foundation models.
