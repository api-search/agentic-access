---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: traxer-ai-diagnostics-api-openapi.yml
  format: yaml
  label: Traxer Diagnostics API
  slug: traxer-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-diagnostics-api-openapi.yml
- filename: traxer-ai-fitment-api-openapi.yml
  format: yaml
  label: Traxer Fitment API
  slug: traxer-ai-fitment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-fitment-api-openapi.yml
- filename: traxer-ai-identity-api-openapi.yml
  format: yaml
  label: Traxer Identity API
  slug: traxer-ai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-identity-api-openapi.yml
- filename: traxer-ai-machines-api-openapi.yml
  format: yaml
  label: Traxer Machines API
  slug: traxer-ai-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-machines-api-openapi.yml
- filename: traxer-ai-manuals-api-openapi.yml
  format: yaml
  label: Traxer Manuals API
  slug: traxer-ai-manuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-manuals-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Traxer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/diagnostics/triage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/diagnostics/reason
operation_count: 10
overview: 'Traxer exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Traxer
provider_slug: traxer-ai
slug: traxer-ai-agentic-access
source_filename: traxer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/traxer-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    write: 3\n    read: 5\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/identity/resolve\n  method: post\n  operationId: resolvePowersportsMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/machines/specs\n  method: get\n  operationId:\
  \ getVerifiedMachineSpecs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/machines/maintenance-schedule\n  method: get\n  operationId: getOemMaintenanceSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fitment/consumables\n  method: post\n  operationId: verifyConsumableAndBeltFitment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/machines/recalls\n  method: get\n  operationId: checkMachineRecalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/machines/manual-facts\n  method: post\n  operationId: extractMachineManualFacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/manuals/retrieve\n  method: post\n  operationId: retrieveOemManualPassages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/diagnostics/triage\n  method: post\n  operationId: triagePowersportsSymptom\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/v1/diagnostics/reason\n  method: get\n  operationId: getDiagnosticReasonMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/diagnostics/reason\n  method: post\n  operationId: diagnoseVehicleIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/traxer-ai/agentic-access/traxer-ai-agentic-access.yml
summary_line: 10 operations · 5 acting · 1 human-in-the-loop
tags:
- Company
- Power-Sports
- Automotive
- Vehicle Data
- Diagnostics
- Recalls
- MCP
- AI Agents
---
