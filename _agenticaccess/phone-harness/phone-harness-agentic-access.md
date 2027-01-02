---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 15
api_specs:
- filename: phone-harness-account-api-openapi.yml
  format: yaml
  label: Phone Harness Account API
  slug: phone-harness-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-account-api-openapi.yml
- filename: phone-harness-adb-api-openapi.yml
  format: yaml
  label: Phone Harness ADB API
  slug: phone-harness-adb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-adb-api-openapi.yml
- filename: phone-harness-history-api-openapi.yml
  format: yaml
  label: Phone Harness History API
  slug: phone-harness-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-history-api-openapi.yml
- filename: phone-harness-imessage-api-openapi.yml
  format: yaml
  label: Phone Harness I Message API
  slug: phone-harness-imessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-imessage-api-openapi.yml
- filename: phone-harness-phone-api-openapi.yml
  format: yaml
  label: Phone Harness Phone API
  slug: phone-harness-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-phone-api-openapi.yml
- filename: phone-harness-service-api-openapi.yml
  format: yaml
  label: Phone Harness Service API
  slug: phone-harness-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-service-api-openapi.yml
- filename: phone-harness-sessions-api-openapi.yml
  format: yaml
  label: Phone Harness Sessions API
  slug: phone-harness-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-sessions-api-openapi.yml
consequence_counts:
  physical: 3
  read: 15
  safety-critical: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Phone Harness Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/devices/{id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/keys/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/profile/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /sessions/{sid}/adb
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /sessions/{sid}/adb/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/devices/{device_id}/imessage/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/devices/{device_id}/imessage/webhook/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sessions/{sid}/op
operation_count: 30
overview: 'Phone Harness exposes 30 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 7 write, 3 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Phone Harness
provider_slug: phone-harness
slug: phone-harness-agentic-access
source_filename: phone-harness-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/phone-harness-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 15\n    connected: 15\n  by_consequence:\n    write: 7\n    read: 15\n    safety-critical: 5\n    physical: 3\n  human_in_the_loop_required: 5\noperations:\n- path: /sessions\n  method: post\n  operationId: create-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: get\n  operationId: list-sessions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}\n  method: get\n  operationId: get-session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}\n  method: delete\n  operationId: end-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/requests/{request_key}\n  method: get\n  operationId: recover-create-request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}/frame.png\n  method: get\n  operationId: get-snapshot\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}/owner-viewer\n  method: get\n  operationId: get-owner-viewer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}/viewer\n  method: get\n  operationId: get-viewer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: get-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/profile/reset\n  method: post\n  operationId: reset-profile\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/devices/{id}/reset\n  method: post\n  operationId: reset-device\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/keys\n  method: get\n  operationId: list-api-keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/keys\n  method: post\n  operationId: create-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/keys/revoke\n  method: post\n  operationId: revoke-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /history/page\n  method: get\n  operationId: list-history-page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: get-recent-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: get-health\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}/adb\n  method: post\n  operationId: enable-adb\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/{sid}/adb\n  method: get\n  operationId: get-adb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}/adb\n  method: delete\n  operationId: revoke-adb\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /sessions/{sid}/adb/reset\n  method: post\n  operationId: reset-adb\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/devices/{device_id}/imessage/request\n  method: post\n  operationId: request-imessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices/{device_id}/imessage\n  method: get\n  operationId: get-imessage-status\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/devices/{device_id}/imessage\n  method: put\n  operationId: update-imessage-settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices/{device_id}/imessage/webhook/test\n  method: post\n  operationId: test-imessage-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices/{device_id}/imessage/setup\n  method: post\n  operationId: run-imessage-setup\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices/{device_id}/imessage/messages\n  method: post\n  operationId: send-imessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices/{device_id}/imessage/messages\n  method: get\n  operationId: list-imessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/devices/{device_id}/imessage/messages/{message_id}\n  method:\
  \ get\n  operationId: get-imessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{sid}/op\n  method: post\n  operationId: send-imessage-from-session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/phone-harness/agentic-access/phone-harness-agentic-access.yml
summary_line: 30 operations · 15 acting · 5 human-in-the-loop
tags:
- Company
- Mobile Devices
- Cloud Phones
- Android
- I Phone
- I Message
- AI Agents
- Device Automation
- MCP
---
