---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: cleanapp-io-agent-reports-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports API
  slug: cleanapp-io-agent-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-api-openapi.yml
- filename: cleanapp-io-agent-reports-batchsubmit-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports:batchSubmit API
  slug: cleanapp-io-agent-reports-batchsubmit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-batchsubmit-api-openapi.yml
- filename: cleanapp-io-agent-reports-submit-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports:submit API
  slug: cleanapp-io-agent-reports-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-submit-api-openapi.yml
- filename: cleanapp-io-agents-api-openapi.yml
  format: yaml
  label: CleanApp Agents API
  slug: cleanapp-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agents-api-openapi.yml
- filename: cleanapp-io-fetchers-api-openapi.yml
  format: yaml
  label: CleanApp Fetchers API
  slug: cleanapp-io-fetchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-fetchers-api-openapi.yml
- filename: cleanapp-io-public-api-openapi.yml
  format: yaml
  label: CleanApp Public API
  slug: cleanapp-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-public-api-openapi.yml
- filename: cleanapp-io-reports-bulkingest-api-openapi.yml
  format: yaml
  label: CleanApp Reports:bulk Ingest API
  slug: cleanapp-io-reports-bulkingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-reports-bulkingest-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CleanApp Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'CleanApp exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CleanApp
provider_slug: cleanapp-io
slug: cleanapp-io-agentic-access
source_filename: cleanapp-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cleanapp-io-ingest-api-openapi.yml, openapi/cleanapp-io-wire-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 7\n    connected: 7\n  by_consequence:\n    write: 7\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/fetchers/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fetchers/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetchers/promotion-request\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fetchers/promotion-status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports:bulkIngest\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/register\n  method: post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/agent-reports\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/agent-reports/receipts/{receipt_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/agents/reputation/{agent_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-reports:submit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-reports:batchSubmit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-reports/receipts/{receipt_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-reports/status/{source_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cleanapp-io/agentic-access/cleanapp-io-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Company
- Reporting
- Civic Technology
- Incident Reporting
- Accessibility
- MCP
- AI Agents
- Maps
---
