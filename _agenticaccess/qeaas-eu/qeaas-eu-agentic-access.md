---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: qeaas-eu-admin-api-openapi.yml
  format: yaml
  label: Q-EaaS Admin API
  slug: qeaas-eu-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-admin-api-openapi.yml
- filename: qeaas-eu-developer-api-openapi.yml
  format: yaml
  label: Q-EaaS Developer API
  slug: qeaas-eu-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-developer-api-openapi.yml
- filename: qeaas-eu-kem-api-openapi.yml
  format: yaml
  label: Q-EaaS Kem API
  slug: qeaas-eu-kem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-kem-api-openapi.yml
- filename: qeaas-eu-public-api-openapi.yml
  format: yaml
  label: Q-EaaS Public API
  slug: qeaas-eu-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-public-api-openapi.yml
- filename: qeaas-eu-verify-api-openapi.yml
  format: yaml
  label: Q-EaaS Verify API
  slug: qeaas-eu-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-verify-api-openapi.yml
consequence_counts:
  read: 6
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Q-EaaS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/keys/revoke
operation_count: 14
overview: 'Q-EaaS exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Q-EaaS
provider_slug: qeaas-eu
slug: qeaas-eu-agentic-access
source_filename: qeaas-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/qeaas-eu-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random\n  method: get\n  operationId: random_endpoint_random_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dice\n\
  \  method: post\n  operationId: dice_endpoint_dice_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/random/bytes\n  method: get\n  operationId: v1_random_bytes_v1_random_bytes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  operationId: verify_v1_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pubkey\n  method: get\n  operationId: pubkey_v1_pubkey_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/ingest\n  method: post\n  operationId: admin_ingest_admin_ingest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/purge\n  method: post\n  operationId: admin_purge_admin_purge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys\n  method: post\n  operationId: admin_mint_key_admin_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys/revoke\n  method: post\n  operationId: admin_revoke_key_admin_keys_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/kem/keypair\n  method: post\n  operationId: kem_keypair_v1_kem_keypair_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kem/encapsulate\n\
  \  method: post\n  operationId: kem_encapsulate_v1_kem_encapsulate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/tools\n  method: get\n  operationId: agent_tools_v1_agent_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/manifest\n  method: get\n  operationId: agent_manifest_v1_agent_manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/qeaas-eu/agentic-access/qeaas-eu-agentic-access.yml
summary_line: 14 operations · 8 acting · 1 human-in-the-loop
tags:
- Quantum
- Entropy
- Randomness
- QRNG
- Cryptography
---
