---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 18
api_specs:
- filename: soundiq-io-agent-wallets-api-openapi.yml
  format: yaml
  label: Blue Cap Technologies Agent Wallets API
  slug: soundiq-io-agent-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundiq-io/openapi/soundiq-io-agent-wallets-api-openapi.yml
- filename: soundiq-io-mcp-api-openapi.yml
  format: yaml
  label: Blue Cap Technologies MCP API
  slug: soundiq-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundiq-io/openapi/soundiq-io-mcp-api-openapi.yml
- filename: soundiq-io-mpp-api-openapi.yml
  format: yaml
  label: Blue Cap Technologies Mpp API
  slug: soundiq-io-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundiq-io/openapi/soundiq-io-mpp-api-openapi.yml
- filename: soundiq-io-storefront-api-openapi.yml
  format: yaml
  label: Blue Cap Technologies Storefront API
  slug: soundiq-io-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundiq-io/openapi/soundiq-io-storefront-api-openapi.yml
consequence_counts:
  physical: 4
  read: 18
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blue Cap Technologies Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mpp/evidence.verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mpp/hash.compute
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mpp/schema.validate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent-wallets
operation_count: 26
overview: 'Blue Cap Technologies exposes 26 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blue Cap Technologies
provider_slug: soundiq-io
slug: soundiq-io-agentic-access
source_filename: soundiq-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/soundiq-io-openapi1.json, openapi/soundiq-io-openapi2.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 18\n    acting: 8\n  by_consequence:\n    read: 18\n    write: 4\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/bluecap.json\n  method: get\n  operationId: getMachineInfrastructurePointer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities\n  method: get\n  operationId: listCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/{capability_id}/{version}\n  method: get\n  operationId: getCapability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/health\n  method: get\n  operationId: storefrontHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/receipts/{receipt_id}/verify\n  method: get\n  operationId: verifyReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcpSseAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n \
  \ method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storefront/v1/capabilities/evidence.verify/1.0.0/invoke\n  method: post\n  operationId: invokeEvidenceVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storefront/v1/capabilities/evidence.verify/1.0.0/guide\n  method: get\n  operationId: getEvidenceVerifyGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/evidence.verify/1.0.0/proof\n\
  \  method: get\n  operationId: getEvidenceVerifyProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/evidence.verify/1.0.0/faq\n  method: get\n  operationId: getEvidenceVerifyFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-wallets\n  method: post\n  operationId: provisionAgentWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storefront/v1/capabilities/agent.wallet/1.0.0/guide\n  method: get\n  operationId: getAgentWalletGuide\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/agent.wallet/1.0.0/proof\n  method: get\n  operationId: getAgentWalletProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/agent.wallet/1.0.0/faq\n  method: get\n  operationId: getAgentWalletFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/schema.validate/1.0.0/invoke\n  method: post\n  operationId: invokeSchemaValidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /storefront/v1/capabilities/schema.validate/1.0.0/guide\n  method: get\n  operationId: getSchemaValidateGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/schema.validate/1.0.0/proof\n  method: get\n  operationId: getSchemaValidateProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/schema.validate/1.0.0/faq\n  method: get\n  operationId: getSchemaValidateFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/hash.compute/1.0.0/invoke\n  method: post\n  operationId: invokeHashCompute\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storefront/v1/capabilities/hash.compute/1.0.0/guide\n  method: get\n  operationId: getHashComputeGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/hash.compute/1.0.0/proof\n  method: get\n  operationId: getHashComputeProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storefront/v1/capabilities/hash.compute/1.0.0/faq\n  method: get\n  operationId: getHashComputeFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mpp/evidence.verify\n\
  \  method: post\n  operationId: mpp_evidence_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mpp/schema.validate\n  method: post\n  operationId: mpp_schema_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mpp/hash.compute\n  method: post\n  operationId: mpp_hash_compute\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/soundiq-io/agentic-access/soundiq-io-agentic-access.yml
summary_line: 26 operations · 8 acting
tags:
- Artificial Intelligence
- Governance
- Accountability
- Machine Commerce
- Evidence
---
