---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: knossot-org-credits-api-openapi.yml
  format: yaml
  label: Knossot Credits API
  slug: knossot-org-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knossot-org/openapi/knossot-org-credits-api-openapi.yml
- filename: knossot-org-keys-api-openapi.yml
  format: yaml
  label: Knossot Keys API
  slug: knossot-org-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knossot-org/openapi/knossot-org-keys-api-openapi.yml
- filename: knossot-org-knossot-agent-api-api-openapi.yml
  format: yaml
  label: Knossot Knossot Agent API
  slug: knossot-org-knossot-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knossot-org/openapi/knossot-org-knossot-agent-api-api-openapi.yml
- filename: knossot-org-recommendations-api-openapi.yml
  format: yaml
  label: Knossot Recommendations API
  slug: knossot-org-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knossot-org/openapi/knossot-org-recommendations-api-openapi.yml
- filename: knossot-org-regions-api-openapi.yml
  format: yaml
  label: Knossot Regions API
  slug: knossot-org-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knossot-org/openapi/knossot-org-regions-api-openapi.yml
- filename: knossot-org-usage-api-openapi.yml
  format: yaml
  label: Knossot Usage API
  slug: knossot-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knossot-org/openapi/knossot-org-usage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Knossot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credits/checkout
operation_count: 8
overview: 'Knossot exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Knossot
provider_slug: knossot-org
slug: knossot-org-agentic-access
source_filename: knossot-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/knossot-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regions\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/device\n  method: post\n  operationId:\
  \ startKeyRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/token\n  method: post\n  operationId: pollForKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recommendations\n  method: post\n  operationId: recommendEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits/checkout\n  method: post\n  operationId: startCreditCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits/checkout/{id}\n  method: get\n  operationId: getCreditCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/knossot-org/agentic-access/knossot-org-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Community
- Event
- Calendar
- Hudson Valley
- Non-commercial
---
