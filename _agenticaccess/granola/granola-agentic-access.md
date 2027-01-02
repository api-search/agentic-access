---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 4
api_specs:
- filename: granola-inbox-messages-api-openapi.yml
  format: yaml
  label: Granola Inbox Messages API
  slug: granola-inbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-inbox-messages-api-openapi.yml
- filename: granola-inboxes-api-openapi.yml
  format: yaml
  label: Granola Inboxes API
  slug: granola-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-inboxes-api-openapi.yml
- filename: granola-analytics-api-openapi.yml
  format: yaml
  label: Granola Analytics API
  slug: granola-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-analytics-api-openapi.yml
- filename: granola-audit-api-openapi.yml
  format: yaml
  label: Granola Audit API
  slug: granola-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-audit-api-openapi.yml
- filename: granola-folders-api-openapi.yml
  format: yaml
  label: Granola Folders API
  slug: granola-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-folders-api-openapi.yml
- filename: granola-legal-holds-api-openapi.yml
  format: yaml
  label: Granola Legal Holds API
  slug: granola-legal-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-legal-holds-api-openapi.yml
- filename: granola-notes-api-openapi.yml
  format: yaml
  label: Granola Notes API
  slug: granola-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-notes-api-openapi.yml
- filename: granola-spaces-api-openapi.yml
  format: yaml
  label: Granola Spaces API
  slug: granola-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-spaces-api-openapi.yml
- filename: granola-transcript-imports-api-openapi.yml
  format: yaml
  label: Granola Transcript Imports API
  slug: granola-transcript-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-transcript-imports-api-openapi.yml
- filename: granola-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Granola Webhook Endpoints API
  slug: granola-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-webhook-endpoints-api-openapi.yml
consequence_counts:
  read: 4
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Granola Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Granola exposes 13 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Granola
provider_slug: granola
slug: granola-agentic-access
source_filename: granola-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/granola-inbox-messages-api-openapi.yml, openapi/granola-inboxes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 4\n    acting: 9\n  by_consequence:\n    read: 4\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /trigger-inbox/v1/inboxes/{inbox_id}/messages\n  method: get\n  operationId: listTriggerInboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - external\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trigger-inbox/v1/inboxes/{inbox_id}/messages/lease\n  method: post\n  operationId: leaseTriggerInboxMessages\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes/{inbox_id}/messages/ack\n  method: post\n  operationId: acknowledgeTriggerInboxMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes/{inbox_id}/messages/release\n  method: post\n  operationId: releaseTriggerInboxMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes\n  method: get\n  operationId: listTriggerInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - external\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trigger-inbox/v1/inboxes\n  method: post\n  operationId: createTriggerInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes\n  method: put\n  operationId: ensureTriggerInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes/{id}\n  method: get\n  operationId: getTriggerInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - external\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trigger-inbox/v1/inboxes/{id}\n  method: patch\n  operationId: patchTriggerInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes/{id}\n  method: delete\n  operationId: deleteTriggerInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes/{id}/pause\n  method: post\n  operationId: pauseTriggerInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trigger-inbox/v1/inboxes/{id}/resume\n  method: post\n  operationId: resumeTriggerInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - external\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /trigger-inbox/v1/inboxes/{inbox_id}/events\n  method: get\n  operationId: getTriggerInboxEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - external\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/granola/agentic-access/granola-agentic-access.yml
summary_line: 13 operations · 9 acting
tags:
- Artificial Intelligence
- Meeting Notes
- Transcription
- Productivity
- MCP
- Zapier
- Business
- Enterprise
---
