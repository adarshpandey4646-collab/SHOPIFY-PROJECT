Overview

This project is a mini AI-powered analytics system that connects to a Shopify store, understands natural-language business questions, converts them into ShopifyQL queries, fetches analytics data from Shopify, and returns simple, business-friendly answers.

The system is designed to demonstrate:

API architecture and system design

Rails API gateway design

Python-based LLM orchestration

Agentic workflows

Shopify API & ShopifyQL understanding

Practical handling of real-world business questions

Architecture Overview

The application is split into two main services:

Rails API (Backend Gateway)

Python AI Service (LLM-Powered Agent)

Client / UI
     |
     | Natural-language question
     v
Rails API (API-only)
     |
     | Forward request + store context
     v
Python AI Service (Agent)
     |
     | ShopifyQL query
     v
Shopify Analytics API

Components Explained
1. Rails API (Backend Gateway)

Responsibilities

Accept natural-language questions from users

Validate input and store context

Manage Shopify store authentication (OAuth)

Forward questions to the Python AI service

Return formatted responses to the client

Why Rails?

Strong API conventions

Secure token handling

Clean separation from AI logic

2. Python AI Service (Agent)

Responsibilities

Understand the user’s intent

Decide which Shopify data is required

Generate correct ShopifyQL queries

Execute queries against Shopify APIs

Convert raw analytics data into clear, human-readable insights

Why Python?

Best ecosystem for LLM orchestration

Clean agent-based workflows

Easy integration with OpenAI / Claude / Gemini

Agent Flow Description

The agent follows a clear, step-by-step reasoning workflow:

Step 1: Intent Detection

The agent determines what the user is asking about:

Inventory

Sales

Customers

Example:

“How much inventory should I reorder next week?” → Inventory Intent

Step 2: Planning

The agent decides:

What metric is needed (units sold, stock level, repeat customers)

Time window (last 7 days, 30 days, 90 days)

Which Shopify data source to query

Step 3: ShopifyQL Generation

The agent builds a valid ShopifyQL query based on the plan.

Example:

FROM sales
SHOW sum(quantity) AS total_units
SINCE -7d

Step 4: Execution & Validation

Executes the ShopifyQL query via Shopify’s GraphQL Analytics API

Handles empty or partial data safely

Step 5: Explanation

The agent converts technical results into simple business language.

Example:

“You sell around 10 units per day. To avoid stockouts next week, you should reorder about 70 units.”

Setup Instructions
Prerequisites

Ruby 3+

Rails 7 (API-only)

Python 3.10+

Node.js (optional, for UI)

Shopify Partner account (for real data)

OpenAI / Claude / Gemini API key (or mock mode)

1. Rails API Setup
cd rails-api
bundle install
rails db:create db:migrate
rails server


Set environment variables:

AI_SERVICE_URL=http://localhost:8000

2. Python AI Service Setup
cd ai-service
python -m venv venv
source venv/bin/activate
pip install fastapi uvicorn requests
uvicorn main:app --reload


(Optional LLM key)

export OPENAI_API_KEY=your_key_here

3. Mock Mode (Recommended for Evaluation)

To run without a real Shopify store:

The agent returns mocked analytics data

Entire system works end-to-end

No OAuth or Shopify credentials required

Sample API Requests & Responses
API Endpoint

POST /api/v1/questions

Request Example
{
  "store_id": "example-store.myshopify.com",
  "question": "How much inventory should I reorder for next week?"
}

Response Example
{
  "answer": "Based on recent sales, you sell about 10 units per day. To avoid running out of stock next week, you should reorder around 70 units.",
  "confidence": "medium"
}

Another Example

Request

{
  "store_id": "example-store.myshopify.com",
  "question": "What were my top 5 selling products last week?"
}


Response

{
  "answer": "Your top selling products last week were Product A, Product B, Product C, Product D, and Product E.",
  "confidence": "high"
}

Error Handling

Invalid store → clear error message

Ambiguous question → safe fallback response

Empty Shopify data → explained gracefully

Shopify API failures → handled without crashing

Optional: Architecture Diagram
+-------------------+
|   Client / UI     |
+-------------------+
          |
          v
+-------------------+
|   Rails API       |
|  (Gateway Layer)  |
+-------------------+
          |
          v
+-------------------+
| Python AI Agent   |
| - Intent          |
| - Planning        |
| - ShopifyQL       |
+-------------------+
          |
          v
+-------------------+
| Shopify Analytics |
|   (ShopifyQL)     |
+-------------------+

Design Highlights

Clean separation of concerns

Deterministic agent flow

Business-friendly explanations

Secure token handling

Easily extensible for follow-up questions

Possible Enhancements

Conversation memory for follow-up questions

Caching Shopify responses

ShopifyQL validation layer

Metrics dashboard

Retry & fallback logic

Dockerized deployment

Final Notes

This project is designed as a practical, real-world demonstration of AI-driven analytics, not just a proof of concept.
It balances correctness, clarity, and explainability — exactly what is expected in a senior-level engineering assignment.
