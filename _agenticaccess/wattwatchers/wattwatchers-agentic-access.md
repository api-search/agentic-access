---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: wattwatchers-devices-api-openapi.yml
  format: yaml
  label: Wattwatchers Devices API
  slug: wattwatchers-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-devices-api-openapi.yml
- filename: wattwatchers-long-energy-api-openapi.yml
  format: yaml
  label: Wattwatchers Long Energy API
  slug: wattwatchers-long-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-long-energy-api-openapi.yml
- filename: wattwatchers-modbus-api-openapi.yml
  format: yaml
  label: Wattwatchers Modbus API
  slug: wattwatchers-modbus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-modbus-api-openapi.yml
- filename: wattwatchers-short-energy-api-openapi.yml
  format: yaml
  label: Wattwatchers Short Energy API
  slug: wattwatchers-short-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-short-energy-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wattwatchers Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Wattwatchers exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wattwatchers
provider_slug: wattwatchers
slug: wattwatchers-agentic-access
source_filename: wattwatchers-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/wattwatchers-devices-api-openapi.yml, openapi/wattwatchers-long-energy-api-openapi.yml,\n  openapi/wattwatchers-modbus-api-openapi.yml, openapi/wattwatchers-short-energy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 13\n    acting: 1\n  by_consequence:\n    read: 13\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /devices\n  method: get\n  operationId: listDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{device-id}\n  method: get\n  operationId: getDevice\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{device-id}\n  method: patch\n  operationId: updateDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/channel-categories\n  method: get\n  operationId: getChannelCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/models\n  method: get\n  operationId: getDeviceModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /long-energy/{device-id}\n  method: get\n  operationId: getLongEnergyData\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /long-energy/{device-id}/first\n  method: get\n  operationId: getFirstLongEnergyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /long-energy/{device-id}/latest\n  method: get\n  operationId: getLatestLongEnergyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modbus/{device-id}\n  method: get\n  operationId: getModbusData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modbus/{device-id}/first\n  method: get\n  operationId: getFirstModbusData\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modbus/{device-id}/latest\n  method: get\n  operationId: getLatestModbusData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /short-energy/{device-id}\n  method: get\n  operationId: getShortEnergyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /short-energy/{device-id}/first\n  method: get\n  operationId: getFirstShortEnergyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /short-energy/{device-id}/latest\n  method: get\n  operationId: getLatestShortEnergyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wattwatchers/agentic-access/wattwatchers-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Energy
- Australia
- Utilities
- Electricity
- Smart Metering
- Energy Data
- IoT
- Solar
- DER
- Demand Response
---
