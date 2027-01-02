---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 3
api_specs:
- filename: untax-io-audits-api-openapi.yml
  format: yaml
  label: Untax Audits API
  slug: untax-io-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-audits-api-openapi.yml
- filename: untax-io-escrow-api-openapi.yml
  format: yaml
  label: Untax Escrow API
  slug: untax-io-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-escrow-api-openapi.yml
- filename: untax-io-evidence-api-openapi.yml
  format: yaml
  label: Untax Evidence API
  slug: untax-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-evidence-api-openapi.yml
- filename: untax-io-mcp-api-openapi.yml
  format: yaml
  label: Untax MCP API
  slug: untax-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-mcp-api-openapi.yml
- filename: untax-io-microtransactions-api-openapi.yml
  format: yaml
  label: Untax Microtransactions API
  slug: untax-io-microtransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-microtransactions-api-openapi.yml
- filename: untax-io-oauth-api-openapi.yml
  format: yaml
  label: Untax OAuth API
  slug: untax-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-oauth-api-openapi.yml
- filename: untax-io-pay-api-openapi.yml
  format: yaml
  label: Untax Pay API
  slug: untax-io-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-pay-api-openapi.yml
- filename: untax-io-properties-api-openapi.yml
  format: yaml
  label: Untax Properties API
  slug: untax-io-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-properties-api-openapi.yml
- filename: untax-io-veteran-api-openapi.yml
  format: yaml
  label: Untax Veteran API
  slug: untax-io-veteran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-veteran-api-openapi.yml
- filename: untax-io-webhooks-api-openapi.yml
  format: yaml
  label: Untax Webhooks API
  slug: untax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Untax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/veteran/audit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pay/complete
operation_count: 14
overview: 'Untax exposes 14 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 9 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Untax
provider_slug: untax-io
slug: untax-io-agentic-access
source_filename: untax-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/untax-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 11\n    connected: 3\n  by_consequence:\n    write: 9\n    safety-critical: 1\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/audits/property\n  method: post\n  operationId: auditPropertyTax\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/escrow/upload\n  method: post\n  operationId: extractEscrowDisclosure\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/evidence/upload\n  method: post\n  operationId: extractConditionEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/microtransactions/audit\n  method: post\n  operationId: auditMicrotransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /api/v1/microtransactions/execute\n  method: post\n  operationId: executeMicrotransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/properties/opportunities/recheck\n  method: post\n  operationId: recheckPropertyOpportunities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/veteran/audit\n  method: post\n  operationId: checkVeteranRelief\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/webhooks/stripe\n  method: post\n  operationId: stripeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools\n  method: get\n  operationId: listMcpTools\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauthTokenExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay\n  method: get\n  operationId: getOneTapCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay/complete\n  method: post\n  operationId: completeOneTapCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/untax-io/agentic-access/untax-io-agentic-access.yml
summary_line: 14 operations · 11 acting · 1 human-in-the-loop
tags:
- Company
- Property Tax
- Veteran Owned
- Real Estate
- Financial Tech
---
