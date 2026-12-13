# n8n agentic company sample

Import `company-orchestrator.json` into n8n. It exposes a POST webhook accepting `department`, `employee_id` (or `role`), `task`, and optional `voice_feedback`. The workflow resolves one of 75 virtual employee roles, composes a constrained prompt, and calls the OpenAI Responses API using GPT-6 Luna. Replace the HTTP node auth with an n8n Header Auth credential; never paste a key into the export.

The sample is intentionally human-in-the-loop: it produces recommendations and drafts. Add approved business-system tools only after mapping permissions and approval gates. For Claude, switch the HTTP node to Anthropic Messages API (`claude-opus-5`) or use the included provider configuration. ElevenLabs voice feedback can be submitted as text/transcript through the webhook; real-time audio belongs in an ElevenLabs Agent and its webhook/tool callbacks, not this synchronous task endpoint.

Expected request: `{"department":"sales","employee_id":"SAL-03","task":"Prepare a discovery call brief for Acme"}`.
