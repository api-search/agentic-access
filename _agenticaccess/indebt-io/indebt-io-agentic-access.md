---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 8
api_specs:
- filename: indebt-io-account-api-openapi.yml
  format: yaml
  label: Indebtio Account API
  slug: indebt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-account-api-openapi.yml
- filename: indebt-io-briefing-api-openapi.yml
  format: yaml
  label: Indebtio Briefing API
  slug: indebt-io-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-briefing-api-openapi.yml
- filename: indebt-io-debts-api-openapi.yml
  format: yaml
  label: Indebtio Debts API
  slug: indebt-io-debts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-debts-api-openapi.yml
- filename: indebt-io-export-api-openapi.yml
  format: yaml
  label: Indebtio Export API
  slug: indebt-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-export-api-openapi.yml
- filename: indebt-io-nudges-api-openapi.yml
  format: yaml
  label: Indebtio Nudges API
  slug: indebt-io-nudges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-nudges-api-openapi.yml
- filename: indebt-io-payments-api-openapi.yml
  format: yaml
  label: Indebtio Payments API
  slug: indebt-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-payments-api-openapi.yml
- filename: indebt-io-reminders-api-openapi.yml
  format: yaml
  label: Indebtio Reminders API
  slug: indebt-io-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-reminders-api-openapi.yml
- filename: indebt-io-webhooks-api-openapi.yml
  format: yaml
  label: Indebtio Webhooks API
  slug: indebt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 4
  read: 8
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Indebtio Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /debts/{debtId}/access
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /debts/{debtId}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /debts/{debtId}/reminders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/respond
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/undo
operation_count: 22
overview: 'Indebtio exposes 22 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 9 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Indebtio
provider_slug: indebt-io
slug: indebt-io-agentic-access
source_filename: indebt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/indebt-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 8\n    acting: 14\n  by_consequence:\n    read: 8\n    write: 9\n    safety-critical: 1\n    physical: 4\n  human_in_the_loop_required: 1\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: patch\n  operationId: updateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /briefing\n  method: get\n  operationId: getBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debts\n  method: get\n  operationId: listDebts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debts\n  method: post\n  operationId: createDebt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debts/{debtId}\n  method: get\n  operationId: getDebt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debts/{debtId}\n  method: patch\n  operationId: updateDebt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debts/{debtId}\n  method: delete\n  operationId: deleteDebt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debts/{debtId}/close\n  method: post\n  operationId: closeDebt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debts/{debtId}/access\n  method: post\n  operationId: regenerateAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /debts/{debtId}/replies\n  method: post\n  operationId: reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debts/{debtId}/payments\n  method: post\n  operationId: recordPayment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{paymentId}/respond\n  method: post\n  operationId: respondToPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{paymentId}/undo\n  method: post\n  operationId: undoPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reminders\n  method: get\n  operationId: listReminders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debts/{debtId}/reminders\n  method: post\n  operationId: scheduleReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reminders/{reminderId}\n  method: patch\n  operationId: updateReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nudges/{nudgeId}/sent\n  method: post\n  operationId: markReminderSent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /export\n  method: get\n  operationId: exportData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/indebt-io/agentic-access/indebt-io-agentic-access.yml
summary_line: 22 operations · 14 acting · 1 human-in-the-loop
tags:
- Company
- Personal Finance
- IOU
- Debt Tracking
- Reminders
- MCP
- Open Source
- Webhook
---
