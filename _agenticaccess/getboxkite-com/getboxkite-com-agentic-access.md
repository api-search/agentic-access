---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: getboxkite-com-exports-api-openapi.yml
  format: yaml
  label: Boxkite Exports API
  slug: getboxkite-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getboxkite-com/openapi/getboxkite-com-exports-api-openapi.yml
- filename: getboxkite-com-organisations-api-openapi.yml
  format: yaml
  label: Boxkite Organisations API
  slug: getboxkite-com-organisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getboxkite-com/openapi/getboxkite-com-organisations-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Boxkite Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Boxkite exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Boxkite
provider_slug: getboxkite-com
slug: getboxkite-com-agentic-access
source_filename: getboxkite-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getboxkite-com-exports-api-openapi.yml, openapi/getboxkite-com-organisations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /exports\n  method: get\n  operationId: listExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports\n  method: post\n  operationId: startExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/{id}\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}/manifest\n  method: get\n  operationId: getExportManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}/mapping\n  method: get\n  operationId: getExportMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}/download\n  method: get\n  operationId: getExportDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /organisations\n  method: get\n  operationId: listOrganisations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getboxkite-com/agentic-access/getboxkite-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Accounting
- Backup
- Cloud Storage
- New Zealand
- Small Business
---
