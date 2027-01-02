---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: fluxapay-xyz-account-api-openapi.yml
  format: yaml
  label: FluxA Account API
  slug: fluxapay-xyz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-account-api-openapi.yml
- filename: fluxapay-xyz-agent-api-openapi.yml
  format: yaml
  label: FluxA Agent API
  slug: fluxapay-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-agent-api-openapi.yml
- filename: fluxapay-xyz-ask-api-openapi.yml
  format: yaml
  label: FluxA Ask API
  slug: fluxapay-xyz-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-ask-api-openapi.yml
- filename: fluxapay-xyz-discovery-api-openapi.yml
  format: yaml
  label: FluxA Discovery API
  slug: fluxapay-xyz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-discovery-api-openapi.yml
- filename: fluxapay-xyz-llm-api-openapi.yml
  format: yaml
  label: FluxA LLM API
  slug: fluxapay-xyz-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-llm-api-openapi.yml
- filename: fluxapay-xyz-mandates-api-openapi.yml
  format: yaml
  label: FluxA Mandates API
  slug: fluxapay-xyz-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-mandates-api-openapi.yml
- filename: fluxapay-xyz-mcp-api-openapi.yml
  format: yaml
  label: FluxA MCP API
  slug: fluxapay-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-mcp-api-openapi.yml
- filename: fluxapay-xyz-paid-apis-api-openapi.yml
  format: yaml
  label: FluxA Paid APIs API
  slug: fluxapay-xyz-paid-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-paid-apis-api-openapi.yml
- filename: fluxapay-xyz-payment-api-openapi.yml
  format: yaml
  label: FluxA Payment API
  slug: fluxapay-xyz-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payment-api-openapi.yml
- filename: fluxapay-xyz-payment-links-api-openapi.yml
  format: yaml
  label: FluxA Payment Links API
  slug: fluxapay-xyz-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payment-links-api-openapi.yml
- filename: fluxapay-xyz-payouts-api-openapi.yml
  format: yaml
  label: FluxA Payouts API
  slug: fluxapay-xyz-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payouts-api-openapi.yml
- filename: fluxapay-xyz-refresh-api-openapi.yml
  format: yaml
  label: FluxA Refresh API
  slug: fluxapay-xyz-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-refresh-api-openapi.yml
- filename: fluxapay-xyz-refundlink-api-openapi.yml
  format: yaml
  label: FluxA Refundlink API
  slug: fluxapay-xyz-refundlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-refundlink-api-openapi.yml
- filename: fluxapay-xyz-register-api-openapi.yml
  format: yaml
  label: FluxA Register API
  slug: fluxapay-xyz-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-register-api-openapi.yml
- filename: fluxapay-xyz-verify-vc-api-openapi.yml
  format: yaml
  label: FluxA Verify Vc API
  slug: fluxapay-xyz-verify-vc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-verify-vc-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FluxA Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'FluxA exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FluxA
provider_slug: fluxapay-xyz
slug: fluxapay-xyz-agentic-access
source_filename: fluxapay-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/fluxapay-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 9\n    acting: 4\n  by_consequence:\n    read: 9\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/discover\n  method: get\n  operationId: discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discover/endpoints\n  method: get\n  operationId: searchEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discover/endpoints/{id}\n\
  \  method: get\n  operationId: getEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm/v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm/wallet/balances\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{provider}\n  method: get\n  operationId: getProviderSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{provider}/{path}\n  method: get\n  operationId: callApiGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{provider}/{path}\n  method: post\n  operationId: callApiPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ask\n  method: get\n  operationId: askPublishedWebsiteGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askPublishedWebsitePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callWebsiteMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fluxapay-xyz/agentic-access/fluxapay-xyz-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Payments
- Artificial Intelligence
- Agents
- Infrastructure
---
