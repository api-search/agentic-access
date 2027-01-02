---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 14
api_specs:
- filename: relaymcp-net-domains-api-openapi.yml
  format: yaml
  label: RelayMCP Domains API
  slug: relaymcp-net-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-domains-api-openapi.yml
- filename: relaymcp-net-events-api-openapi.yml
  format: yaml
  label: RelayMCP Events API
  slug: relaymcp-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-events-api-openapi.yml
- filename: relaymcp-net-inboxes-api-openapi.yml
  format: yaml
  label: RelayMCP Inboxes API
  slug: relaymcp-net-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-inboxes-api-openapi.yml
- filename: relaymcp-net-links-api-openapi.yml
  format: yaml
  label: RelayMCP Links API
  slug: relaymcp-net-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-links-api-openapi.yml
- filename: relaymcp-net-messages-api-openapi.yml
  format: yaml
  label: RelayMCP Messages API
  slug: relaymcp-net-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-messages-api-openapi.yml
- filename: relaymcp-net-webhooks-api-openapi.yml
  format: yaml
  label: RelayMCP Webhooks API
  slug: relaymcp-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-webhooks-api-openapi.yml
consequence_counts:
  read: 14
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RelayMCP Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'RelayMCP exposes 20 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RelayMCP
provider_slug: relaymcp-net
slug: relaymcp-net-agentic-access
source_filename: relaymcp-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/relaymcp-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 14\n    acting: 6\n  by_consequence:\n    read: 14\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inboxes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inboxes\n  method: get\n  operationId: listInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inboxes:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /inboxes\n  method: post\n  operationId: createInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inboxes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inboxes/{inboxId}\n  method: get\n  operationId: getInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inboxes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inboxes/{inboxId}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inboxes/{inboxId}/messages/{messageId}\n  method: get\n  operationId: readMessage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inboxes/{inboxId}/messages/{messageId}/otp\n  method: get\n  operationId: extractOtp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inboxes/{inboxId}/messages/{messageId}/auth\n  method: get\n  operationId: extractAuthArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inboxes/{inboxId}/attachments/{attachmentId}\n  method: get\n  operationId: downloadAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /links\n  method: get\n  operationId: listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - links:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links\n  method: post\n  operationId: createLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - links:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{linkId}\n  method: get\n  operationId: getLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - links:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links/{linkId}\n  method: patch\n  operationId: updateLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - links:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{linkId}\n  method: delete\n  operationId: deleteLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - links:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{linkId}/stats\n  method: get\n  operationId: getLinkStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - links:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: streamEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method:\
  \ delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/relaymcp-net/agentic-access/relaymcp-net-agentic-access.yml
summary_line: 20 operations · 6 acting
tags:
- Company
- Email
- Inbox
---
