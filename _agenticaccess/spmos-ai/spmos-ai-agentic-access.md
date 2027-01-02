---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 9
api_specs:
- filename: spmos-ai-health-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Health API
  slug: spmos-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-health-api-openapi.yml
- filename: spmos-ai-livez-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Livez API
  slug: spmos-ai-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-livez-api-openapi.yml
- filename: spmos-ai-messages-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Messages API
  slug: spmos-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-messages-api-openapi.yml
- filename: spmos-ai-readyz-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Readyz API
  slug: spmos-ai-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-readyz-api-openapi.yml
- filename: spmos-ai-responses-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Responses API
  slug: spmos-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-responses-api-openapi.yml
- filename: spmos-ai-spm-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Spm API
  slug: spmos-ai-spm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-spm-api-openapi.yml
- filename: spmos-ai-well-known-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. .well Known API
  slug: spmos-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-well-known-api-openapi.yml
- filename: spmos-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Chat Completions API
  slug: spmos-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veridical Tech, Inc. Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Veridical Tech, Inc. exposes 12 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veridical Tech, Inc.
provider_slug: spmos-ai
slug: spmos-ai-agentic-access
source_filename: spmos-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/spmos-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 9\n    acting: 3\n  by_consequence:\n    read: 9\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: livez_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /livez\n  method: get\n  operationId: livez_livez_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readiness_readyz_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/spm-evidence-keys.json\n  method: get\n  operationId: evidence_public_keys__well_known_spm_evidence_keys_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: mcp_protected_resource_metadata__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcp_server_card__well_known_mcp_server_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /.well-known/glama.json\n  method: get\n  operationId: mcp_glama_card__well_known_glama_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: chat_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: responses_v1_responses_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n\
  \  method: post\n  operationId: messages_v1_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spm/requests\n  method: get\n  operationId: list_receipts_v1_spm_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spm/requests/{receipt_id}\n  method: get\n  operationId: get_receipt_v1_spm_requests__receipt_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/spmos-ai/agentic-access/spmos-ai-agentic-access.yml
summary_line: 12 operations · 3 acting
tags:
- Artificial Intelligence
- Memory
- Governance
- Enterprise
- Long Term
---
