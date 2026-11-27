---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 8
api_specs:
- filename: myenergi-command-api-openapi.yml
  format: yaml
  label: myenergi Command API
  slug: myenergi-command-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-command-api-openapi.yml
- filename: myenergi-device-api-openapi.yml
  format: yaml
  label: myenergi Device API
  slug: myenergi-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-device-api-openapi.yml
- filename: myenergi-device-settings-api-openapi.yml
  format: yaml
  label: myenergi Device settings API
  slug: myenergi-device-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-device-settings-api-openapi.yml
- filename: myenergi-devices-api-openapi.yml
  format: yaml
  label: myenergi Devices API
  slug: myenergi-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-devices-api-openapi.yml
- filename: myenergi-gridpay-api-openapi.yml
  format: yaml
  label: myenergi Grid Pay API
  slug: myenergi-gridpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-gridpay-api-openapi.yml
consequence_counts:
  read: 8
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: myenergi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'myenergi exposes 17 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: myenergi
provider_slug: myenergi
slug: myenergi-agentic-access
source_filename: myenergi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/myenergi-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 9\n    connected: 8\n  by_consequence:\n    write: 9\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /devices/command/set-zappi-lock-function/{deviceSerialNo}\n  method: post\n  operationId: device-command-setZappiLockFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/command/handle-zappi-boost/{deviceSerialNo}\n\
  \  method: post\n  operationId: device-command-handleZappiBoost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/command/status/{deviceSerialNo}/{commandId}\n  method: get\n  operationId: device-command-getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/info/{product}/{deviceSerialNo}\n  method: get\n  operationId: device-info-getByProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{deviceSerialNo}/lock-function\n  method: get\n  operationId: device-getZappiLockFunction\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{deviceSerialNo}/ble-pin\n  method: get\n  operationId: device-getBlePin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/config/set-auto-schedule/{deviceSerialNo}\n  method: post\n  operationId: device-config-setAutoSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/config/deactivate-auto-schedule/{deviceSerialNo}\n  method: post\n  operationId: device-config-deactivateAutoSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/config/activate-auto-schedule/{deviceSerialNo}\n  method: post\n  operationId: device-config-activateAutoSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/config/update-tariff/{deviceSerialNo}\n  method: patch\n  operationId: device-config-updateTariff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/config/tariff/{deviceSerialNo}\n\
  \  method: get\n  operationId: device-config-getTariff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/gridpay/activate/{deviceSerialNo}\n  method: post\n  operationId: device-gridpay-activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/gridpay/deactivate/{deviceSerialNo}\n  method: post\n  operationId: device-gridpay-deactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/gridpay/eligibility/{deviceSerialNo}\n\
  \  method: get\n  operationId: device-gridpay-getEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/gridpay/activation/{deviceSerialNo}\n  method: get\n  operationId: device-gridpay-getActivation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/user-settings/{deviceSerialNo}\n  method: get\n  operationId: device-userDeviceSettings-getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/user-settings/{deviceSerialNo}\n  method: post\n  operationId: device-userDeviceSettings-setSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/myenergi/agentic-access/myenergi-agentic-access.yml
summary_line: 17 operations · 9 acting
tags:
- Company
- Renewable Energy
- EV Charging
- Solar
- Battery Storage
---
