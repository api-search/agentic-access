---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 8
api_specs:
- filename: wavelengthflow-com-account-api-openapi.yml
  format: yaml
  label: Wavelength Account API
  slug: wavelengthflow-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-account-api-openapi.yml
- filename: wavelengthflow-com-ai-api-openapi.yml
  format: yaml
  label: Wavelength AI API
  slug: wavelengthflow-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-ai-api-openapi.yml
- filename: wavelengthflow-com-flows-api-openapi.yml
  format: yaml
  label: Wavelength Flows API
  slug: wavelengthflow-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-flows-api-openapi.yml
- filename: wavelengthflow-com-mpp-api-openapi.yml
  format: yaml
  label: Wavelength Mpp API
  slug: wavelengthflow-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-mpp-api-openapi.yml
- filename: wavelengthflow-com-organization-api-openapi.yml
  format: yaml
  label: Wavelength Organization API
  slug: wavelengthflow-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-organization-api-openapi.yml
- filename: wavelengthflow-com-sharing-api-openapi.yml
  format: yaml
  label: Wavelength Sharing API
  slug: wavelengthflow-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-sharing-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wavelength Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mpp/pro-pass
operation_count: 19
overview: 'Wavelength exposes 19 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wavelength
provider_slug: wavelengthflow-com
slug: wavelengthflow-com-agentic-access
source_filename: wavelengthflow-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wavelengthflow-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 8\n    acting: 11\n  by_consequence:\n    read: 8\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows\n  method: get\n  operationId: listFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows\n  method: post\n  operationId:\
  \ createFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/generate\n  method: post\n  operationId: generateFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/search\n  method: get\n  operationId: searchFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/{id}\n  method: get\n  operationId: getFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/{id}\n  method: patch\n  operationId: updateFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}\n  method: delete\n  operationId: deleteFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/edit\n  method: post\n  operationId: editFlowWithInstruction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/notes\n  method: post\n  operationId: addNotesToFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/duplicate\n  method: post\n  operationId: duplicateFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/export\n  method: get\n  operationId: exportFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /flows/{id}/review\n  method: get\n  operationId: reviewFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/{id}/summaries\n  method: post\n  operationId: summarizeFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/publish\n  method: post\n  operationId: publishFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/publish\n  method: delete\n  operationId: unpublishFlow\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit\n  method: get\n  operationId: listAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mpp/pro-pass\n  method: post\n  operationId: buyProPass\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - flows\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wavelengthflow-com/agentic-access/wavelengthflow-com-agentic-access.yml
summary_line: 19 operations · 11 acting
tags:
- Voice to Diagram
- Process Mapping
- Sales Engineering
- solution architecture
- Integration
- Workflow Automation
---
