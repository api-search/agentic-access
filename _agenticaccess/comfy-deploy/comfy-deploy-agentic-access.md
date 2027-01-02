---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: comfy-deploy-callbacks-api-openapi.yml
  format: yaml
  label: Comfy Deploy Callbacks API
  slug: comfy-deploy-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comfy-deploy/openapi/comfy-deploy-callbacks-api-openapi.yml
- filename: comfy-deploy-run-api-openapi.yml
  format: yaml
  label: Comfy Deploy Run API
  slug: comfy-deploy-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comfy-deploy/openapi/comfy-deploy-run-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Comfy Deploy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /run/deployment/queue
operation_count: 3
overview: 'Comfy Deploy exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Comfy Deploy
provider_slug: comfy-deploy
slug: comfy-deploy-agentic-access
source_filename: comfy-deploy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/comfy-deploy-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 1\n    acting: 2\n  by_consequence:\n    read: 1\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /run/{run_id}\n  method: get\n  operationId: get_run_run__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /run/deployment/queue\n  method: post\n  operationId: queue_deployment_run_run_deployment_queue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /run/{run_id}/cancel\n  method: post\n  operationId: cancel_run_run__run_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/comfy-deploy/agentic-access/comfy-deploy-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Cloud GPU
- ComfyUI
- Team Collaboration
- Generative AI
---
