---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 11
api_specs:
- filename: chainchoice-io-compliance-api-openapi.yml
  format: yaml
  label: ChainChoice Compliance API
  slug: chainchoice-io-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-compliance-api-openapi.yml
- filename: chainchoice-io-partners-api-openapi.yml
  format: yaml
  label: ChainChoice Partners API
  slug: chainchoice-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-partners-api-openapi.yml
- filename: chainchoice-io-published-data-api-openapi.yml
  format: yaml
  label: ChainChoice Published data API
  slug: chainchoice-io-published-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-published-data-api-openapi.yml
- filename: chainchoice-io-receipts-api-openapi.yml
  format: yaml
  label: ChainChoice Receipts API
  slug: chainchoice-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-receipts-api-openapi.yml
- filename: chainchoice-io-recommendations-api-openapi.yml
  format: yaml
  label: ChainChoice Recommendations API
  slug: chainchoice-io-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-recommendations-api-openapi.yml
- filename: chainchoice-io-signed-documents-api-openapi.yml
  format: yaml
  label: ChainChoice Signed documents API
  slug: chainchoice-io-signed-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-signed-documents-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChainChoice Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/explorer
operation_count: 16
overview: 'ChainChoice exposes 16 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChainChoice
provider_slug: chainchoice-io
slug: chainchoice-io-agentic-access
source_filename: chainchoice-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/chainchoice-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 11\n    acting: 5\n  by_consequence:\n    read: 11\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/recommend\n  method: post\n  operationId: recommend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - recommend\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts/{id}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - receipts.read\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts/{id}/explanation\n  method: get\n  operationId: getReceiptExplanation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/{sessionId}\n  method: delete\n  operationId: deleteUserData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/audit\n  method: get\n  operationId: readAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner-outcome\n  method: post\n  operationId: partnerOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/imprint\n  method: get\n  operationId: getImprint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/affiliate-disclosure\n  method: get\n  operationId: getAffiliateDisclosure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: post\n  operationId: verifyReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: post\n  operationId: searchHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/explorer\n  method: get\n  operationId: getExplorer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/explorer\n  method: post\n  operationId: postExplorer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/rankings.json\n  method: get\n  operationId: getRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/evidence/{category}.json\n  method: get\n  operationId: getEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chainchoice-io/agentic-access/chainchoice-io-agentic-access.yml
summary_line: 16 operations · 5 acting
tags:
- Company
- Cryptocurrency
- Comparison
- Rankings
- Recommendations
- MCP
- Open Data
- Digital Assets
---
