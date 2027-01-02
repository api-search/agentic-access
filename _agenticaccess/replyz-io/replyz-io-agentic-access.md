---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: replyz-io-account-api-openapi.yml
  format: yaml
  label: Replyz Account API
  slug: replyz-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-account-api-openapi.yml
- filename: replyz-io-events-api-openapi.yml
  format: yaml
  label: Replyz Events API
  slug: replyz-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-events-api-openapi.yml
- filename: replyz-io-extraction-api-openapi.yml
  format: yaml
  label: Replyz Extraction API
  slug: replyz-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-extraction-api-openapi.yml
- filename: replyz-io-health-api-openapi.yml
  format: yaml
  label: Replyz Health API
  slug: replyz-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-health-api-openapi.yml
- filename: replyz-io-inboxes-api-openapi.yml
  format: yaml
  label: Replyz Inboxes API
  slug: replyz-io-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-inboxes-api-openapi.yml
- filename: replyz-io-messages-api-openapi.yml
  format: yaml
  label: Replyz Messages API
  slug: replyz-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-messages-api-openapi.yml
- filename: replyz-io-replies-api-openapi.yml
  format: yaml
  label: Replyz Replies API
  slug: replyz-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-replies-api-openapi.yml
- filename: replyz-io-signup-api-openapi.yml
  format: yaml
  label: Replyz Signup API
  slug: replyz-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-signup-api-openapi.yml
- filename: replyz-io-threads-api-openapi.yml
  format: yaml
  label: Replyz Threads API
  slug: replyz-io-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-threads-api-openapi.yml
consequence_counts:
  read: 11
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Replyz Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Replyz exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Replyz
provider_slug: replyz-io
slug: replyz-io-agentic-access
source_filename: replyz-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/replyz-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 11\n    acting: 7\n  by_consequence:\n    read: 11\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup/challenge\n  method: get\n  operationId: getSignupChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup\n  method: post\n\
  \  operationId: signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes\n  method: post\n  operationId: createInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes\n  method: get\n  operationId: listInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}\n  method: get\n  operationId: getInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}\n  method: patch\n  operationId: updateInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{id}\n  method: delete\n  operationId: deleteInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{id}/email-human\n\
  \  method: post\n  operationId: emailHuman\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{id}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}/wait\n  method: get\n  operationId: waitForMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}/attachments/{att}\n\
  \  method: get\n  operationId: getAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}/extract\n  method: post\n  operationId: extractMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{id}\n  method: get\n  operationId: getThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads/{id}/reply\n  method: post\n  operationId: replyToThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/replyz-io/agentic-access/replyz-io-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Email
- AI
- Platform
- Inbox
- Privacy
---
