# AI-Powered Sales Outreach Automation

An autonomous outbound sales pipeline built in n8n that eliminates manual prospecting and generic outreach. The system researches every prospect individually, writes a personalized icebreaker using an LLM, and deploys the email automatically — zero human input after setup.

Achieved a **4x improvement in email reply rates** (from ~1% to ~4%) compared to standard sequence-based outreach by replacing generic templates with per-prospect AI-generated personalization.

---

## What It Does

Most outbound sales fails because emails are generic. A human doing it right has to research each prospect, write a tailored message, and time the send correctly. That process does not scale.

This pipeline automates the entire sequence:

1. Pull leads from a Supabase database (populated via PhantomBuster LinkedIn scraping)
2. Skip leads already contacted (deduplication filter)
3. Process one lead at a time through a loop
4. Look up the email host to determine routing (Google Workspace vs custom domain)
5. Run deep prospect research via Perplexity AI (company context, role, recent activity)
6. Generate a hyper-personalized icebreaker via OpenAI based on the research context
7. Format the output for Instantly.ai campaign structure
8. Add the lead to the correct Instantly.ai email campaign (Google or non-Google routing)
9. Write the result back to Supabase with completion status
10. Wait between leads to respect rate limits

---

## Architecture

```
Supabase (lead database)
    └── PhantomBuster LinkedIn scrape populates leads
    
n8n Orchestration Layer
    ├── Deduplication filter (skip already-contacted leads)
    ├── Loop: one lead at a time
    │   ├── Email host lookup (HTTP)
    │   ├── Domain routing (Google vs non-Google IF branch)
    │   ├── Prospect Research (Perplexity API)
    │   │   └── Fallback branch: if summary empty, route to alternate research path
    │   ├── Personalised Icebreaker generation (OpenAI)
    │   ├── JavaScript: extract first name for personalization
    │   ├── Format for Instantly.ai JSON schema (Set node)
    │   ├── Add to Instantly.ai campaign (HTTP POST)
    │   ├── Update Supabase row with completion status
    │   └── Wait node (rate limiting)
    
Instantly.ai
    └── Handles email sending, scheduling, reply tracking
```

**Total nodes:** 41
**Parallel branches:** 4 (handling Google Workspace and non-Google domains across two research paths)

---

## Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n |
| Lead database | Supabase |
| Lead sourcing | PhantomBuster (LinkedIn bulk search) |
| Email enrichment | Email host lookup via HTTP |
| Prospect research | Perplexity AI |
| Icebreaker generation | OpenAI (GPT-4) |
| Email deployment | Instantly.ai |
| Data formatting | JavaScript (n8n Code nodes) |

---

## Key Design Decisions

**Loop with deduplication before research.** Prospect research is an API call with cost and latency. Filtering already-contacted leads before the loop means no wasted research calls on leads already in the pipeline.

**Domain routing branch.** Google Workspace and custom domain leads are routed to separate Instantly.ai campaigns. This allows different sending configurations and tracking per domain type.

**Perplexity research as context layer.** Rather than using static lead data, the system runs live research on each company before generating the icebreaker. This means the LLM has actual current context (recent news, product updates, job postings) not just name and title.

**Wait nodes between leads.** Instantly.ai has rate limits. Wait nodes prevent the pipeline from flooding the API and getting flagged.

**Supabase as state layer.** Writing completion status back to Supabase means the pipeline is resumable. If it stops midway, re-running it skips already-processed leads automatically.

---

## Results

- Reply rate improved from approximately 1% (standard template outreach) to approximately 4% (this system)
- Fully autonomous after initial setup
- Scales to hundreds of leads per run without additional manual effort

---

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- Supabase project with a leads table
- PhantomBuster account (for LinkedIn scraping)
- Perplexity API key
- OpenAI API key
- Instantly.ai account with at least one active campaign

### Import
1. Download `Sales_Outreach_System.json`
2. In n8n, go to Workflows and click Import
3. Select the JSON file
4. Configure credentials for: Supabase, Perplexity, OpenAI, Instantly.ai
5. Update the Supabase node to match your leads table schema
6. Set your Instantly.ai campaign IDs in the HTTP request nodes

### Supabase Schema (minimum required)
```sql
create table leads (
  id uuid primary key default gen_random_uuid(),
  first_name text,
  last_name text,
  email text,
  company text,
  title text,
  summary text,
  domain text,
  completed boolean default false,
  created_at timestamp default now()
);
```

---

## File Structure

```
n8n-sales-outreach-automation/
├── Sales_Outreach_System.json    # n8n workflow export (import directly)
└── README.md
```

---

## Notes

This workflow was built for B2B outbound sales targeting founders and operators. The Perplexity research step works best for companies with a meaningful web presence. For leads with minimal online footprint, the fallback branch routes to a simpler personalization path using available profile data only.

The template is intentionally left with placeholder credentials. Configure your own API keys before running.
