---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 19
api_specs:
- filename: fetchgate-dev-buy-api-openapi.yml
  format: yaml
  label: Fetchgate Buy API
  slug: fetchgate-dev-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-buy-api-openapi.yml
- filename: fetchgate-dev-download-api-openapi.yml
  format: yaml
  label: Fetchgate Download API
  slug: fetchgate-dev-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-download-api-openapi.yml
- filename: fetchgate-dev-llms-txt-api-openapi.yml
  format: yaml
  label: Fetchgate Llms.txt API
  slug: fetchgate-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-llms-txt-api-openapi.yml
- filename: fetchgate-dev-mcp-api-openapi.yml
  format: yaml
  label: Fetchgate MCP API
  slug: fetchgate-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-mcp-api-openapi.yml
- filename: fetchgate-dev-meta-api-openapi.yml
  format: yaml
  label: Fetchgate Meta API
  slug: fetchgate-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-meta-api-openapi.yml
- filename: fetchgate-dev-openapi-json-api-openapi.yml
  format: yaml
  label: Fetchgate Openapi.json API
  slug: fetchgate-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-openapi-json-api-openapi.yml
- filename: fetchgate-dev-products-api-openapi.yml
  format: yaml
  label: Fetchgate Products API
  slug: fetchgate-dev-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-products-api-openapi.yml
- filename: fetchgate-dev-read-api-openapi.yml
  format: yaml
  label: Fetchgate Read API
  slug: fetchgate-dev-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-read-api-openapi.yml
- filename: fetchgate-dev-scan-api-openapi.yml
  format: yaml
  label: Fetchgate Scan API
  slug: fetchgate-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-scan-api-openapi.yml
- filename: fetchgate-dev-token-api-openapi.yml
  format: yaml
  label: Fetchgate Token API
  slug: fetchgate-dev-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-token-api-openapi.yml
- filename: fetchgate-dev-x402-api-openapi.yml
  format: yaml
  label: Fetchgate X402 API
  slug: fetchgate-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-x402-api-openapi.yml
consequence_counts:
  read: 19
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fetchgate Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Fetchgate exposes 21 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fetchgate
provider_slug: fetchgate-dev
slug: fetchgate-dev-agentic-access
source_filename: fetchgate-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fetchgate-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 19\n    acting: 2\n  by_consequence:\n    read: 19\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/read\n  method: get\n  operationId: readUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scan\n  method: get\n  operationId: scanUrlForInjection\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scan\n  method: post\n  operationId: scanTextForInjection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/search\n  method: get\n  operationId: searchX402Services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/check\n  method: get\n  operationId: checkX402Endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token/check\n  method: get\n  operationId: checkBaseToken\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/x402-registry-2026-10-04\n  method: get\n  operationId: buy_x402_registry_2026_10_04\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/prompt-injection-test-corpus\n  method: get\n  operationId: buy_prompt_injection_test_corpus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/mcp-registry-2026-08-22\n  method: get\n  operationId: buy_mcp_registry_2026_08_22\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/agent-eval-harness-templates\n  method: get\n  operationId: buy_agent_eval_harness_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/prompt-injection-defenses-playbook\n  method: get\n  operationId: buy_prompt_injection_defenses_playbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/x402-quickstart-2026-08-23\n  method: get\n  operationId: buy_x402_quickstart_2026_08_23\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/mcp-tool-inventory-2026-08-28\n  method: get\n  operationId: buy_mcp_tool_inventory_2026_08_28\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buy/agent-web-report-2026-q3\n  method: get\n  operationId: buy_agent_web_report_2026_q3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/download/{id}\n  method: get\n  operationId: downloadProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpSseNotOffered\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fetchgate-dev/agentic-access/fetchgate-dev-agentic-access.yml
summary_line: 21 operations · 2 acting
tags:
- Digital Goods
- Payments
- AI Agents
- Marketplace
---
