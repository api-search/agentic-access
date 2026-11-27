---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: hypotize-ai-comments-api-openapi.yml
  format: yaml
  label: Hypotize Comments API
  slug: hypotize-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-comments-api-openapi.yml
- filename: hypotize-ai-experiments-api-openapi.yml
  format: yaml
  label: Hypotize Experiments API
  slug: hypotize-ai-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-experiments-api-openapi.yml
- filename: hypotize-ai-learnings-api-openapi.yml
  format: yaml
  label: Hypotize Learnings API
  slug: hypotize-ai-learnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-learnings-api-openapi.yml
- filename: hypotize-ai-projects-api-openapi.yml
  format: yaml
  label: Hypotize Projects API
  slug: hypotize-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-projects-api-openapi.yml
consequence_counts:
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hypotize Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Hypotize exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hypotize
provider_slug: hypotize-ai
slug: hypotize-ai-agentic-access
source_filename: hypotize-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/hypotize-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 5\n    acting: 6\n  by_consequence:\n    read: 5\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/experiments\n\
  \  method: get\n  operationId: listExperiments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/ideas\n  method: post\n  operationId: createIdea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/experiments/import\n  method: post\n  operationId: importExperiments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiments/{experiment_id}\n  method: get\n  operationId: getExperiment\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiments/{experiment_id}\n  method: patch\n  operationId: updateExperiment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiments/{experiment_id}/transition\n  method: post\n  operationId: transitionExperiment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiments/{experiment_id}/outcome\n  method: post\n  operationId: recordOutcome\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiments/{experiment_id}/comments\n  method: post\n  operationId: addComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/learnings\n  method: get\n  operationId: listLearnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hypotize-ai/agentic-access/hypotize-ai-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Growth
- Artificial Intelligence
- Automation
- Experimentation
- Platform
- Company
---
