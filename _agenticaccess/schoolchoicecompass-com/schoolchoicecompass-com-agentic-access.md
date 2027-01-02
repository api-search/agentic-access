---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: schoolchoicecompass-com-dataset-json-api-openapi.yml
  format: yaml
  label: School Choice Compass Dataset.json API
  slug: schoolchoicecompass-com-dataset-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-dataset-json-api-openapi.yml
- filename: schoolchoicecompass-com-federal-credit-json-api-openapi.yml
  format: yaml
  label: School Choice Compass Federal Credit.json API
  slug: schoolchoicecompass-com-federal-credit-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-federal-credit-json-api-openapi.yml
- filename: schoolchoicecompass-com-jurisdictions-api-openapi.yml
  format: yaml
  label: School Choice Compass Jurisdictions API
  slug: schoolchoicecompass-com-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-jurisdictions-api-openapi.yml
- filename: schoolchoicecompass-com-jurisdictions-json-api-openapi.yml
  format: yaml
  label: School Choice Compass Jurisdictions.json API
  slug: schoolchoicecompass-com-jurisdictions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-jurisdictions-json-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: School Choice Compass Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'School Choice Compass exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: School Choice Compass
provider_slug: schoolchoicecompass-com
slug: schoolchoicecompass-com-agentic-access
source_filename: schoolchoicecompass-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/schoolchoicecompass-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /dataset.json\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jurisdictions.json\n  method: get\n  operationId: listJurisdictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jurisdictions/{code}.json\n  method: get\n \
  \ operationId: getJurisdiction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jurisdictions/{listCode}/schools.json\n  method: get\n  operationId: listSchools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /federal-credit.json\n  method: get\n  operationId: getFederalCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/schoolchoicecompass-com/agentic-access/schoolchoicecompass-com-agentic-access.yml
summary_line: 5 operations
tags:
- Education
- Data
- Open Data
- School Choice
---
