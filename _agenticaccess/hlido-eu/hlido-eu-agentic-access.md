---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: hlido-eu-directory-api-openapi.yml
  format: yaml
  label: Hlido Directory API
  slug: hlido-eu-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hlido-eu/openapi/hlido-eu-directory-api-openapi.yml
- filename: hlido-eu-incidents-api-openapi.yml
  format: yaml
  label: Hlido Incidents API
  slug: hlido-eu-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hlido-eu/openapi/hlido-eu-incidents-api-openapi.yml
- filename: hlido-eu-ops-api-openapi.yml
  format: yaml
  label: Hlido Ops API
  slug: hlido-eu-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hlido-eu/openapi/hlido-eu-ops-api-openapi.yml
- filename: hlido-eu-recommendations-api-openapi.yml
  format: yaml
  label: Hlido Recommendations API
  slug: hlido-eu-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hlido-eu/openapi/hlido-eu-recommendations-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hlido Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Hlido exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hlido
provider_slug: hlido-eu
slug: hlido-eu-agentic-access
source_filename: hlido-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hlido-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 2\n    connected: 9\n  by_consequence:\n    write: 2\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /recommend\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /categories\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/public\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/feed.xml\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hlido-eu/agentic-access/hlido-eu-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Satellite
- Artificial Intelligence
- Earth Observation
- Czech
- Startups
---
