---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: tracevero-abzug-api-openapi.yml
  format: yaml
  label: tracevero Abzug API
  slug: tracevero-abzug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-abzug-api-openapi.yml
- filename: tracevero-abzug-csv-api-openapi.yml
  format: yaml
  label: tracevero Abzug.csv API
  slug: tracevero-abzug-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-abzug-csv-api-openapi.yml
- filename: tracevero-aenderungen-api-openapi.yml
  format: yaml
  label: tracevero Aenderungen API
  slug: tracevero-aenderungen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-aenderungen-api-openapi.yml
- filename: tracevero-eintraege-api-openapi.yml
  format: yaml
  label: tracevero Eintraege API
  slug: tracevero-eintraege-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-eintraege-api-openapi.yml
- filename: tracevero-eintraege-csv-api-openapi.yml
  format: yaml
  label: tracevero Eintraege.csv API
  slug: tracevero-eintraege-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-eintraege-csv-api-openapi.yml
- filename: tracevero-eintrag-api-openapi.yml
  format: yaml
  label: tracevero Eintrag API
  slug: tracevero-eintrag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-eintrag-api-openapi.yml
- filename: tracevero-kennzahlen-api-openapi.yml
  format: yaml
  label: tracevero Kennzahlen API
  slug: tracevero-kennzahlen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-kennzahlen-api-openapi.yml
- filename: tracevero-matrix-api-openapi.yml
  format: yaml
  label: tracevero Matrix API
  slug: tracevero-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-matrix-api-openapi.yml
- filename: tracevero-namensraeume-api-openapi.yml
  format: yaml
  label: tracevero Namensraeume API
  slug: tracevero-namensraeume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-namensraeume-api-openapi.yml
- filename: tracevero-namensraum-api-openapi.yml
  format: yaml
  label: tracevero Namensraum API
  slug: tracevero-namensraum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-namensraum-api-openapi.yml
- filename: tracevero-openapi-json-api-openapi.yml
  format: yaml
  label: tracevero Openapi.json API
  slug: tracevero-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-openapi-json-api-openapi.yml
- filename: tracevero-regeln-api-openapi.yml
  format: yaml
  label: tracevero Regeln API
  slug: tracevero-regeln-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-regeln-api-openapi.yml
- filename: tracevero-suche-api-openapi.yml
  format: yaml
  label: tracevero Suche API
  slug: tracevero-suche-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-suche-api-openapi.yml
- filename: tracevero-themen-api-openapi.yml
  format: yaml
  label: tracevero Themen API
  slug: tracevero-themen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-themen-api-openapi.yml
- filename: tracevero-tracevero-api-openapi.yml
  format: yaml
  label: tracevero Tracevero API
  slug: tracevero-tracevero-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracevero/openapi/tracevero-tracevero-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: tracevero Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'tracevero exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: tracevero
provider_slug: tracevero
slug: tracevero-agentic-access
source_filename: tracevero-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/tracevero-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kennzahlen\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themen\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/namensraeume\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/namensraum/{raum}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regeln\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintraege\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintraege.csv\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintraege/mcp_server\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintraege/coding_agent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintraege.csv/mcp_server\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintraege.csv/coding_agent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug/mcp_server\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug/coding_agent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug.csv/mcp_server\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug.csv/coding_agent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matrix\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suche\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eintrag/{art}/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aenderungen\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tracevero/agentic-access/tracevero-agentic-access.yml
summary_line: 23 operations
tags:
- App Automation
- MCP Server
- Developer Tools
- API Registry
---
