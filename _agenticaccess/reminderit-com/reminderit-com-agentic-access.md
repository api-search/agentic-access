---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: reminderit-com-logs-api-openapi.yml
  format: yaml
  label: ReminderIt Logs API
  slug: reminderit-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-logs-api-openapi.yml
- filename: reminderit-com-recipients-api-openapi.yml
  format: yaml
  label: ReminderIt Recipients API
  slug: reminderit-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-recipients-api-openapi.yml
- filename: reminderit-com-reminders-api-openapi.yml
  format: yaml
  label: ReminderIt Reminders API
  slug: reminderit-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-reminders-api-openapi.yml
- filename: reminderit-com-usage-api-openapi.yml
  format: yaml
  label: ReminderIt Usage API
  slug: reminderit-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-usage-api-openapi.yml
consequence_counts:
  read: 10
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReminderIt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'ReminderIt exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReminderIt
provider_slug: reminderit-com
slug: reminderit-com-agentic-access
source_filename: reminderit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reminderit-com-openapi.yaml, openapi/reminderit-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /reminders\n  method: get\n  operationId: listReminders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reminders\n  method: post\n  operationId: createReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reminders/{id}\n  method: get\n  operationId: getReminder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reminders/{id}\n  method: patch\n  operationId: updateReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reminders/{id}\n  method: delete\n  operationId: deleteReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipients\n  method: get\n  operationId: listRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /logs\n  method: get\n  operationId: getDeliveryLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reminders\n  method: get\n  operationId: listReminders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reminders\n  method: post\n  operationId: createReminder\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reminders/{id}\n  method: get\n  operationId: getReminder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reminders/{id}\n  method: patch\n  operationId: updateReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reminders/{id}\n  method: delete\n  operationId: deleteReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipients\n  method: get\n  operationId: listRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /logs\n  method: get\n  operationId: getDeliveryLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reminderit-com/agentic-access/reminderit-com-agentic-access.yml
summary_line: 16 operations · 6 acting
tags:
- Reminder
- WhatsApp
- Voice Call
- Healthcare
- Software-as-a-Service
---
