---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: plumbdraft-com-compile-api-openapi.yml
  format: yaml
  label: PlumbDraft Compile API
  slug: plumbdraft-com-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-compile-api-openapi.yml
- filename: plumbdraft-com-ergonomics-api-openapi.yml
  format: yaml
  label: PlumbDraft Ergonomics API
  slug: plumbdraft-com-ergonomics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-ergonomics-api-openapi.yml
- filename: plumbdraft-com-export-api-openapi.yml
  format: yaml
  label: PlumbDraft Export API
  slug: plumbdraft-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-export-api-openapi.yml
- filename: plumbdraft-com-sketch-to-plan-api-openapi.yml
  format: yaml
  label: PlumbDraft Sketch To Plan API
  slug: plumbdraft-com-sketch-to-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-sketch-to-plan-api-openapi.yml
- filename: plumbdraft-com-takeoff-api-openapi.yml
  format: yaml
  label: PlumbDraft Takeoff API
  slug: plumbdraft-com-takeoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-takeoff-api-openapi.yml
consequence_counts:
  read: 2
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PlumbDraft Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'PlumbDraft exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PlumbDraft
provider_slug: plumbdraft-com
slug: plumbdraft-com-agentic-access
source_filename: plumbdraft-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/plumbdraft-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    write: 5\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/compile\n  method: post\n  operationId: compilePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ergonomics\n  method: post\n  operationId: validateErgonomics\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/takeoff\n  method: post\n  operationId: calculateTakeoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/svg\n  method: post\n  operationId: exportSvg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export/dxf\n  method: post\n  operationId: exportDxf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/export/pdf\n  method: post\n  operationId: exportPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sketch-to-plan\n  method: post\n  operationId: sketchToPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/plumbdraft-com/agentic-access/plumbdraft-com-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- CAD
- Floor Plans
- Construction Materials
- Homeowners
- Remodelers
---
