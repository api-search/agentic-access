---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: x-ego-com-proof-of-human-api-openapi.yml
  format: yaml
  label: X-EGO Proof Of Human API
  slug: x-ego-com-proof-of-human-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-proof-of-human-api-openapi.yml
- filename: x-ego-com-verify-action-api-openapi.yml
  format: yaml
  label: X-EGO Verify Action API
  slug: x-ego-com-verify-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-verify-action-api-openapi.yml
- filename: x-ego-com-verify-proof-api-openapi.yml
  format: yaml
  label: X-EGO Verify Proof API
  slug: x-ego-com-verify-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-verify-proof-api-openapi.yml
- filename: x-ego-com-well-known-api-openapi.yml
  format: yaml
  label: X-EGO .well Known API
  slug: x-ego-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-well-known-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: X-EGO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'X-EGO exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: X-EGO
provider_slug: x-ego-com
slug: x-ego-com-agentic-access
source_filename: x-ego-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/api.x-ego.com.json, openapi/x-ego-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 4\n    connected: 6\n  by_consequence:\n    write: 4\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /verify-proof\n  method: post\n  operationId: verifyProof\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-proof\n  method: get\n  operationId: verifyProofDiscovery\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify-action\n  method: post\n  operationId: verifyAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-action\n  method: get\n  operationId: verifyActionDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: x402Catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify-proof\n  method: post\n  operationId: verifyProof\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-proof\n  method: get\n  operationId: verifyProofDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify-action\n  method: post\n  operationId: verifyAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-action\n  method: get\n  operationId: verifyActionDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: x402Catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/x-ego-com/agentic-access/x-ego-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Company
- Human Verification
- Artificial Intelligence
- Privacy
- Cryptography
---
