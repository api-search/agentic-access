---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 15
api_specs:
- filename: knowlaritycommunicationspvtltd-agents-api-openapi.yml
  format: yaml
  label: Knowlarity Agents API
  slug: knowlaritycommunicationspvtltd-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-agents-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-call-logs-api-openapi.yml
  format: yaml
  label: Knowlarity Call Logs API
  slug: knowlaritycommunicationspvtltd-call-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-call-logs-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-calls-api-openapi.yml
  format: yaml
  label: Knowlarity Calls API
  slug: knowlaritycommunicationspvtltd-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-calls-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-campaigns-api-openapi.yml
  format: yaml
  label: Knowlarity Campaigns API
  slug: knowlaritycommunicationspvtltd-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-campaigns-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-notifications-api-openapi.yml
  format: yaml
  label: Knowlarity Notifications API
  slug: knowlaritycommunicationspvtltd-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-notifications-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-numbers-api-openapi.yml
  format: yaml
  label: Knowlarity Numbers API
  slug: knowlaritycommunicationspvtltd-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-numbers-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-obd-call-center-api-openapi.yml
  format: yaml
  label: Knowlarity OBD Call Center API
  slug: knowlaritycommunicationspvtltd-obd-call-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-obd-call-center-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-phonebook-api-openapi.yml
  format: yaml
  label: Knowlarity Phonebook API
  slug: knowlaritycommunicationspvtltd-phonebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-phonebook-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-sound-api-openapi.yml
  format: yaml
  label: Knowlarity Sound API
  slug: knowlaritycommunicationspvtltd-sound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-sound-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-tasks-api-openapi.yml
  format: yaml
  label: Knowlarity Tasks API
  slug: knowlaritycommunicationspvtltd-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-tasks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 15
  safety-critical: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Knowlarity Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /{channel}/v1/account/call/campaign
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /{channel}/v1/account/notifications
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /{channel}/v1/account/call-center/add_call_to_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{channel}/v1/account/call-center/create_order/
operation_count: 26
overview: 'Knowlarity exposes 26 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 7 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Knowlarity
provider_slug: knowlaritycommunicationspvtltd
slug: knowlaritycommunicationspvtltd-agentic-access
source_filename: knowlaritycommunicationspvtltd-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/knowlaritycommunicationspvtltd-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 11\n    connected: 15\n  by_consequence:\n    write: 7\n    read: 15\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /{channel}/v1/account/call/makecall\n  method: post\n  operationId: makeOutboundCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/call/campaign\n\
  \  method: get\n  operationId: getCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/call/campaign\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/call/campaign\n  method: put\n  operationId: updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{channel}/v1/account/call/campaign/add-numbers\n\
  \  method: post\n  operationId: campaignAddNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/call-center/create_order/\n  method: post\n  operationId: createOrderOBDCallCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/call-center/add_call_to_order\n  method: put\n  operationId: addCallToOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/calllog\n  method: get\n  operationId: getCallLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/call/get-detailed-call-log\n  method: get\n  operationId: getDetailedCallLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/sr/calllog\n  method: post\n  operationId: getCallLogRecordsNewUI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/agent\n  method: get\n  operationId:\
  \ getAgentsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/agent/{id}\n  method: get\n  operationId: getAgentDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/tasks\n  method: get\n  operationId: getTaskList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/tasks/{id}\n  method: get\n  operationId: getTaskDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/contacts/phonebook/\n  method: get\n  operationId: getPhonebook\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/contacts/phonebook/\n  method: post\n  operationId: createPhonebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/sound\n  method: get\n  operationId: getSounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/sound\n  method: post\n  operationId: uploadSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/numbers\n  method: get\n  operationId: getBoughtNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/numbers\n  method: post\n  operationId: buyNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/numbers/Circle\n  method: get\n  operationId: getCircles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/account/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/numbers/AvailablePhoneNumbers\n  method: get\n  operationId: getAvailableNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/notifications\n  method: get\n  operationId: listNotificationRegistrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{channel}/v1/account/notifications\n  method: post\n  operationId: registerForNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{channel}/v1/account/notifications\n\
  \  method: put\n  operationId: toggleNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/agentic-access/knowlaritycommunicationspvtltd-agentic-access.yml
summary_line: 26 operations · 11 acting · 2 human-in-the-loop
tags:
- Communications
- Cloud
- Telephony
- Artificial Intelligence
- Enterprise
---
