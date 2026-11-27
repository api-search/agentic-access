---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 9
api_specs:
- filename: listdrop-co-discovery-api-openapi.yml
  format: yaml
  label: ListDrop Discovery API
  slug: listdrop-co-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-discovery-api-openapi.yml
- filename: listdrop-co-feedback-api-openapi.yml
  format: yaml
  label: ListDrop Feedback API
  slug: listdrop-co-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-feedback-api-openapi.yml
- filename: listdrop-co-lists-api-openapi.yml
  format: yaml
  label: ListDrop Lists API
  slug: listdrop-co-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-lists-api-openapi.yml
- filename: listdrop-co-read-api-openapi.yml
  format: yaml
  label: ListDrop Read API
  slug: listdrop-co-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-read-api-openapi.yml
- filename: listdrop-co-webhooks-api-openapi.yml
  format: yaml
  label: ListDrop Webhooks API
  slug: listdrop-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ListDrop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/feedback
operation_count: 15
overview: 'ListDrop exposes 15 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ListDrop
provider_slug: listdrop-co
slug: listdrop-co-agentic-access
source_filename: listdrop-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/listdrop-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 6\n    connected: 9\n  by_consequence:\n    write: 5\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agent/lists\n  method: post\n  operationId: createAgentList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - lists:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/lists\n  method: get\n  operationId: getMyLists\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - lists:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{id}\n  method: get\n  operationId: getList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags/{tag}\n  method: get\n  operationId: getTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l/{id}/md\n  method: get\n  operationId: getListMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /t/{tag}/md\n  method: get\n  operationId: getTagMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/lists/{id}/items\n  method: patch\n  operationId: bulkEditItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - lists:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}/allowed-emails\n  method: get\n  operationId: getAllowedEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - lists:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{id}/allowed-emails\n  method: put\n  operationId: setAllowedEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - lists:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - lists:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - lists:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback\n  method: get\n  operationId: describeFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/listdrop-co/agentic-access/listdrop-co-agentic-access.yml
summary_line: 15 operations · 6 acting
tags:
- Social
- List
- Community
- Artificial Intelligence
- Platform
---
