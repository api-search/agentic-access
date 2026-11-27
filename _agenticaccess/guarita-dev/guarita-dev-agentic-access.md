---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: guarita-dev-apps-api-openapi.yml
  format: yaml
  label: Guarita Apps API
  slug: guarita-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guarita-dev/openapi/guarita-dev-apps-api-openapi.yml
- filename: guarita-dev-conta-api-openapi.yml
  format: yaml
  label: Guarita Conta API
  slug: guarita-dev-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guarita-dev/openapi/guarita-dev-conta-api-openapi.yml
- filename: guarita-dev-relat-rio-api-openapi.yml
  format: yaml
  label: Guarita Relatório API
  slug: guarita-dev-relat-rio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guarita-dev/openapi/guarita-dev-relat-rio-api-openapi.yml
- filename: guarita-dev-rondas-api-openapi.yml
  format: yaml
  label: Guarita Rondas API
  slug: guarita-dev-rondas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guarita-dev/openapi/guarita-dev-rondas-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Guarita Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Guarita exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Guarita
provider_slug: guarita-dev
slug: guarita-dev-agentic-access
source_filename: guarita-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/guarita-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps\n  method: get\n  operationId: listApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - apps:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans\n\
  \  method: get\n  operationId: listScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans\n  method: post\n  operationId: createScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scans:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}\n  method: get\n  operationId: getScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{id}/cancel\n  method: post\n  operationId: cancelScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n \
  \   - scans:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}/report\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{id}/report.pdf\n  method: get\n  operationId: getReportPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scans:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/guarita-dev/agentic-access/guarita-dev-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Company
---
