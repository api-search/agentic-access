---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: rtcstats-rtcstats-api-api-openapi.yml
  format: yaml
  label: rtcStats API
  slug: rtcstats-rtcstats-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtcstats/openapi/rtcstats-rtcstats-api-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: 'How each rtcStats API operation behaves when an AI agent calls it. Seven operations only read the token''s account (connected, read). Seven act (acting, write): upload, analyze, enrich and sessionReprocess each spend one credit, deleteSession permanently removes a stored session, and sessionTagsUpdate and tagsUpdate change session tags. Writes need a full-scope application token; a read-only token is refused with 403 insufficient_scope before any credit is spent or any body is read. Read-only is the scope to give an autonomous agent or an MCP client config.'
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: searched
name: rtcStats Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'rtcStats exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: rtcStats
provider_slug: rtcstats
slug: rtcstats-agentic-access
source_filename: rtcstats-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "# rtcStats agentic access contract\n#\n# Provider-declared: written and published by rtcStats, on rtcstats.com. One\n# x-agentic-access execution contract per operation in the public OpenAPI, in the\n# vocabulary API Evangelist publishes at https://apis.io/agentic-access/.\n#\n# Rule for editing this file: every field states something the API enforces today,\n# except `escalation`, which is our instruction to the runtime driving the agent and\n# is labelled as such below. Fields the API cannot back are left out rather than\n# filled with a recommended value: there is no `token.max-ttl`, because an\n# application token lives 6 or 12 months and no shorter-lived token can be issued.\n# tests/api/agent-artifacts.test.ts fails when an operation is added to or removed\n# from lib/api/openapi-spec.json without this file following.\n\nname: rtcStats agentic access contract\nurl: https://rtcstats.com/schemas/agentic-access.yml\ngenerated: '2026-10-09'\nmethod: searched\nx-provider-method:\
  \ declared\npublisher: rtcStats\nsource: https://rtcstats.com/api/openapi\ndescription: >-\n  How each rtcStats API operation behaves when an AI agent calls it. Seven operations\n  only read the token's account (connected, read). Seven act (acting, write): upload,\n  analyze, enrich and sessionReprocess each spend one credit, deleteSession\n  permanently removes a stored session, and sessionTagsUpdate and tagsUpdate change\n  session tags. Writes need a full-scope application token; a read-only token is\n  refused with 403 insufficient_scope before any credit is spent or any body is read.\n  Read-only is the scope to give an autonomous agent or an MCP client config.\n\nidentity: >-\n  The application token is the identity. It is bound to one rtcStats account, so every\n  call acts as that account; the API carries no separate on-behalf-of subject. Tokens\n  are issued under Settings > Applications with a 6 or 12 month validity, can be\n  revoked there at any time, and carry a scope (full\
  \ or read_only) that is read from\n  the server on every request.\n\nlimits: >-\n  Per account, over fixed 60 second windows: ingest 30/min (upload assemble, analyze,\n  enrich, session reprocess), read 120/min (sessions, tags, filters, quota, observation explanation, deleteSession, MCP\n  tools/call), chunk 600/min (multipart chunks). REST answers 429 rate_limited with\n  Retry-After; MCP answers a tool error, never HTTP 429.\n\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 7\n  human_in_the_loop_required: 1\n\noperations:\n  - path: /v1.0/upload\n    method: post\n    operationId: upload\n    x-agentic-access:\n      action-class: acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      constraints:\n        - credits.remaining >= 1\n        - bytes_uploaded <= quota.maxFileSizeBytes\n      escalation:\n        human-in-the-loop: conditional\n\
  \        triggers: [high-value]\n      audit: required\n\n  - path: /v1.0/analyze\n    method: post\n    operationId: analyze\n    x-agentic-access:\n      action-class: acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      constraints:\n        - credits.remaining >= 1\n        - bytes_uploaded <= quota.maxFileSizeBytes\n      escalation:\n        human-in-the-loop: conditional\n        triggers: [high-value]\n      audit: required\n\n  - path: /v1.0/enrich\n    method: post\n    operationId: enrich\n    x-agentic-access:\n      action-class: acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      constraints:\n        - credits.remaining >= 1\n        - bytes_uploaded <= quota.maxFileSizeBytes\n      escalation:\n        human-in-the-loop: conditional\n        triggers: [high-value]\n      audit: required\n\n  - path: /v1.0/sessions/{rtcstatsId}/reprocess\n\
  \    method: post\n    operationId: sessionReprocess\n    x-agentic-access:\n      action-class: acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      constraints:\n        - credits.remaining >= 1\n        - session.account == token.account\n      escalation:\n        human-in-the-loop: conditional\n        triggers: [high-value]\n      audit: required\n\n  - path: /v1.0/sessions/{rtcstatsId}\n    method: delete\n    operationId: deleteSession\n    x-agentic-access:\n      action-class: acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      constraints:\n        - session.account == token.account\n      escalation:\n        human-in-the-loop: required\n        triggers: [irreversible]\n      audit: required\n\n  - path: /v1.0/sessions/{rtcstatsId}/tags\n    method: patch\n    operationId: sessionTagsUpdate\n    x-agentic-access:\n      action-class:\
  \ acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      constraints:\n        - session.account == token.account\n      audit: required\n\n  - path: /v1.0/tags\n    method: patch\n    operationId: tagsUpdate\n    x-agentic-access:\n      action-class: acting\n      consequence: write\n      subject: required\n      scope: [full]\n      audience: https://api.rtcstats.com\n      audit: required\n\n  - path: /v1.0/mcp\n    method: post\n    operationId: mcpStreamablePost\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject: optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit: none\n\n  - path: /v1.0/quota\n    method: get\n    operationId: quota\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject: optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit:\
  \ none\n\n  - path: /v1.0/observations/{type}\n    method: get\n    operationId: observationExplanation\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject: optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit: none\n\n  - path: /v1.0/sessions\n    method: get\n    operationId: listSessions\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject: optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit: none\n\n  - path: /v1.0/tags\n    method: get\n    operationId: listTags\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject: optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit: none\n\n  - path: /v1.0/filters\n    method: get\n    operationId: listFilters\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject:\
  \ optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit: none\n\n  - path: /v1.0/sessions/{rtcstatsId}\n    method: get\n    operationId: session\n    x-agentic-access:\n      action-class: connected\n      consequence: read\n      subject: optional\n      scope: [read_only, full]\n      audience: https://api.rtcstats.com\n      audit: none\n\nescalation_notes:\n  - >-\n    escalation is the one block the API does not enforce. It is our instruction to the\n    runtime driving the agent: rtcStats has no approval step of its own, and a\n    full-scope token performs every write it is sent.\n  - >-\n    deleteSession requires a human. It removes the stored dump and its analysis from\n    storage and the database; there is no undo, no soft delete and no dryRun mode.\n  - >-\n    upload, analyze, enrich and sessionReprocess escalate on high-value: a batch that would spend a\n    significant share of quota.remainingCredits. Read GET /v1.0/quota first.\
  \ A dump\n    that fails to parse spends no credit; a credit spent on the wrong dump is not\n    refunded.\n  - >-\n    audit: required marks the seven writes, each recorded server-side against the\n    account and endpoint. Reads are recorded the same way but carry no audit\n    requirement, so they are marked none.\n  - >-\n    Only the chunked assemble of upload and analyze?save=true is retry-safe: repeating it\n    with the same fileId within 24 hours returns the original response with no second\n    session or credit. analyze without save, enrich, sessionReprocess and whole-body requests accept no\n    Idempotency-Key, so a retried write after a lost response can spend a second credit.\n"
source_yaml_url: https://artifacts.apis.io/rtcstats/agentic-access/rtcstats-agentic-access.yml
summary_line: 14 operations · 7 acting · 1 human-in-the-loop
tags:
- WebRTC
- Observability
- Monitoring
- Debugging
- Real-Time Communication
- Video
- Voice
- Artificial Intelligence
- MCP
- Developer Tools
---
