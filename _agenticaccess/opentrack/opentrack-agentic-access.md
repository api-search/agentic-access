---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: opentrack-containers-api-openapi.yml
  format: yaml
  label: OpenTrack /containers API
  slug: opentrack-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrack/openapi/opentrack-containers-api-openapi.yml
- filename: opentrack-events-api-openapi.yml
  format: yaml
  label: OpenTrack /events API
  slug: opentrack-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrack/openapi/opentrack-events-api-openapi.yml
- filename: opentrack-master-bills-api-openapi.yml
  format: yaml
  label: OpenTrack /master Bills API
  slug: opentrack-master-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrack/openapi/opentrack-master-bills-api-openapi.yml
- filename: opentrack-v1-partners-ingestion-api-openapi.yml
  format: yaml
  label: OpenTrack /v1/partners/ingestion API
  slug: opentrack-v1-partners-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrack/openapi/opentrack-v1-partners-ingestion-api-openapi.yml
- filename: opentrack-webhooks-api-openapi.yml
  format: yaml
  label: OpenTrack /webhooks API
  slug: opentrack-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrack/openapi/opentrack-webhooks-api-openapi.yml
consequence_counts:
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenTrack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'OpenTrack exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenTrack
provider_slug: opentrack
slug: opentrack-agentic-access
source_filename: opentrack-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/opentrack-api-openapi.yml, openapi/opentrack-partner-data-ingestion-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 6\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/containers/{containerId}\n  method: post\n  operationId: trackContainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/containers/{containerId}\n  method:\
  \ get\n  operationId: getContainerStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/master-bills/{masterBillNumber}\n  method: post\n  operationId: trackMasterBill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/master-bills/{masterBillNumber}\n  method: get\n  operationId: getMasterBillStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/routes/{containerId}\n  method: get\n  operationId: getContainerRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: registerWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhookId}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partners/ingestion\n  method: post\n  operationId: publishDataToOpenTrack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/opentrack/agentic-access/opentrack-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Container Visibility
- Freight Tracking
- Logistics Software
- API Integration
- Supply Chain Analytics
- Customs Data
---
