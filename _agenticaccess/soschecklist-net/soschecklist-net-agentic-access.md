---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: soschecklist-net-run-student-safety-checklist-api-openapi.yml
  format: yaml
  label: Safety Over Silence Run Student Safety Checklist API
  slug: soschecklist-net-run-student-safety-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soschecklist-net/openapi/soschecklist-net-run-student-safety-checklist-api-openapi.yml
consequence_counts:
  read: 1
  safety-critical: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Safety Over Silence Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/run-student-safety-checklist
operation_count: 2
overview: 'Safety Over Silence exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Safety Over Silence
provider_slug: soschecklist-net
slug: soschecklist-net-agentic-access
source_filename: soschecklist-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/soschecklist-net-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 1\n    connected: 1\n  by_consequence:\n    safety-critical: 1\n    read: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/run-student-safety-checklist\n  method: post\n  operationId: run_student_safety_checklist\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/run-student-safety-checklist\n\
  \  method: get\n  operationId: get_checklist_descriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/soschecklist-net/agentic-access/soschecklist-net-agentic-access.yml
summary_line: 2 operations · 1 acting · 1 human-in-the-loop
tags:
- Education
- Parenting
- Safety
- Checklist
- Mental Health
---
