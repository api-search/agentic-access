---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: movahedi-ca-breach-deadlines-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Breach Deadlines API
  slug: movahedi-ca-breach-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-breach-deadlines-api-openapi.yml
- filename: movahedi-ca-cookies-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Cookies API
  slug: movahedi-ca-cookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-cookies-api-openapi.yml
- filename: movahedi-ca-crawlers-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Crawlers API
  slug: movahedi-ca-crawlers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-crawlers-api-openapi.yml
- filename: movahedi-ca-enforcement-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Enforcement API
  slug: movahedi-ca-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-enforcement-api-openapi.yml
- filename: movahedi-ca-glossary-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Glossary API
  slug: movahedi-ca-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-glossary-api-openapi.yml
- filename: movahedi-ca-health-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Health API
  slug: movahedi-ca-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-health-api-openapi.yml
- filename: movahedi-ca-law25-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Law25 API
  slug: movahedi-ca-law25-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-law25-api-openapi.yml
- filename: movahedi-ca-openapi-json-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Openapi.json API
  slug: movahedi-ca-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-openapi-json-api-openapi.yml
- filename: movahedi-ca-terms-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Terms API
  slug: movahedi-ca-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-terms-api-openapi.yml
- filename: movahedi-ca-vm-health-api-openapi.yml
  format: yaml
  label: Mohammad Movahedi Vm Health API
  slug: movahedi-ca-vm-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movahedi-ca/openapi/movahedi-ca-vm-health-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mohammad Movahedi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Mohammad Movahedi exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mohammad Movahedi
provider_slug: movahedi-ca
slug: movahedi-ca-agentic-access
source_filename: movahedi-ca-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/movahedi-ca-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /enforcement\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enforcement/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /glossary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /glossary/{term}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /law25/checklist\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cookies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cookies/classify\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawlers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawlers/meta\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawlers/{token}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /breach-deadlines\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vm-health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/movahedi-ca/agentic-access/movahedi-ca-agentic-access.yml
summary_line: 15 operations
tags:
- Privacy
- AI Governance
- Consulting
- Mississauga
- Canada
---
