# Prompt Engineering Toolkit

A production-ready library of 25 AI prompts across 5 categories, 
built for AI automation workflows. Includes model selection guidance, 
cost analysis, and documented testing results across Claude and GPT models.

## What's Inside

### Prompts (25 total)
- **Data Extraction** — web forms, purchase orders, contracts
- **Content Generation** — cold outreach, LinkedIn posts, follow-up emails
- **Classification** — support tickets, product reviews, job applications
- **Summarization** — sales calls, email threads, onboarding questionnaires
- **Code Generation** — Python functions, FastAPI endpoints, retry logic

Each prompt uses: role assignment, XML tags for data separation, 
explicit output format specification, and null/edge case handling.

### Model Selection Decision Tree
Framework for choosing the right AI model based on cost, speed, 
quality, and privacy constraints. Covers OpenAI, Anthropic, Google, 
and self-hosted options.

### Analysis
- Token cost comparison across 4 models at production scale
- Head-to-head prompt testing: Claude Sonnet 4.6 vs Haiku 4.5

## Key Techniques Used
- Role assignment
- XML tag data separation  
- Chain-of-thought reasoning
- Few-shot examples
- Structured JSON output specification
- Edge case and null handling

## Tech Stack
- Claude API (Anthropic)
- OpenAI API
- Jupyter Notebooks for testing