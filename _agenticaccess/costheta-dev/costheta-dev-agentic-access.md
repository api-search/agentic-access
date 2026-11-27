---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 20
api_specs:
- filename: costheta-dev-dada-api-openapi.yml
  format: yaml
  label: costheta Dada API
  slug: costheta-dev-dada-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-dada-api-openapi.yml
- filename: costheta-dev-fastapi-api-openapi.yml
  format: yaml
  label: costheta Fast API
  slug: costheta-dev-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-fastapi-api-openapi.yml
- filename: costheta-dev-federation-api-openapi.yml
  format: yaml
  label: costheta Federation API
  slug: costheta-dev-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-federation-api-openapi.yml
- filename: costheta-dev-keys-api-openapi.yml
  format: yaml
  label: costheta Keys API
  slug: costheta-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-keys-api-openapi.yml
- filename: costheta-dev-llms-txt-api-openapi.yml
  format: yaml
  label: costheta Llms.txt API
  slug: costheta-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-llms-txt-api-openapi.yml
- filename: costheta-dev-mcp-api-openapi.yml
  format: yaml
  label: costheta MCP API
  slug: costheta-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-mcp-api-openapi.yml
- filename: costheta-dev-muon-api-openapi.yml
  format: yaml
  label: costheta Muon API
  slug: costheta-dev-muon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-muon-api-openapi.yml
- filename: costheta-dev-pulse-api-openapi.yml
  format: yaml
  label: costheta Pulse API
  slug: costheta-dev-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-pulse-api-openapi.yml
- filename: costheta-dev-state-api-openapi.yml
  format: yaml
  label: costheta State API
  slug: costheta-dev-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-state-api-openapi.yml
- filename: costheta-dev-stream-api-openapi.yml
  format: yaml
  label: costheta Stream API
  slug: costheta-dev-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-stream-api-openapi.yml
- filename: costheta-dev-support-js-api-openapi.yml
  format: yaml
  label: costheta Support.js API
  slug: costheta-dev-support-js-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-support-js-api-openapi.yml
- filename: costheta-dev-v-api-openapi.yml
  format: yaml
  label: costheta V API
  slug: costheta-dev-v-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-v-api-openapi.yml
- filename: costheta-dev-why-api-openapi.yml
  format: yaml
  label: costheta Why API
  slug: costheta-dev-why-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-why-api-openapi.yml
consequence_counts:
  read: 20
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: costheta Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'costheta exposes 23 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: costheta
provider_slug: costheta-dev
slug: costheta-dev-agentic-access
source_filename: costheta-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/costheta-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 20\n    acting: 3\n  by_consequence:\n    read: 20\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: site_index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support.js\n  method: get\n  operationId: site_support_support_js_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pulse/latest\n  method: get\n\
  \  operationId: latest_pulse_feed_pulse_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream\n  method: get\n  operationId: stream_endpoint_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: get_llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dada\n  method: get\n  operationId: dada_page_dada_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dada/version\n  method: get\n  operationId: dada_version_dada_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dada/draw\n  method: post\n  operationId: dada_draw_api_dada_draw_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dada/certificate/{result_id}\n  method: get\n  operationId: dada_certificate_dada_certificate__result_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dada/event-certificate/{result_id}\n  method: get\n  operationId: dada_event_certificate_dada_event_certificate__result_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /why\n  method: get\n  operationId: why_page_why_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /federation\n  method: get\n  operationId: federation_page_federation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /muon/state\n  method: get\n  operationId: get_state_muon_state_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /state\n  method: get\n  operationId: get_state_state_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /muon/keys\n  method: get\n  operationId: get_keys_muon_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: get\n  operationId: get_keys_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /muon/v/{muon_id}\n  method: get\n  operationId: get_certificate_muon_v__muon_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v/{muon_id}\n  method: get\n  operationId: get_certificate_v__muon_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /muon/mcp\n  method: get\n  operationId: mcp_get_not_sse_muon_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /muon/mcp\n\
  \  method: post\n  operationId: mcp_endpoint_muon_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcp_get_not_sse_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_endpoint_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{asset_name}\n  method: get\n  operationId: site_asset__asset_name__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/costheta-dev/agentic-access/costheta-dev-agentic-access.yml
summary_line: 23 operations · 3 acting
tags:
- Company
- Randomness
- Verifiable Randomness
- Cryptography
- Post-Quantum Cryptography
- AI Agents
- MCP
- x402
---
