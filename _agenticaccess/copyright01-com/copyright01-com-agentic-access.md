---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: copyright01-com-api-keys-api-openapi.yml
  format: yaml
  label: Copyright01 Api Keys API
  slug: copyright01-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyright01-com/openapi/copyright01-com-api-keys-api-openapi.yml
- filename: copyright01-com-deposits-api-openapi.yml
  format: yaml
  label: Copyright01 Deposits API
  slug: copyright01-com-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyright01-com/openapi/copyright01-com-deposits-api-openapi.yml
- filename: copyright01-com-me-api-openapi.yml
  format: yaml
  label: Copyright01 Me API
  slug: copyright01-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyright01-com/openapi/copyright01-com-me-api-openapi.yml
- filename: copyright01-com-verify-api-openapi.yml
  format: yaml
  label: Copyright01 Verify API
  slug: copyright01-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyright01-com/openapi/copyright01-com-verify-api-openapi.yml
- filename: copyright01-com-verify-hash-api-openapi.yml
  format: yaml
  label: Copyright01 Verify Hash API
  slug: copyright01-com-verify-hash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyright01-com/openapi/copyright01-com-verify-hash-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Copyright01 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deposits
operation_count: 9
overview: 'Copyright01 exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Copyright01
provider_slug: copyright01-com
slug: copyright01-com-agentic-access
source_filename: copyright01-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/copyright01-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    physical: 1\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /deposits\n  method: get\n  operationId: listDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits\n  method: post\n  operationId: createDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n    \
  \  purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deposits/{id}\n  method: get\n  operationId: getDeposit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify-hash\n  method: post\n  operationId: verifyHash\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify/{code}\n  method: get\n  operationId: verifyCertificate\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{id}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/copyright01-com/agentic-access/copyright01-com-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Copyright
- Intellectual Property
- Timestamping
- Proof Of Authorship
- Certificates
- MCP
- REST API
---
