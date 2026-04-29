# Model Selection Decision Tree

## Step 1: Identify the primary constraint
- Cost is top priority → go to Section A
- Speed is top priority → go to Section B  
- Accuracy/quality is top priority → go to Section C
- Privacy (self-hosted required) → go to Section D

## Section A: Cost-Optimized
### High-Volume Classification (1000+ requests/day)
**Recommended:** Claude Haiku 4.5 or GPT-5.4 mini

**Why:** Lowest cost per token, fast response times, sufficient 
capability for structured classification tasks

**Prompt Caching Note:** Enable caching on the system prompt — 
at 1000+ requests/day, the savings are significant

**When To Reconsider:** If classification accuracy drops below 
acceptable threshold, step up to Sonnet 4.6 or GPT-5.4

### Batch Processing (Overnight, No Latency Requirements)
**Recommended:** Claude Sonnet 4.6 or GPT-5.4 via Batch API

**Why:** No latency requirements means no time pressure, which means cheaper models
and running more passes is a viable solution

**Platform-Specific Note:** OpenAI Batch API and Anthropic Batch API both offer ~50% cost 
reduction for non-real-time workloads. Always use batch endpoints 
for overnight processing jobs.

**When To Reconsider:** If cost is running higher than expected, switch to
Claude Haiku 4.5 or GPT-5.4 mini

### Cost Unknown, Prototype / Testing Phase
**Recommended:** Claude Sonnet 4.6 or GPT-5.4

**Why:** Balance between speed, quality, and cost per token

**Platform-Specific Note:** Both Anthropic and OpenAI offer free tiers 
sufficient for prototyping. Start with Sonnet 4.6 or GPT-5.4 — easier to downgrade
than to discover quality issues after building on a cheaper model.

**When To Reconsider:** When cost is running higher than budget allows for
(i.e. testing is taking more turns than expected), switch to Haiku 4.5 or 
GPT-5.4 mini


## Section B: Speed-Optimized
### Real-Time User-Facing Chatbot
**Recommended:** Claude Haiku 4.5 or GPT-5.4 mini

**Why:** Higher speed allows for a more seamless interaction between
users and the system, lowest cost per token allows for high usage
per day

**Prompt Caching Note:** Enable caching on the system prompt — 
the higher the chatbot usage, the more significant the savings

**When To Reconsider:** If response quality drops below acceptable
threshold, step up to Sonnet 4.6 or GPT-5.4


## Section C: Quality-Optimized
### Code Generation
**Recommended:** Claude Sonnet 4.6 or GPT-5.4

**Why:** Incorrect code is worse than no code. Sonnet 4.6 to start with general
coding tasks for a balance of quality and cost.

**Platform-Specific Note:** Claude models (Sonnet 4.6, Opus 4.7) lead on SWE-bench
coding benchmarks. Enable extended thinking on Sonnet 4.6 for 
complex algorithmic problems.

**When To Reconsider:** For simpler coding assignments (writing few lines
of code), switch to Haiku 4.5 or GPT-5.4 mini. For complex coding assignments
that require complete precision, switch to Opus 4.7 or GPT-5.5

### Complex Multi-Step Agent Task
**Recommended:** Claude Opus 4.7 or GPT-5.5 (5.5 Pro if needed)

**Why:** Highest reasoning and computing power for maximum
data and workflow accuracy

**Platform-Specific Note:** Enable extended thinking (Claude) for complex reasoning chains.
Use LangGraph or CrewAI for orchestration — model choice is separate from framework choice.
LangSmith recommended for tracing agent decisions during development.

**When To Reconsider:** If cost is getting out of control and/or
speed is slow to an unacceptable threshold

### Large Document Processing (100k+ Tokens)
**Recommended:** Claude Sonnet 4.6 or Gemini 3.1 Pro

**Why:** 1M token context window handles entire documents in a single call 
without chunking. Sonnet 4.6 maintains coherence across very long 
inputs. Gemini 3.1 Pro is competitive on cost for documents under 200k tokens.

**Prompt Caching Note:** Enable caching on the system prompt — 
at 100k+ tokens per document, the savings are significant

**When To Reconsider:** Step up to Opus 4.7 for tasks requiring deeper 
comprehension across very long documents.


## Section D: Privacy / Self-Hosted

### Self-Hosted / Data Privacy Required
**Recommended:** Llama 4 (Meta) or Mistral 3 via Ollama or vLLM

**Why:** Data never leaves your infrastructure. No per-token API costs.
Mandatory for healthcare (HIPAA), finance, legal, and government clients
with strict data residency requirements.

**Platform-Specific Note:** 
- Ollama: simplest local setup, good for development and testing
- vLLM: production-grade serving with OpenAI-compatible API endpoints
- Hardware requirement: 16GB+ VRAM for 7B models, 48GB+ for 70B models
- Quantized models (4-bit GGUF) reduce VRAM requirements by ~75%

**When To Reconsider:** If self-hosted model quality is insufficient
for the task, evaluate Azure OpenAI Service or AWS Bedrock — both offer
enterprise data privacy agreements (no training on your data) while
still using frontier models.


## Quick Reference Table

| Scenario | Primary Constraint | Recommended Model | Fallback |
|---|---|---|---|
| High-volume classification | Cost | Haiku 4.5 / GPT-5.4 mini | Sonnet 4.6 |
| Large document processing | Quality | Sonnet 4.6 / Gemini 3.1 Pro | Opus 4.7 |
| Complex agent task | Quality | Opus 4.7 / GPT-5.5 | Sonnet 4.6 |
| Real-time chatbot | Speed | Haiku 4.5 / GPT-5.4 mini | Sonnet 4.6 |
| Batch processing | Cost | Sonnet 4.6 via Batch API | Haiku 4.5 |
| Code generation | Quality/Cost | Sonnet 4.6 / GPT-5.4 | Opus 4.7 |
| Self-hosted required | Privacy | Llama 4 / Mistral 3 | Azure OpenAI |
| Prototype / testing | Balanced | Sonnet 4.6 / GPT-5.4 | Haiku 4.5 |