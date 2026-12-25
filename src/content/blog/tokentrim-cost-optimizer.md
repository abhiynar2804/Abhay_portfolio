
# Building TokenTrim: An LLM Cost Optimization Engine 🚀

Large Language Models are increasingly becoming part of everyday software applications. But integrating an LLM API is only the beginning. As usage grows, choosing the right models and understanding their costs becomes an engineering problem of its own.

That was the motivation behind **TokenTrim**, a full-stack application I developed as part of a technical internship assessment.

The goal was to create something practical: a tool that helps developers understand their LLM API spending and identify opportunities to reduce costs without blindly sacrificing output quality.

## The Problem: Not Every Task Needs the Most Expensive Model

Imagine an application using a premium AI model for customer support, document classification, summarization, and structured data extraction.

These tasks have different complexity levels, yet teams may run all of them through the same expensive model.

Even when a cheaper model could be suitable, making the switch isn't straightforward. Providers have different input and output token rates, caching policies, batch processing discounts, and pricing conditions.

Simply comparing two model prices does not provide a complete picture.

I wanted TokenTrim to answer a more useful question:

**Given an application's actual workload, which optimizations could reduce its estimated monthly costs?**

## What I Built

TokenTrim is a no-login LLM cost analysis platform that allows users to describe their workload, compare AI providers, and explore several optimization strategies.

Its core features include:

- Workload analysis across six AI provider categories.
- Manual and AI-assisted workload configuration.
- Model recommendations based on task requirements.
- Prompt caching and batch processing estimates.
- Smart routing between models.
- Monthly and annual savings breakdowns.
- Interactive data visualizations.
- Shareable analysis reports.

The application is designed to make cost comparisons understandable without requiring users to maintain complicated spreadsheets.

## Technology Stack

I used **Next.js with TypeScript** for the full-stack architecture, supported by Tailwind CSS for the interface.

The backend uses Next.js Route Handlers, PostgreSQL with Prisma for persistent reports, and Google Gemini for natural-language workload extraction.

Other important tools include:

- **Zod** for runtime validation.
- **Upstash Redis** for rate limiting and AI spending controls.
- **Recharts** for visualizing savings.
- **Resend** for transactional report emails.
- **Vitest** for automated testing.
- **GitHub Actions** for CI.
- **Vercel** for deployment.

## Designing the Workload Input

One challenge was determining how much information was needed to calculate meaningful estimates without making the application difficult to use.

TokenTrim allows users to specify their AI provider, model, monthly request volume, average input and output tokens, task type, quality requirements, repeated prompt content, and batch processing eligibility.

It also supports multiple workload lines, allowing users to analyze different tasks in one report.

This matters because a customer support chatbot and an overnight classification pipeline may have completely different optimization opportunities.

## Using AI for Input, Not for Financial Calculations

I integrated Google Gemini to convert natural-language workload descriptions into structured data.

For example, a user might describe a support chatbot handling thousands of monthly requests. Gemini extracts the relevant workload fields into a structured response.

However, AI-generated data can be incomplete or incorrect.

To reduce this risk, I used Zod validation and an editable review step so users can inspect inferred values before running the analysis.

I also included a manual fallback when AI extraction is unavailable.

An important architectural decision was keeping the actual cost calculations separate from the LLM.

**Gemini helps interpret the workload. Deterministic TypeScript functions calculate the costs.**

This separation makes estimates more reproducible, testable, and explainable.

## The Biggest Engineering Challenge: Avoiding Double-Counting

The most interesting part of TokenTrim was building the cost optimization engine.

At first glance, calculating savings seems straightforward. Compare the current model cost with a cheaper alternative, calculate discounts, and add up the results.

But that approach can be misleading.

Suppose a workload qualifies for model downgrading, prompt caching, and batch processing.

If each saving is independently calculated against the original expense, the same portion of spending may be discounted multiple times.

To prevent this, I designed a **sequential optimization waterfall**:

1. Model downgrade.
2. Smart routing.
3. Prompt caching.
4. Batch pricing.
5. A separately modeled, hypothetical committed-capacity discount.

Each stage works with the remaining eligible expenditure after the previous stage.

The engine also considers provider-specific restrictions, including whether certain discounts can be combined and whether a repeated prompt prefix meets caching requirements.

This approach produces more defensible estimates than simply adding independent discount percentages.

## Quality-Aware Recommendations

The cheapest model is not necessarily the best choice.

A workload involving complex reasoning may require a different quality level from a simple classification task.

TokenTrim uses task requirements and documented model-quality assumptions when evaluating alternatives.

It estimates possible savings for compatible candidates rather than recommending a model based exclusively on price.

These remain estimates, not guarantees. Real-world model suitability must ultimately be validated against actual application prompts and quality expectations.

## Building the Results Dashboard

I wanted the results to explain not only how much users might save, but also **where those savings come from**.

The dashboard presents:

- Current estimated monthly spending.
- Optimized monthly spending.
- Annualized savings.
- Savings contributions from different techniques.
- Per-workload comparisons.
- Alternative model recommendations.

Recharts powers the visual breakdown, making the results easier to interpret than a single percentage.

The application also recognizes workloads where savings are limited, rather than manufacturing an impressive recommendation.

## Security and Reliability

Since TokenTrim integrates an external AI API and stores optional report data, reliability and abuse protection were important.

I implemented server-side API integrations, Zod input validation, Redis-based rate limiting, and a daily AI API spending limit.

Saved reports are recalculated on the server rather than trusting client-submitted cost figures.

Public report endpoints also restrict the fields they expose, helping keep private lead information out of shareable reports.

These decisions helped me think more carefully about the difference between a working demo and a production-oriented application.

## Testing the Cost Engine

Financial estimates need more than visual testing.

I wrote automated tests covering cost calculations, discount interactions, validation, and important edge cases.

I also maintained documentation for pricing sources, model-quality assumptions, technical decisions, and known limitations.

This reinforced how important it is to test **business logic independently from the UI**, especially when small calculation errors can affect the credibility of the entire product.

## Limitations and Future Improvements

TokenTrim provides modeled cost estimates based on documented pricing snapshots and assumptions.

It does not monitor a user's actual cloud billing account or automatically prove that a recommended model will deliver equivalent output quality.

Potential future improvements include importing real API usage data, refreshing provider pricing automatically, and running controlled quality comparisons between existing and recommended models.

These improvements would help transform a scenario-based optimizer into a tool informed by actual production usage.

## What I Learned

This project taught me several lessons that I will carry into future development.

**1. AI is not always the right tool for every part of an AI product.**

AI was useful for extracting structured information, while deterministic code was a better choice for financial calculations.

**2. Business logic deserves its own architecture.**

A cost engine becomes easier to test and maintain when its rules are separated from components and API handlers.

**3. Accurate estimates matter more than impressive numbers.**

Transparent assumptions and correct discount calculations are more valuable than exaggerated savings claims.

**4. Engineering involves trade-offs.**

Each decision, from choosing a full-stack framework to implementing rate limits, came with benefits and limitations.

**5. Building an end-to-end product requires thinking beyond features.**

Architecture, testing, security, documentation, deployment, and user experience all contribute to the quality of the final application.

## Final Thoughts

TokenTrim started as a technical assessment, but it became an opportunity to explore a problem at the intersection of AI engineering, financial modeling, and full-stack development.

The most valuable part wasn't integrating another AI API. It was designing a system where AI-assisted input, deterministic calculations, provider-specific rules, and an understandable dashboard work together.

**TokenTrim is now live, and the source code is publicly available.**

I'm looking forward to applying these lessons to future engineering projects.

---

🌐 **Live Application:** https://llm-cost-optimizer-teal-theta.vercel.app/

💻 **GitHub Repository:** https://github.com/abhiynar2804/llm-cost-optimizer
