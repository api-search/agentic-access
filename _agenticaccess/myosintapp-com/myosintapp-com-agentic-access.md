---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: myosintapp-com-case-files-json-api-openapi.yml
  format: yaml
  label: MyOSINT Case Files.json API
  slug: myosintapp-com-case-files-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-case-files-json-api-openapi.yml
- filename: myosintapp-com-index-json-api-openapi.yml
  format: yaml
  label: MyOSINT Index.json API
  slug: myosintapp-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-index-json-api-openapi.yml
- filename: myosintapp-com-latest-json-api-openapi.yml
  format: yaml
  label: MyOSINT Latest.json API
  slug: myosintapp-com-latest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-latest-json-api-openapi.yml
- filename: myosintapp-com-stats-json-api-openapi.yml
  format: yaml
  label: MyOSINT Stats.json API
  slug: myosintapp-com-stats-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-stats-json-api-openapi.yml
- filename: myosintapp-com-breaches-api-openapi.yml
  format: yaml
  label: MyOSINT Breaches API
  slug: myosintapp-com-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-breaches-api-openapi.yml
- filename: myosintapp-com-breaches-json-api-openapi.yml
  format: yaml
  label: MyOSINT Breaches.json API
  slug: myosintapp-com-breaches-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-breaches-json-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyOSINT Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'MyOSINT exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyOSINT
provider_slug: myosintapp-com
slug: myosintapp-com-agentic-access
source_filename: myosintapp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/myosintapp-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /breaches.json\n  method: get\n  operationId: listBreaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /breaches/{slug}.json\n  method: get\n  operationId: getBreach\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest.json\n  method: get\n  operationId: listLatestBreaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case-files.json\n  method: get\n  operationId: listCaseFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats.json\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/myosintapp-com/agentic-access/myosintapp-com-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- OSINT
- Security
- Privacy
- Open Source
---
