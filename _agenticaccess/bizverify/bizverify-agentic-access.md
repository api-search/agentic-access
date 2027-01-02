---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 14
api_specs:
- filename: bizverify-account-api-openapi.yml
  format: yaml
  label: BizVerify Account API
  slug: bizverify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-account-api-openapi.yml
- filename: bizverify-auth-api-openapi.yml
  format: yaml
  label: BizVerify Auth API
  slug: bizverify-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-auth-api-openapi.yml
- filename: bizverify-billing-api-openapi.yml
  format: yaml
  label: BizVerify Billing API
  slug: bizverify-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-billing-api-openapi.yml
- filename: bizverify-entities-api-openapi.yml
  format: yaml
  label: BizVerify Entities API
  slug: bizverify-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-entities-api-openapi.yml
- filename: bizverify-meta-api-openapi.yml
  format: yaml
  label: BizVerify Meta API
  slug: bizverify-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-meta-api-openapi.yml
- filename: bizverify-public-api-openapi.yml
  format: yaml
  label: BizVerify Public API
  slug: bizverify-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-public-api-openapi.yml
- filename: bizverify-search-api-openapi.yml
  format: yaml
  label: BizVerify Search API
  slug: bizverify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-search-api-openapi.yml
- filename: bizverify-tools-api-openapi.yml
  format: yaml
  label: BizVerify Tools API
  slug: bizverify-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-tools-api-openapi.yml
- filename: bizverify-verification-api-openapi.yml
  format: yaml
  label: BizVerify Verification API
  slug: bizverify-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-verification-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: BizVerify Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/keys/{keyId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/purchase
operation_count: 21
overview: 'BizVerify exposes 21 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 5 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BizVerify
provider_slug: bizverify
slug: bizverify-agentic-access
source_filename: bizverify-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/bizverify-account-api-openapi.yml, openapi/bizverify-auth-api-openapi.yml, openapi/bizverify-billing-api-openapi.yml,\n  openapi/bizverify-entities-api-openapi.yml, openapi/bizverify-meta-api-openapi.yml, openapi/bizverify-public-api-openapi.yml,\n  openapi/bizverify-search-api-openapi.yml, openapi/bizverify-tools-api-openapi.yml, openapi/bizverify-verification-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 14\n    acting: 7\n  by_consequence:\n    read: 14\n    write: 5\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/account/\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/\n  method: patch\n  operationId: updateEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/usage\n  method: get\n  operationId: getUsageStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/data-export\n  method: get\n  operationId: getDataExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/keys/{keyId}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/request-access\n  method: post\n  operationId: requestAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/auth/verify-access\n  method: post\n  operationId: verifyAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/purchase\n  method: post\n  operationId: purchaseCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entity/{entityId}\n\
  \  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entity/{entityId}/history\n  method: get\n  operationId: getEntityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jurisdictions\n  method: get\n  operationId: listJurisdictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config\n  method: get\n  operationId: getConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: searchEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/openai.json\n  method: get\n  operationId: getOpenAiToolDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/anthropic.json\n  method: get\n  operationId: getAnthropicToolDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  operationId: verifyBusiness\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify/status/{jobId}\n  method: get\n  operationId: getVerificationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bizverify/agentic-access/bizverify-agentic-access.yml
summary_line: 21 operations · 7 acting · 1 human-in-the-loop
tags:
- Business Verification
- KYB
- Entity Verification
- Compliance
- MCP
- Agent-Native
- Developer Tools
---
