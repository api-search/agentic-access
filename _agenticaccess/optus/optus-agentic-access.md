---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 9
api_specs:
- filename: optus-delete-multiple-lists-api-openapi.yml
  format: yaml
  label: Optus Delete Multiple Lists API
  slug: optus-delete-multiple-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-delete-multiple-lists-api-openapi.yml
- filename: optus-documentation-api-openapi.yml
  format: yaml
  label: Optus Documentation API
  slug: optus-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-documentation-api-openapi.yml
- filename: optus-lists-api-openapi.yml
  format: yaml
  label: Optus Lists API
  slug: optus-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-lists-api-openapi.yml
- filename: optus-messages-api-openapi.yml
  format: yaml
  label: Optus Messages API
  slug: optus-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-messages-api-openapi.yml
- filename: optus-report-api-openapi.yml
  format: yaml
  label: Optus Report API
  slug: optus-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-report-api-openapi.yml
- filename: optus-scheduled-campaigns-api-openapi.yml
  format: yaml
  label: Optus Scheduled Campaigns API
  slug: optus-scheduled-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-scheduled-campaigns-api-openapi.yml
- filename: optus-services-api-openapi.yml
  format: yaml
  label: Optus Services API
  slug: optus-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-services-api-openapi.yml
- filename: optus-status-api-openapi.yml
  format: yaml
  label: Optus Status API
  slug: optus-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-status-api-openapi.yml
- filename: optus-templates-api-openapi.yml
  format: yaml
  label: Optus Templates API
  slug: optus-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-templates-api-openapi.yml
- filename: optus-healthz-api-openapi.yml
  format: yaml
  label: Optus Healthz API
  slug: optus-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-healthz-api-openapi.yml
consequence_counts:
  read: 9
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Optus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Optus exposes 15 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Optus
provider_slug: optus
slug: optus-agentic-access
source_filename: optus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/optus-delete-multiple-lists-api-openapi.yml, openapi/optus-documentation-api-openapi.yml,\n  openapi/optus-healthz-api-openapi.yml, openapi/optus-lists-api-openapi.yml, openapi/optus-messages-api-openapi.yml,\n  openapi/optus-report-api-openapi.yml, openapi/optus-scheduled-campaigns-api-openapi.yml, openapi/optus-services-api-openapi.yml,\n  openapi/optus-status-api-openapi.yml, openapi/optus-templates-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 6\n    connected: 9\n  by_consequence:\n    write: 6\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /{application_name}/delete_multiple_lists\n  method: post\n  operationId:\
  \ deleteMultList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.yaml\n  method: get\n  operationId: getOpenapiYaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: getHealthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{application_name}/lists\n  method: get\n  operationId: getLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{application_name}/lists\n  method: post\n  operationId:\
  \ createList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{application_name}/lists/{list_id}\n  method: delete\n  operationId: deleteList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: post\n  operationId: postMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /messages\n  method: get\n  operationId: getMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/broadcast\n  method: post\n  operationId: postMessagesBroadcast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{messageid}\n  method: get\n  operationId: getMessagesByMessageid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{application_name}/{campaign_id}/report\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /{application_name}/scheduled_campaigns\n  method: post\n  operationId: scheduleCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services\n  method: get\n  operationId: getServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{application_name}/templates\n  method: get\n  operationId: getTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/optus/agentic-access/optus-agentic-access.yml
summary_line: 15 operations · 6 acting
tags:
- Telecommunications
- Australia
- Mobile Network Operator
- Messaging
- SMS
- MMS
- Two-Factor Authentication
- Network APIs
- CAMARA
- Open Gateway
- IoT
- 5G
- Broadband
- Satellite
- Enterprise
---
