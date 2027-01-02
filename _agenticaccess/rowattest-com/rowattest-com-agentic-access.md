---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: rowattest-com-attestations-api-openapi.yml
  format: yaml
  label: RowAttest Attestations API
  slug: rowattest-com-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-attestations-api-openapi.yml
- filename: rowattest-com-projects-api-openapi.yml
  format: yaml
  label: RowAttest Projects API
  slug: rowattest-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-projects-api-openapi.yml
- filename: rowattest-com-runs-api-openapi.yml
  format: yaml
  label: RowAttest Runs API
  slug: rowattest-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-runs-api-openapi.yml
- filename: rowattest-com-verify-api-openapi.yml
  format: yaml
  label: RowAttest Verify API
  slug: rowattest-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-verify-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RowAttest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'RowAttest exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RowAttest
provider_slug: rowattest-com
slug: rowattest-com-agentic-access
source_filename: rowattest-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rowattest-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/projects\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/runs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{id}/findings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{id}/report\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attestations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/projects/{id}/fingerprint\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/fingerprint\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rowattest-com/agentic-access/rowattest-com-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Security
- Supabase
- RLS
- Data Protection
- Software-as-a-Service
---
