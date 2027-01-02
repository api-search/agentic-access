---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: agentsallowed-io-all-csv-api-openapi.yml
  format: yaml
  label: Agents Allowed All.csv API
  slug: agentsallowed-io-all-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-all-csv-api-openapi.yml
- filename: agentsallowed-io-all-json-api-openapi.yml
  format: yaml
  label: Agents Allowed All.json API
  slug: agentsallowed-io-all-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-all-json-api-openapi.yml
- filename: agentsallowed-io-changes-api-openapi.yml
  format: yaml
  label: Agents Allowed Changes API
  slug: agentsallowed-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-changes-api-openapi.yml
- filename: agentsallowed-io-changes-json-api-openapi.yml
  format: yaml
  label: Agents Allowed Changes.json API
  slug: agentsallowed-io-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-changes-json-api-openapi.yml
- filename: agentsallowed-io-check-api-openapi.yml
  format: yaml
  label: Agents Allowed Check API
  slug: agentsallowed-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-check-api-openapi.yml
- filename: agentsallowed-io-domains-api-openapi.yml
  format: yaml
  label: Agents Allowed Domains API
  slug: agentsallowed-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-domains-api-openapi.yml
- filename: agentsallowed-io-index-json-api-openapi.yml
  format: yaml
  label: Agents Allowed Index.json API
  slug: agentsallowed-io-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-index-json-api-openapi.yml
- filename: agentsallowed-io-reports-api-openapi.yml
  format: yaml
  label: Agents Allowed Reports API
  slug: agentsallowed-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-reports-api-openapi.yml
- filename: agentsallowed-io-submissions-api-openapi.yml
  format: yaml
  label: Agents Allowed Submissions API
  slug: agentsallowed-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-submissions-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Agents Allowed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Agents Allowed exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Agents Allowed
provider_slug: agentsallowed-io
slug: agentsallowed-io-agentic-access
source_filename: agentsallowed-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agentsallowed-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/check\n  method: get\n  operationId: checkDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check\n  method: post\n  operationId: checkDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/domains/{domain}.json\n  method: get\n  operationId: getDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/all.json\n  method: get\n  operationId: getAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/all.csv\n  method: get\n  operationId: getAllCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes.json\n  method: get\n \
  \ operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: getChangesSince\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/submissions\n  method: post\n  operationId: submitUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports\n  method: post\n  operationId: submitReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/agentsallowed-io/agentic-access/agentsallowed-io-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Company
- AI Agents
- Agent Access
- Directory
- MCP
- A2A
- Agentic Commerce
- Open Data
---
