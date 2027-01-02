---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 13
api_specs:
- filename: nexteleven-dev-board-api-openapi.yml
  format: yaml
  label: NextEleven Board API
  slug: nexteleven-dev-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-board-api-openapi.yml
- filename: nexteleven-dev-changes-json-api-openapi.yml
  format: yaml
  label: NextEleven Changes.json API
  slug: nexteleven-dev-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-changes-json-api-openapi.yml
- filename: nexteleven-dev-compare-json-api-openapi.yml
  format: yaml
  label: NextEleven Compare.json API
  slug: nexteleven-dev-compare-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-compare-json-api-openapi.yml
- filename: nexteleven-dev-field-notes-json-api-openapi.yml
  format: yaml
  label: NextEleven Field Notes.json API
  slug: nexteleven-dev-field-notes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-field-notes-json-api-openapi.yml
- filename: nexteleven-dev-lead-api-openapi.yml
  format: yaml
  label: NextEleven Lead API
  slug: nexteleven-dev-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-lead-api-openapi.yml
- filename: nexteleven-dev-listings-json-api-openapi.yml
  format: yaml
  label: NextEleven Listings.json API
  slug: nexteleven-dev-listings-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-listings-json-api-openapi.yml
- filename: nexteleven-dev-mcp-api-openapi.yml
  format: yaml
  label: NextEleven MCP API
  slug: nexteleven-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-mcp-api-openapi.yml
- filename: nexteleven-dev-rejections-json-api-openapi.yml
  format: yaml
  label: NextEleven Rejections.json API
  slug: nexteleven-dev-rejections-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-rejections-json-api-openapi.yml
- filename: nexteleven-dev-search-json-api-openapi.yml
  format: yaml
  label: NextEleven Search.json API
  slug: nexteleven-dev-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-search-json-api-openapi.yml
- filename: nexteleven-dev-submissions-api-openapi.yml
  format: yaml
  label: NextEleven Submissions API
  slug: nexteleven-dev-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-submissions-api-openapi.yml
- filename: nexteleven-dev-tools-api-openapi.yml
  format: yaml
  label: NextEleven Tools API
  slug: nexteleven-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-tools-api-openapi.yml
- filename: nexteleven-dev-verdicts-api-openapi.yml
  format: yaml
  label: NextEleven Verdicts API
  slug: nexteleven-dev-verdicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-verdicts-api-openapi.yml
- filename: nexteleven-dev-verify-api-openapi.yml
  format: yaml
  label: NextEleven Verify API
  slug: nexteleven-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexteleven-dev/openapi/nexteleven-dev-verify-api-openapi.yml
consequence_counts:
  read: 13
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NextEleven Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'NextEleven exposes 16 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NextEleven
provider_slug: nexteleven-dev
slug: nexteleven-dev-agentic-access
source_filename: nexteleven-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/nexteleven-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 13\n    acting: 3\n  by_consequence:\n    read: 13\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /listings.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{slug}.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{slug}.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify/{slug}.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verdicts/{slug}.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /rejections.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/submissions/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /field-notes.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nexteleven-dev/agentic-access/nexteleven-dev-agentic-access.yml
summary_line: 16 operations · 3 acting
tags:
- Company
- AI Agents
- Agent Security
- MCP
- Custom Software
- Web Design
- Artificial Intelligence
---
