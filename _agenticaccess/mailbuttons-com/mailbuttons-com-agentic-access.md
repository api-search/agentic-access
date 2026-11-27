---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: mailbuttons-com-auth-api-openapi.yml
  format: yaml
  label: Mailbuttons Auth API
  slug: mailbuttons-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-auth-api-openapi.yml
- filename: mailbuttons-com-jmap-api-openapi.yml
  format: yaml
  label: Mailbuttons Jmap API
  slug: mailbuttons-com-jmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-jmap-api-openapi.yml
- filename: mailbuttons-com-mailboxes-api-openapi.yml
  format: yaml
  label: Mailbuttons Mailboxes API
  slug: mailbuttons-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-mailboxes-api-openapi.yml
- filename: mailbuttons-com-memory-api-openapi.yml
  format: yaml
  label: Mailbuttons Memory API
  slug: mailbuttons-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-memory-api-openapi.yml
- filename: mailbuttons-com-policy-api-openapi.yml
  format: yaml
  label: Mailbuttons Policy API
  slug: mailbuttons-com-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-policy-api-openapi.yml
- filename: mailbuttons-com-send-api-openapi.yml
  format: yaml
  label: Mailbuttons Send API
  slug: mailbuttons-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-send-api-openapi.yml
- filename: mailbuttons-com-threads-api-openapi.yml
  format: yaml
  label: Mailbuttons Threads API
  slug: mailbuttons-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-threads-api-openapi.yml
- filename: mailbuttons-com-webhooks-api-openapi.yml
  format: yaml
  label: Mailbuttons Webhooks API
  slug: mailbuttons-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 13
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mailbuttons Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mailboxes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mailboxes/{mailbox_id}/messages/{email_id}/bounce
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mailboxes/{mailbox_id}/send
operation_count: 29
overview: 'Mailbuttons exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 13 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mailbuttons
provider_slug: mailbuttons-com
slug: mailbuttons-com-agentic-access
source_filename: mailbuttons-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mailbuttons-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 16\n    connected: 13\n  by_consequence:\n    write: 13\n    read: 13\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/otp/cli-exchange\n  method: post\n  operationId: cliExchangeOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/otp/request\n  method: post\n  operationId: requestOtp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/otp/verify\n  method: post\n  operationId: verifyOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jmap\n  method: post\n  operationId: jmapRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jmap/session\n  method: get\n  operationId: jmapSession\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes\n  method: get\n  operationId: listMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes\n  method: post\n  operationId: createMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}\n  method: delete\n  operationId: deleteMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}\n  method: get\n  operationId: getMailbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}\n  method: put\n  operationId: updateMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/memory/download\n  method: get\n  operationId: downloadMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/memory/lock\n  method: post\n\
  \  operationId: acquireMemoryLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/memory/metadata\n  method: get\n  operationId: getMemoryMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/memory/unlock\n  method: post\n  operationId: releaseMemoryLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/memory/upload\n  method: post\n\
  \  operationId: uploadMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/messages/new\n  method: get\n  operationId: listNewMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/messages/{email_id}\n  method: get\n  operationId: getEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/messages/{email_id}/attachments/{blob_id}\n  method: get\n  operationId: downloadAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/messages/{email_id}/bounce\n  method: post\n  operationId: bounceEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/messages/{email_id}/reply\n  method: post\n  operationId: replyToEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/policy\n  method: get\n  operationId: getPolicy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/policy\n  method: put\n  operationId: putPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/send\n  method: post\n  operationId: sendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/threads\n  method: get\n  operationId: listThreads\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/threads/{thread_id}\n  method: get\n  operationId: getThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/threads/{thread_id}/messages\n  method: get\n  operationId: getThreadMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}/webhooks\n  method: post\n  operationId: registerWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailbox_id}/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mailbuttons-com/agentic-access/mailbuttons-com-agentic-access.yml
summary_line: 29 operations · 16 acting
tags:
- AI Agents
- Quoting
---
