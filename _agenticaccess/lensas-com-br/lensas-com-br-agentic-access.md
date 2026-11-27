---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: lensas-com-br-calculate-decentration-api-openapi.yml
  format: yaml
  label: LensAs Calculate Decentration API
  slug: lensas-com-br-calculate-decentration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensas-com-br/openapi/lensas-com-br-calculate-decentration-api-openapi.yml
- filename: lensas-com-br-calculate-prism-api-openapi.yml
  format: yaml
  label: LensAs Calculate Prism API
  slug: lensas-com-br-calculate-prism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensas-com-br/openapi/lensas-com-br-calculate-prism-api-openapi.yml
- filename: lensas-com-br-get-optical-topic-api-openapi.yml
  format: yaml
  label: LensAs Get Optical Topic API
  slug: lensas-com-br-get-optical-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensas-com-br/openapi/lensas-com-br-get-optical-topic-api-openapi.yml
- filename: lensas-com-br-search-optical-knowledge-api-openapi.yml
  format: yaml
  label: LensAs Search Optical Knowledge API
  slug: lensas-com-br-search-optical-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensas-com-br/openapi/lensas-com-br-search-optical-knowledge-api-openapi.yml
- filename: lensas-com-br-transpose-prescription-api-openapi.yml
  format: yaml
  label: LensAs Transpose Prescription API
  slug: lensas-com-br-transpose-prescription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensas-com-br/openapi/lensas-com-br-transpose-prescription-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LensAs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'LensAs exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LensAs
provider_slug: lensas-com-br
slug: lensas-com-br-agentic-access
source_filename: lensas-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lensas-com-br-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search_optical_knowledge\n  method: post\n  operationId: search_optical_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_optical_topic\n  method: post\n  operationId: get_optical_topic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/transpose_prescription\n  method: post\n  operationId: transpose_prescription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calculate_decentration\n  method: post\n  operationId: calculate_decentration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calculate_prism\n  method: post\n  operationId: calculate_prism\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lensas-com-br/agentic-access/lensas-com-br-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Optical
- Software-as-a-Service
- Artificial Intelligence
- Retail
- Healthcare
---
