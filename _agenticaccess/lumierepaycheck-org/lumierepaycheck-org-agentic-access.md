---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: lumierepaycheck-org-monitoring-api-openapi.yml
  format: yaml
  label: Lumière PayCheck Monitoring API
  slug: lumierepaycheck-org-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumierepaycheck-org/openapi/lumierepaycheck-org-monitoring-api-openapi.yml
- filename: lumierepaycheck-org-security-api-openapi.yml
  format: yaml
  label: Lumière PayCheck Security API
  slug: lumierepaycheck-org-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumierepaycheck-org/openapi/lumierepaycheck-org-security-api-openapi.yml
- filename: lumierepaycheck-org-trust-api-openapi.yml
  format: yaml
  label: Lumière PayCheck Trust API
  slug: lumierepaycheck-org-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumierepaycheck-org/openapi/lumierepaycheck-org-trust-api-openapi.yml
consequence_counts:
  physical: 4
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lumière PayCheck Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/check-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/plans/business
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/watch
operation_count: 16
overview: 'Lumière PayCheck exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lumière PayCheck
provider_slug: lumierepaycheck-org
slug: lumierepaycheck-org-agentic-access
source_filename: lumierepaycheck-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/lumierepaycheck-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    physical: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/trust-report\n  method: get\n  operationId: trustReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet-risk\n  method: get\n  operationId: walletRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n\
  \  method: post\n  operationId: watch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans/builder\n  method: post\n  operationId: buyBuilderPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/plans/business\n  method: post\n  operationId: buyBusinessPlan\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/score/batch\n  method: post\n  operationId: scoreBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/score\n  method: get\n  operationId: score\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check-payment\n  method: post\n  operationId: checkPayment\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/report\n  method: post\n  operationId: reportOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sellers\n  method: get\n  operationId: listSellers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sellers/{host}\n  method: get\n  operationId: sellerEndpoints\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats/report\n  method: get\n  operationId: reliabilityReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test-receipts\n  method: get\n  operationId: testReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints/submit\n  method: post\n  operationId: submitEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test-receipts/verify\n  method: post\n  operationId: verifyTestReceipt\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lumierepaycheck-org/agentic-access/lumierepaycheck-org-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Artificial Intelligence
- Payments
- Automation
- Agents
---
