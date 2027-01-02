---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 12
api_specs:
- filename: srigenmedia-com-audit-api-openapi.yml
  format: yaml
  label: SriGen Media Audit API
  slug: srigenmedia-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-audit-api-openapi.yml
- filename: srigenmedia-com-auth-api-openapi.yml
  format: yaml
  label: SriGen Media Auth API
  slug: srigenmedia-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-auth-api-openapi.yml
- filename: srigenmedia-com-badge-api-openapi.yml
  format: yaml
  label: SriGen Media Badge API
  slug: srigenmedia-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-badge-api-openapi.yml
- filename: srigenmedia-com-billing-api-openapi.yml
  format: yaml
  label: SriGen Media Billing API
  slug: srigenmedia-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-billing-api-openapi.yml
- filename: srigenmedia-com-github-api-openapi.yml
  format: yaml
  label: SriGen Media GitHub API
  slug: srigenmedia-com-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-github-api-openapi.yml
- filename: srigenmedia-com-github-app-api-openapi.yml
  format: yaml
  label: SriGen Media Github App API
  slug: srigenmedia-com-github-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-github-app-api-openapi.yml
- filename: srigenmedia-com-health-api-openapi.yml
  format: yaml
  label: SriGen Media Health API
  slug: srigenmedia-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-health-api-openapi.yml
- filename: srigenmedia-com-keys-api-openapi.yml
  format: yaml
  label: SriGen Media Keys API
  slug: srigenmedia-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-keys-api-openapi.yml
- filename: srigenmedia-com-kya-api-openapi.yml
  format: yaml
  label: SriGen Media Kya API
  slug: srigenmedia-com-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-kya-api-openapi.yml
- filename: srigenmedia-com-mcp-api-openapi.yml
  format: yaml
  label: SriGen Media MCP API
  slug: srigenmedia-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  safety-critical: 3
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: SriGen Media Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/kya/agents/{agentId}/kill
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/kya/holds/{holdId}/decision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/github/marketplace
operation_count: 25
overview: 'SriGen Media exposes 25 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 9 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SriGen Media
provider_slug: srigenmedia-com
slug: srigenmedia-com-agentic-access
source_filename: srigenmedia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/craft-openapi.json, openapi/kavach-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 12\n    acting: 13\n  by_consequence:\n    read: 12\n    write: 9\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{owner}/{repo}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit/static\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audit/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{keyId}\n\
  \  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/billing/report\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/entitlement\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/google\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /github-app\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/github/webhook\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/github/marketplace\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/google\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/entitlement\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kya/agents\n  method: get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kya/agents\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kya/state\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kya/stream\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kya/evaluate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kya/holds/{holdId}/decision\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/kya/agents/{agentId}/kill\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/srigenmedia-com/agentic-access/srigenmedia-com-agentic-access.yml
summary_line: 25 operations · 13 acting · 3 human-in-the-loop
tags:
- AI Governance
- Compliance Verification
- Sovereign Cloud
- FinTech
- Post‑Quantum Security
---
