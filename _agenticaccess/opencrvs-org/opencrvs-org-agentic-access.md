---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: opencrvs-org-attachments-api-openapi.yml
  format: yaml
  label: OpenCRVS Attachments API
  slug: opencrvs-org-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-attachments-api-openapi.yml
- filename: opencrvs-org-events-api-openapi.yml
  format: yaml
  label: OpenCRVS Events API
  slug: opencrvs-org-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-events-api-openapi.yml
- filename: opencrvs-org-integrations-api-openapi.yml
  format: yaml
  label: OpenCRVS Integrations API
  slug: opencrvs-org-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-integrations-api-openapi.yml
- filename: opencrvs-org-locations-api-openapi.yml
  format: yaml
  label: OpenCRVS Locations API
  slug: opencrvs-org-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-locations-api-openapi.yml
- filename: opencrvs-org-search-api-openapi.yml
  format: yaml
  label: OpenCRVS Search API
  slug: opencrvs-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-search-api-openapi.yml
consequence_counts:
  read: 7
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenCRVS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'OpenCRVS exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenCRVS
provider_slug: opencrvs-org
slug: opencrvs-org-agentic-access
source_filename: opencrvs-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/countryconfig-openapi.yml, openapi/events-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trigger/events/{eventType}/actions/{actionType}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/reindex\n  method: post\n  operationId: event-reindex-trigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/reindex\n  method: get\n  operationId: event-reindex-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config\n  method: get\n  operationId: event-config-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: post\n  operationId: event-create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{eventId}\n  method: get\n  operationId: event-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{eventId}/notify\n  method: post\n  operationId: event-actions-notify-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/notify\n  method: post\n  operationId: event-actions-createAndNotify-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{eventId}/correction/request\n  method: post\n  operationId: event-actions-correction-request-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{eventId}/correction/approve\n  method: post\n  operationId: event-actions-correction-approve-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{eventId}/correction/reject\n\
  \  method: post\n  operationId: event-actions-correction-reject-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/search\n  method: post\n  operationId: event-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations\n  method: get\n  operationId: locations-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations\n  method: post\n  operationId: integrations-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations\n  method: get\n  operationId: integrations-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attachments\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - attachment.upload\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/opencrvs-org/agentic-access/opencrvs-org-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Company
- Open Source
- Civil Registration
- Government
---
