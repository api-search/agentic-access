---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: getvigilia-com-account-api-openapi.yml
  format: yaml
  label: Vigilia Account API
  slug: getvigilia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-account-api-openapi.yml
- filename: getvigilia-com-apps-api-openapi.yml
  format: yaml
  label: Vigilia Apps API
  slug: getvigilia-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-apps-api-openapi.yml
- filename: getvigilia-com-errors-api-openapi.yml
  format: yaml
  label: Vigilia Errors API
  slug: getvigilia-com-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-errors-api-openapi.yml
- filename: getvigilia-com-incidents-api-openapi.yml
  format: yaml
  label: Vigilia Incidents API
  slug: getvigilia-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-incidents-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vigilia Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /apps/{appId}/deploys
operation_count: 11
overview: 'Vigilia exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vigilia
provider_slug: getvigilia-com
slug: getvigilia-com-agentic-access
source_filename: getvigilia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getvigilia-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps\n  method: get\n  operationId: listApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}\n  method: get\n  operationId:\
  \ getApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/errors\n  method: get\n  operationId: listErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/check-install\n  method: post\n  operationId: checkInstall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents\n  method: get\n  operationId: listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/{incidentId}\n  method: get\n  operationId:\
  \ getIncident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/{incidentId}/resolve\n  method: post\n  operationId: resolveIncident\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents/{incidentId}/ignore\n  method: post\n  operationId: ignoreIncident\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents/{incidentId}/reopen\n  method: post\n  operationId: reopenIncident\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/deploys\n  method: post\n  operationId: markDeploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getvigilia-com/agentic-access/getvigilia-com-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Artificial Intelligence
- Monitoring
- DevOps
- Observability
- Company
---
