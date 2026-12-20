# SBI Mutual Fund FAQ Assistant

## Project Overview

The SBI Mutual Fund FAQ Assistant is a facts-only AI-powered application that answers factual questions about four SBI Mutual Fund schemes using official scheme documents.

The project uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from official documents and generate concise answers with source references.

## Supported Schemes

1. SBI Large Cap Fund
2. SBI Flexicap Fund
3. SBI ELSS Tax Saver Fund
4. SBI Midcap Fund

## Live Prototype

[Open the SBI Mutual Fund FAQ Assistant](https://sbi-mf-guide--4hiujqpk.preview.emergentagent.com/)

## Technology Stack

- Frontend: React, TypeScript
- Backend: Supabase Edge Functions
- Database: Supabase PostgreSQL
- Vector search: pgvector
- Embedding model: sentence-transformers/all-MiniLM-L6-v2
- Language model: Google Gemini 3.5 Flash Lite

## Knowledge Base

The knowledge base contains 12 official scheme documents, including:

- Key Information Memorandums (KIM)
- Scheme Information Documents (SID)
- Scheme factsheets

These documents are divided into 337 text chunks and indexed with 384-dimensional embeddings for semantic retrieval.

## Key Capabilities

- Answers factual questions about supported schemes.
- Retrieves relevant passages from official documents.
- Displays source document names, PDF page references and source links.
- Displays the last verification date recorded in the source tracker.
- Limits answers to information available in the knowledge base.

## Safety and Limitations

The assistant is designed for factual information only.

It does not provide:
- Investment recommendations
- Return predictions
- Portfolio advice
- Tax or legal advice

If the available documents do not contain the requested information, the assistant should say so rather than invent an answer.

## Testing

The application has been evaluated using five test cases covering exit loads, minimum investment, ELSS lock-in and investment recommendation requests.

Detailed test results are maintained in the project's FAQ Testing sheet.

## Disclaimer

This application is an educational project and is not affiliated with or endorsed by SBI Mutual Fund or Groww. It does not provide investment advice. Scheme information may change; users should verify time-sensitive details against the latest official documents before making financial decisions.

## Project Documentation

The source list, sample questions and answers, and testing evidence will be maintained alongside this README.
