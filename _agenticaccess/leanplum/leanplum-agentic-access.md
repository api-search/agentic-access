---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 16
api_specs:
- filename: leanplum-a-b-tests-api-openapi.yml
  format: yaml
  label: Leanplum A/B Tests API
  slug: leanplum-a-b-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-a-b-tests-api-openapi.yml
- filename: leanplum-campaigns-api-openapi.yml
  format: yaml
  label: Leanplum Campaigns API
  slug: leanplum-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-campaigns-api-openapi.yml
- filename: leanplum-export-data-api-openapi.yml
  format: yaml
  label: Leanplum Export Data API
  slug: leanplum-export-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-export-data-api-openapi.yml
- filename: leanplum-files-and-variables-api-openapi.yml
  format: yaml
  label: Leanplum Files and Variables API
  slug: leanplum-files-and-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-files-and-variables-api-openapi.yml
- filename: leanplum-import-data-api-openapi.yml
  format: yaml
  label: Leanplum Import Data API
  slug: leanplum-import-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-import-data-api-openapi.yml
- filename: leanplum-messages-api-openapi.yml
  format: yaml
  label: Leanplum Messages API
  slug: leanplum-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-messages-api-openapi.yml
- filename: leanplum-user-behavior-api-openapi.yml
  format: yaml
  label: Leanplum User Behavior API
  slug: leanplum-user-behavior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-user-behavior-api-openapi.yml
- filename: leanplum-user-information-api-openapi.yml
  format: yaml
  label: Leanplum User Information API
  slug: leanplum-user-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanplum/openapi/leanplum-user-information-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 1
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Leanplum Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api?action=stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api?action=sendMessage
operation_count: 42
overview: 'Leanplum exposes 42 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 24 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Leanplum
provider_slug: leanplum
slug: leanplum-agentic-access
source_filename: leanplum-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/leanplum-a-b-tests-api-openapi.yml, openapi/leanplum-campaigns-api-openapi.yml,\n  openapi/leanplum-export-data-api-openapi.yml, openapi/leanplum-files-and-variables-api-openapi.yml,\n  openapi/leanplum-import-data-api-openapi.yml, openapi/leanplum-messages-api-openapi.yml, openapi/leanplum-user-behavior-api-openapi.yml,\n  openapi/leanplum-user-information-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 16\n    acting: 26\n  by_consequence:\n    read: 16\n    write: 24\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api?action=getAbTest\n  method: get\n  operationId: getApi?action=getAbTest\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getAbTests\n  method: get\n  operationId: getApi?action=getAbTests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getVariant\n  method: get\n  operationId: getApi?action=getVariant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=startCampaign\n  method: post\n  operationId: postApi?action=startCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=addPostback\n\
  \  method: post\n  operationId: postApi?action=addPostback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=listPostbacks\n  method: get\n  operationId: getApi?action=listPostbacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=deletePostback\n  method: post\n  operationId: postApi?action=deletePostback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=exportData\n  method: get\n\
  \  operationId: getApi?action=exportData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=exportReport\n  method: get\n  operationId: getApi?action=exportReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=exportUser\n  method: get\n  operationId: getApi?action=exportUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=exportUsers\n  method: get\n  operationId: getApi?action=exportUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getExportResults\n  method: get\n  operationId: getApi?action=getExportResults\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getVars\n  method: get\n  operationId: getApi?action=getVars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=setVars\n  method: post\n  operationId: postApi?action=setVars\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=deleteVars\n  method: post\n  operationId: postApi?action=deleteVars\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=downloadFile\n  method: get\n  operationId: getApi?action=downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=uploadFile\n  method: post\n  operationId: postApi?action=uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=multi\n  method: post\n  operationId: postApi?action=multi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api?action=getMultiResults\n  method: get\n  operationId: getApi?action=getMultiResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getMessage\n  method: get\n  operationId: getApi?action=getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getMessages\n  method: get\n  operationId: getApi?action=getMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=getUnsubscribeCategories\n  method: get\n  operationId: getApi?action=getUnsubscribeCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api?action=sendMessage\n  method: post\n  operationId: postApi?action=sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=addAndroidNotificationChannel\n  method: post\n  operationId: postApi?action=addAndroidNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=getAndroidNotificationChannels\n  method: get\n  operationId: getApi?action=getAndroidNotificationChannels\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api?action=deleteAndroidNotificationChannel\n  method: post\n  operationId: postApi?action=deleteAndroidNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=advance\n  method: post\n  operationId: postApi?action=advance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=pauseState\n  method: post\n  operationId: postApi?action=pauseState\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=resumeState\n  method: post\n  operationId: postApi?action=resumeState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=pauseSession\n  method: post\n  operationId: postApi?action=pauseSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api?action=resumeSession\n  method: post\n  operationId: postApi?action=resumeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=heartbeat\n  method: post\n  operationId: postApi?action=heartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=start\n  method: post\n  operationId: postApi?action=start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=stop\n  method: post\n  operationId: postApi?action=stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api?action=track\n  method: post\n  operationId: postApi?action=track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=setUserAttributes\n  method: post\n  operationId: postApi?action=setUserAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=setDeviceAttributes\n  method: post\n  operationId: postApi?action=setDeviceAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=setTrafficSourceInfo\n  method: post\n  operationId: postApi?action=setTrafficSourceInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=registerDevice\n\
  \  method: post\n  operationId: postApi?action=registerDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=deleteUser\n  method: post\n  operationId: postApi?action=deleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=block\n  method: post\n  operationId: postApi?action=block\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api?action=unblock\n  method: post\n  operationId: postApi?action=unblock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/leanplum/agentic-access/leanplum-agentic-access.yml
summary_line: 42 operations · 26 acting · 1 human-in-the-loop
tags:
- Mobile Marketing
- Customer Engagement
- Push Notifications
- Messaging
- A/B Testing
- Analytics
- CleverTap
---
