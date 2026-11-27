---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: outage-me-contribute-api-key-opt-in-api-openapi.yml
  format: yaml
  label: outage.me Contribute — API key, opt-in API
  slug: outage-me-contribute-api-key-opt-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outage-me/openapi/outage-me-contribute-api-key-opt-in-api-openapi.yml
- filename: outage-me-layer-1-open-no-key-api-openapi.yml
  format: yaml
  label: outage.me Layer 1 — open, no key API
  slug: outage-me-layer-1-open-no-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outage-me/openapi/outage-me-layer-1-open-no-key-api-openapi.yml
- filename: outage-me-layer-2-api-key-api-openapi.yml
  format: yaml
  label: outage.me Layer 2 — API key API
  slug: outage-me-layer-2-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outage-me/openapi/outage-me-layer-2-api-key-api-openapi.yml
- filename: outage-me-webhooks-pro-api-key-api-openapi.yml
  format: yaml
  label: outage.me Webhooks — Pro API key API
  slug: outage-me-webhooks-pro-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outage-me/openapi/outage-me-webhooks-pro-api-key-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: outage.me Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'outage.me exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: outage.me
provider_slug: outage-me
slug: outage-me-agentic-access
source_filename: outage-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/outage-me-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/reliability\n  method: get\n  operationId: reliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incidents/active\n  method: get\n  operationId: incidents_active\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vulnerabilities/exploited\n\
  \  method: get\n  operationId: vulnerabilities_exploited\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/examples\n  method: get\n  operationId: examples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/answer\n  method: post\n  operationId: answer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks\n  method: get\n  operationId: webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks\n  method: post\n\
  \  operationId: webhooks_register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks\n  method: delete\n  operationId: webhooks_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/observations\n  method: post\n  operationId: observations_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /v1/quota\n  method: get\n  operationId: quota_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/outage-me/agentic-access/outage-me-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Company
- Status
- Monitoring
- Real-Time
- Cloud
---
