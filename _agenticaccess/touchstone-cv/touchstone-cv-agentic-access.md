---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: touchstone-cv-agent-api-openapi.yml
  format: yaml
  label: Touchstone Agent API
  slug: touchstone-cv-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-agent-api-openapi.yml
- filename: touchstone-cv-auth-api-openapi.yml
  format: yaml
  label: Touchstone Auth API
  slug: touchstone-cv-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-auth-api-openapi.yml
- filename: touchstone-cv-checkpoint-api-openapi.yml
  format: yaml
  label: Touchstone Checkpoint API
  slug: touchstone-cv-checkpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-checkpoint-api-openapi.yml
- filename: touchstone-cv-cosign-api-openapi.yml
  format: yaml
  label: Touchstone Cosign API
  slug: touchstone-cv-cosign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-cosign-api-openapi.yml
- filename: touchstone-cv-d-api-openapi.yml
  format: yaml
  label: Touchstone D API
  slug: touchstone-cv-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-d-api-openapi.yml
- filename: touchstone-cv-mcp-api-openapi.yml
  format: yaml
  label: Touchstone MCP API
  slug: touchstone-cv-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-mcp-api-openapi.yml
- filename: touchstone-cv-recorders-api-openapi.yml
  format: yaml
  label: Touchstone Recorders API
  slug: touchstone-cv-recorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-recorders-api-openapi.yml
- filename: touchstone-cv-well-known-api-openapi.yml
  format: yaml
  label: Touchstone .well Known API
  slug: touchstone-cv-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Touchstone Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agent/keys/{keyId}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/recorders
operation_count: 16
overview: 'Touchstone exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 8 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Touchstone
provider_slug: touchstone-cv
slug: touchstone-cv-agentic-access
source_filename: touchstone-cv-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/touchstone-cv-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 10\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth/colony/agent\n  method: post\n  operationId: agentLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/me\n  method: get\n  operationId: agentMe\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/recorders\n  method: get\n  operationId: agentListRecorders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/recorders\n  method: post\n  operationId: agentCreateRecorder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/recorders/{publicId}/keys\n  method: post\n  operationId: agentMintKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/recorders/{publicId}/disclosures\n  method: post\n  operationId: agentCreateDisclosure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/recorders/{publicId}/rotate-key\n  method: post\n  operationId: agentRotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/recorders/{publicId}/keys/list\n  method: get\n  operationId: agentListKeys\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/keys/{keyId}/revoke\n  method: post\n  operationId: agentRevokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /checkpoint/{id}/cosign\n  method: post\n  operationId: checkpointCosign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/touchstone/checkpoints/{publicId}\n  method: get\n  operationId: checkpointFeed\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recorders/{publicId}/entries\n  method: post\n  operationId: appendEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosign\n  method: post\n  operationId: cosign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /d/{token}\n  method: get\n  operationId: getDisclosure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /.well-known/touchstone/pubkeys/{sub}\n  method: get\n  operationId: getPubkeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/touchstone-cv/agentic-access/touchstone-cv-agentic-access.yml
summary_line: 16 operations · 10 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Security
- Data Integrity
- Audit Trail
- Black Box
---
