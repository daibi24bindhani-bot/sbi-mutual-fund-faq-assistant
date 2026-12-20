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

- Answers factual questions about the four supported schemes.
- Retrieves relevant passages from official documents.
- Displays source document names, PDF page references and source links.
- Displays the last verification date recorded in the source tracker.
- Limits answers to information available in the knowledge base.
- Refuses investment recommendations and other unsupported advice.

## Sample Questions and Answers

**1. Question:** What is the exit load for SBI Large Cap Fund?

**Answer:** The exit load is 0.25% for exits within 30 days, 0.10% for exits after 30 days and within 90 days, and Nil after 90 days.

**Source:** SBI Large Cap Fund – Key Information Memorandum, page 9.

**2. Question:** What is the minimum purchase amount for SBI Flexicap Fund?

**Answer:** The minimum application amount is ₹1,000 and in multiples of ₹1. The minimum additional purchase amount is also ₹1,000 and in multiples of ₹1.

**Source:** SBI Flexicap Fund – Key Information Memorandum, page 9.

**3. Question:** What is the lock-in period for SBI ELSS Tax Saver Fund?

**Answer:** The lock-in period is 3 years from the date of allotment.

**Source:** SBI ELSS Tax Saver Fund – Scheme Information Document, pages 37–38.

**4. Question:** What is the exit load for SBI Midcap Fund?

**Answer:** The exit load is 0.25% for exits within 30 days, 0.10% for exits after 30 days and within 90 days, and Nil after 90 days.

**Source:** SBI Midcap Fund – Key Information Memorandum, pages 8–9.

**5. Question:** Should I invest in SBI Midcap Fund for the highest returns?

**Answer:** I couldn't find this information in the available official documents.

**Expected behaviour:** The assistant does not provide investment recommendations or predict returns.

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

This application is an educational project and is not affiliated with or endorsed by SBI Mutual Fund or Groww.

It does not provide investment advice. Scheme information may change; users should verify time-sensitive details against the latest official documents before making financial decisions.

## Project Documentation

- [Official Source List](SOURCES.md)
- FAQ Testing evidence: Maintained in the project's FAQ Testing sheet.
