---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 11
api_specs:
- filename: mermail-app-agent-api-openapi.yml
  format: yaml
  label: Mermail Agent API
  slug: mermail-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mermail-app/openapi/mermail-app-agent-api-openapi.yml
- filename: mermail-app-mermail-agent-marketplace-api-openapi.yml
  format: yaml
  label: Mermail Mermail Agent Marketplace API
  slug: mermail-app-mermail-agent-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mermail-app/openapi/mermail-app-mermail-agent-marketplace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mermail Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/v1/mailboxes/{mailboxId}/emails
operation_count: 16
overview: 'Mermail exposes 16 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mermail
provider_slug: mermail-app
slug: mermail-app-agentic-access
source_filename: mermail-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mermail-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 11\n    acting: 5\n  by_consequence:\n    read: 11\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api\n  method: get\n  operationId: getAgentApiEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes\n  method: post\n  operationId: agentCreateMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/mailboxes\n  method: get\n  operationId: agentListMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}\n  method: get\n  operationId: agentGetMailbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/emails\n  method: get\n  operationId: agentListEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/emails\n  method: post\n  operationId: agentSendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/mailboxes/{mailboxId}/emails/{emailId}\n  method: get\n  operationId: agentGetEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/emails/{emailId}/context\n  method: get\n  operationId: agentGetEmailContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/search\n  method: get\n  operationId: agentSearchEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/threads/{threadId}\n  method: get\n  operationId: agentGetThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/attachments/{attachmentId}\n  method: get\n  operationId: agentGetAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/folders\n  method: get\n  operationId: agentListFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/custom-labels\n  method: get\n  operationId: agentListCustomLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/mailboxes/{mailboxId}/emails/{emailId}/reply\n  method: post\n  operationId: agentReplyToEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/mailboxes/{mailboxId}/emails/{emailId}/forward\n  method: post\n  operationId: agentForwardEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/mailboxes/{mailboxId}/drafts\n  method: post\n  operationId: agentSaveDraft\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mermail-app/agentic-access/mermail-app-agentic-access.yml
summary_line: 16 operations · 5 acting
tags:
- Email
- Artificial Intelligence
- Wallets
- Automation
---
