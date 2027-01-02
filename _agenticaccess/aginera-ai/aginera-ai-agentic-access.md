---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 22
api_specs:
- filename: aginera-ai-billing-api-openapi.yml
  format: yaml
  label: Aginera Billing API
  slug: aginera-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-billing-api-openapi.yml
- filename: aginera-ai-cad-api-openapi.yml
  format: yaml
  label: Aginera CAD API
  slug: aginera-ai-cad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-cad-api-openapi.yml
- filename: aginera-ai-clients-api-openapi.yml
  format: yaml
  label: Aginera Clients API
  slug: aginera-ai-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-clients-api-openapi.yml
- filename: aginera-ai-documents-api-openapi.yml
  format: yaml
  label: Aginera Documents API
  slug: aginera-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-documents-api-openapi.yml
- filename: aginera-ai-exports-api-openapi.yml
  format: yaml
  label: Aginera Exports API
  slug: aginera-ai-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-exports-api-openapi.yml
- filename: aginera-ai-projects-api-openapi.yml
  format: yaml
  label: Aginera Projects API
  slug: aginera-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-projects-api-openapi.yml
- filename: aginera-ai-reference-api-openapi.yml
  format: yaml
  label: Aginera Reference API
  slug: aginera-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-reference-api-openapi.yml
- filename: aginera-ai-takeoffs-api-openapi.yml
  format: yaml
  label: Aginera Takeoffs API
  slug: aginera-ai-takeoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-takeoffs-api-openapi.yml
- filename: aginera-ai-usage-api-openapi.yml
  format: yaml
  label: Aginera Usage API
  slug: aginera-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aginera-ai/openapi/aginera-ai-usage-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Aginera Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /takeoffs/{takeoff_id}/items/{item_id}
operation_count: 34
overview: 'Aginera exposes 34 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 11 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aginera
provider_slug: aginera-ai
slug: aginera-ai-agentic-access
source_filename: aginera-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/aginera-ai-billing-api-openapi.yml, openapi/aginera-ai-cad-api-openapi.yml,\n  openapi/aginera-ai-clients-api-openapi.yml, openapi/aginera-ai-documents-api-openapi.yml,\n  openapi/aginera-ai-exports-api-openapi.yml, openapi/aginera-ai-projects-api-openapi.yml, openapi/aginera-ai-reference-api-openapi.yml,\n  openapi/aginera-ai-takeoffs-api-openapi.yml, openapi/aginera-ai-usage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 22\n    acting: 12\n  by_consequence:\n    read: 22\n    write: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /credits\n  method: get\n  operationId: credits.get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{document_id}/cad\n  method: get\n  operationId: documents.cad.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cad:convert\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{document_id}/cad-files\n  method: post\n  operationId: documents.cad.files.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - cad:convert\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/me\n  method: get\n  operationId: clients.me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: capabilities.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-requests\n  method: post\n  operationId: accessRequests.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents\n  method: post\n  operationId: documents.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /documents\n  method: get\n  operationId: documents.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{document_id}\n  method: get\n  operationId: documents.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{document_id}\n  method: delete\n  operationId: documents.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - documents:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{document_id}/complete\n  method: post\n  operationId: documents.complete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{document_id}/download\n  method: get\n  operationId: documents.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports\n  method: post\n  operationId: exports.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - exports:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/{export_id}\n  method: get\n  operationId:\
  \ exports.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exports:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: projects.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: projects.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: get\n  operationId: projects.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n \
  \   - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: patch\n  operationId: projects.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: delete\n  operationId: projects.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reference/taxonomy\n  method: get\n  operationId: reference.taxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/units\n  method: get\n  operationId: reference.units\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/disciplines\n  method: get\n  operationId: reference.disciplines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/export-formats\n  method: get\n  operationId: reference.exportFormats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoffs\n  method: post\n  operationId: takeoffs.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - takeoffs:run\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /takeoffs\n  method: get\n  operationId: takeoffs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - takeoffs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoffs/{takeoff_id}\n  method: get\n  operationId: takeoffs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - takeoffs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoffs/{takeoff_id}/cancel\n  method: post\n  operationId: takeoffs.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - takeoffs:run\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /takeoffs/{takeoff_id}/items\n  method: get\n  operationId: takeoffs.items.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - takeoffs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoffs/{takeoff_id}/items/{item_id}\n  method: patch\n  operationId: takeoffs.items.update\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - takeoffs:review\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /takeoffs/{takeoff_id}/summary\n  method: get\n  operationId: takeoffs.summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - takeoffs:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /takeoffs/{takeoff_id}/schedules\n  method: get\n  operationId: takeoffs.schedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - takeoffs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoffs/{takeoff_id}/routes\n  method: get\n  operationId: takeoffs.routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - takeoffs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: usage.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/events\n  method: get\n  operationId: usage.events.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aginera-ai/agentic-access/aginera-ai-agentic-access.yml
summary_line: 34 operations · 12 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Construction
- Estimating
- MEP
- Software
---
