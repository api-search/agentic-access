---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 2
api_specs:
- filename: reflecto-dev-devices-api-openapi.yml
  format: yaml
  label: Reflecto Devices API
  slug: reflecto-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-devices-api-openapi.yml
- filename: reflecto-dev-interactions-api-openapi.yml
  format: yaml
  label: Reflecto Interactions API
  slug: reflecto-dev-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-interactions-api-openapi.yml
- filename: reflecto-dev-pushover-compatibility-api-openapi.yml
  format: yaml
  label: Reflecto Pushover compatibility API
  slug: reflecto-dev-pushover-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-pushover-compatibility-api-openapi.yml
- filename: reflecto-dev-reminders-api-openapi.yml
  format: yaml
  label: Reflecto Reminders API
  slug: reflecto-dev-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-reminders-api-openapi.yml
- filename: reflecto-dev-send-api-openapi.yml
  format: yaml
  label: Reflecto Send API
  slug: reflecto-dev-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-send-api-openapi.yml
- filename: reflecto-dev-sms-assistant-api-openapi.yml
  format: yaml
  label: Reflecto SMS (assistant) API
  slug: reflecto-dev-sms-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-sms-assistant-api-openapi.yml
consequence_counts:
  physical: 4
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Reflecto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages.json
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send/{token}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sms-agent/sends
operation_count: 10
overview: 'Reflecto exposes 10 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reflecto
provider_slug: reflecto-dev
slug: reflecto-dev-agentic-access
source_filename: reflecto-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reflecto-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 8\n    connected: 2\n  by_consequence:\n    physical: 4\n    write: 4\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/send\n  method: post\n  operationId: send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/send/{token}\n  method: post\n  operationId: sendCapability\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages.json\n  method: post\n  operationId: pushoverCompat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/interactions\n  method: post\n  operationId: createInteraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/interactions/{id}\n  method: get\n  operationId: getInteraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reminders\n  method: post\n  operationId: createReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reminders/{id}\n  method: delete\n  operationId: cancelReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/devices/{deviceId}/ring\n  method: post\n  operationId: ringDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sms-agent/contact-queries\n  method: post\n  operationId: findSmsContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sms-agent/sends\n  method: post\n  operationId: sendSmsToContact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/reflecto-dev/agentic-access/reflecto-dev-agentic-access.yml
summary_line: 10 operations · 8 acting
tags:
- Company
- Notification
- Encryption
- Cross-Device
- Open-Source
---
