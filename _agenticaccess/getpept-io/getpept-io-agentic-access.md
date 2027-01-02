---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 22
api_specs:
- filename: getpept-io-agents-api-openapi.yml
  format: yaml
  label: getpept Agents API
  slug: getpept-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-agents-api-openapi.yml
- filename: getpept-io-data-api-openapi.yml
  format: yaml
  label: getpept Data API
  slug: getpept-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-data-api-openapi.yml
- filename: getpept-io-guides-api-openapi.yml
  format: yaml
  label: getpept Guides API
  slug: getpept-io-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-guides-api-openapi.yml
- filename: getpept-io-markdown-api-openapi.yml
  format: yaml
  label: getpept Markdown API
  slug: getpept-io-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-markdown-api-openapi.yml
- filename: getpept-io-mcp-api-openapi.yml
  format: yaml
  label: getpept MCP API
  slug: getpept-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-mcp-api-openapi.yml
consequence_counts:
  read: 22
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: getpept Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'getpept exposes 24 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: getpept
provider_slug: getpept-io
slug: getpept-io-agentic-access
source_filename: getpept-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/getpept-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 22\n    acting: 2\n  by_consequence:\n    read: 22\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /data/clinics.json\n  method: get\n  operationId: listClinics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/clinics.csv\n  method: get\n  operationId: listClinicsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/peptides.json\n  method:\
  \ get\n  operationId: listPeptides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/regulatory.json\n  method: get\n  operationId: listRegulatoryUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/telehealth.json\n  method: get\n  operationId: listTelehealthPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clinics/{id}.json\n  method: get\n  operationId: getClinic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/schema.json\n  method: get\n  operationId: getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/search-index.json\n  method: get\n  operationId: searchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/match/{city}-{budget}-md{md}-tele{telehealth}.json\n  method: get\n  operationId: matchShortlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/compare/{city}.json\n  method: get\n  operationId: compareCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/diff.json\n  method: get\n  operationId: datasetDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: llmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: changesFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cities/{city}.md\n  method: get\n  operationId: cityMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clinics/{id}.md\n  method: get\n  operationId: clinicMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /rankings.md\n  method: get\n  operationId: rankingsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prices.md\n  method: get\n  operationId: pricesMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /peptides.md\n  method: get\n  operationId: peptidesMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /peptides/{slug}.md\n  method: get\n  operationId: peptideMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/\n  method: get\n  operationId: searchClinics\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health/\n  method: get\n  operationId: healthStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a/\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getpept-io/agentic-access/getpept-io-agentic-access.yml
summary_line: 24 operations · 2 acting
tags:
- Healthcare
- Peptide Therapy
- Clinics
- Directory
- Open Data
- Search
- MCP
- A2A
- Pricing Transparency
---
