# 🚀 Fivetran Powered AI Chatbot! 🚀

Welcome to Fivetran's booth for Coalesce 2025! In this hands on lab, you will create an AI ChatBot to interact with your data that flows through Fivetran!

### Step 0: We are Fivetran Farms!

We’re a B2B platform that bridges the gap between farms and food buyers. We help local producers sell their goods directly to grocery stores and restaurants through an easy-to-use digital platform with built-in reporting to track sales, orders, and customer trends.

We use Fivetran to sync Hubspot, Jira, and Zendesk to Snowflake and then build our unified RAG document.
---

### Step 1: Make sure your tabs are open
Your laptop should have:
- Fivetran
- Snowflake
- GitHub (this repo)
- [Survey Tab](https://docs.google.com/forms/d/e/1FAIpQLSctVZl4YIFiRc0nnnGNcbZwgFi5c5mifPmaFC-gqjHxtoELkw/viewform?usp=sharing&ouid=115295756955728302501)

### Step 2: When prompted, open Fivetran and click around
You will see your 3 connections to Hubspot, Jira, and Zendesk. These connections load raw data into your bronze layer in Snowflake.

### Step 3: Activate Quickstart Data Model for RAG Unified Document
We want Fivetran to also model my bronze data, and promote curated datasets (including my RAG document) into silver and gold layers.

Navigate to the **Transformations** section of Fivetran and select **Add Transformation**. Click **Quickstart** and then **Multi-Source** for the package type. We will be using the Unified RAG.

### Step 4: Open Snowflake and look at the document
```
select * from dbt_con_twenty_five.demo_0.rag__unified_document
```

### Step 5: Create Streamlit App From Repository
Select your database which contains a git repository with `bot.py` file. While this loads let's fill out a quick survey!

### Step 6: Ask your ChatBot something about your data
Ask the Chatbot questions about your data! Here are some examples:
```
1. Customer Journey & Health
- Which customers are showing signs of churn risk?
- Show me the top pain points mentioned by customers during renewals.
- Which customers expanded their contracts in 2024, and why?

2. Product & Engineering Feedback
- What product bugs have customers complained about the most?
- List Jira issues that originated from customer tickets.
- Which customers requested new features that were later built?

3. Sales & Renewals
- Which customers asked for discounts, and what caused them?
- Summarize pre-close notes from HubSpot for each renewal in 2025.

4. Customer Sentiment & Advocacy
- What’s an example of a customer turning into an advocate?
- What does RestoGroup’s feedback tell us about our support team?

5. Operational & Workflow Insights
- Trace the escalation workflow for the MarketBasket scaling issue.
- Which Jira issues were closed as ‘Won’t Fix’ due to sales misalignment?

6. What-If and Strategic Analysis
- If we wanted to reduce churn, which three improvements would have the biggest impact?
- Based on ticket data, what feature should we prioritize next?
- How could the carbon tracker issue have been avoided?

7. Additional Questions
- How does we handle customer escalations from sales promise → support issue → engineering fix?
- Tell me the full story of the SLA Plus rollout from customer request to deployment.
```
### Step 7: High Five!
You did it! You have added quickstart data models in Fivetran to create curated, structured datasets that make your AI Chatbot more effecient.
