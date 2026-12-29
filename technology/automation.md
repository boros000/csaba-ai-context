# Automation and Integrations

## Tools of interest
- n8n for workflow orchestration.
- GitHub for version control and shared agent context.
- Supabase as a possible database/backend.
- APIs for accounting, public data, lead sources, and internal tools.
- CRM workflows for tracking leads and projects.

## Design preferences
- Start with a small working workflow.
- Explain hosting, API limits, maintenance, security, and recurring costs.
- Keep secrets in environment variables or a proper secret manager, never in Git.
- Add logging, retry handling, and human approval where appropriate.
- Prefer official APIs and compliant data access; do not design scraping that violates platform terms.

## Candidate workflows
- Daily monitoring of Romanian HVAC public procurement notices.
- Lead discovery and qualification.
- RHVAC content repurposing from real installation footage.
- Website content updates and AI-search readiness checks.
- Lightweight CRM for leads, projects, and follow-ups.
