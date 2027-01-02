---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: jestor-object-api-openapi.yml
  format: yaml
  label: Jestor Object API
  slug: jestor-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-object-api-openapi.yml
- filename: jestor-org-api-openapi.yml
  format: yaml
  label: Jestor Org API
  slug: jestor-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-org-api-openapi.yml
- filename: jestor-uploads-api-openapi.yml
  format: yaml
  label: Jestor Uploads API
  slug: jestor-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-uploads-api-openapi.yml
consequence_counts:
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jestor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Jestor exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jestor
provider_slug: jestor
slug: jestor-agentic-access
source_filename: jestor-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/jestor-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 5\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /object/create\n  method: post\n  operationId: create-records\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /object/delete\n  method: post\n  operationId: delete-record\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /object/describe\n  method: post\n  operationId: get-specific-record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /object/list\n  method: post\n  operationId: list-records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /object/update\n  method: post\n  operationId: update-record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /org/get\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/update\n  method: post\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/upload-base64\n  method: post\n  operationId: upload-base64-file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/jestor/agentic-access/jestor-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- ERP Integration
- Workflow Automation
- AI Agents
- Custom Apps
- Business Operations
---
