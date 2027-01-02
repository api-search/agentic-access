---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 33
api_specs:
- filename: everactive-config-api-openapi.yml
  format: yaml
  label: Everactive Config API
  slug: everactive-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-config-api-openapi.yml
- filename: everactive-evergateways-api-openapi.yml
  format: yaml
  label: Everactive Evergateways API
  slug: everactive-evergateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-evergateways-api-openapi.yml
- filename: everactive-eversensors-api-openapi.yml
  format: yaml
  label: Everactive Eversensors API
  slug: everactive-eversensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-eversensors-api-openapi.yml
- filename: everactive-fulltime-waveform-api-openapi.yml
  format: yaml
  label: Everactive Fulltime Waveform API
  slug: everactive-fulltime-waveform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-fulltime-waveform-api-openapi.yml
- filename: everactive-gateways-api-openapi.yml
  format: yaml
  label: Everactive Gateways API
  slug: everactive-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-gateways-api-openapi.yml
- filename: everactive-health-api-openapi.yml
  format: yaml
  label: Everactive Health API
  slug: everactive-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-health-api-openapi.yml
- filename: everactive-management-api-openapi.yml
  format: yaml
  label: Everactive Management API
  slug: everactive-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-management-api-openapi.yml
- filename: everactive-mqtt-api-openapi.yml
  format: yaml
  label: Everactive Mqtt API
  slug: everactive-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-mqtt-api-openapi.yml
- filename: everactive-network-api-openapi.yml
  format: yaml
  label: Everactive Network API
  slug: everactive-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-network-api-openapi.yml
- filename: everactive-sensors-api-openapi.yml
  format: yaml
  label: Everactive Sensors API
  slug: everactive-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-sensors-api-openapi.yml
- filename: everactive-webhooks-api-openapi.yml
  format: yaml
  label: Everactive Webhooks API
  slug: everactive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-webhooks-api-openapi.yml
consequence_counts:
  read: 33
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Everactive Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'Everactive exposes 50 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Everactive
provider_slug: everactive
slug: everactive-agentic-access
source_filename: everactive-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: generated\nsource: openapi/everactive-air-gap-api-openapi.yml, openapi/everactive-data-service-api-openapi.yml,\n  openapi/everactive-gateway-configuration-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    acting: 17\n    connected: 33\n  by_consequence:\n    write: 17\n    read: 33\n  human_in_the_loop_required: 0\noperations:\n- path: /api-clients\n  method: post\n  operationId: post-api-clients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api-clients\n  method: get\n  operationId: get-api-clients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-clients/{clientId}\n  method: delete\n  operationId: delete-api-client-client-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateways\n  method: post\n  operationId: post-gateways\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateways\n  method: get\n  operationId: get-gateways\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateways/{serialNumber}\n  method: get\n  operationId: get-gateways-serial-number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateways/{serialNumber}\n  method: patch\n  operationId: patch-gateways-serial-number\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateways/{serialNumber}/credentials\n  method: get\n  operationId: get-gateways-serial-number-credentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /gateways/{serialNumber}/status-messages\n  method: get\n  operationId: get-gateways-serial-number-status-messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: get-health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sensors\n  method: post\n  operationId: post-sensors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sensors\n  method: get\n  operationId: get-sensors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /sensors/readings\n  method: get\n  operationId: get-sensors-readings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sensors/timewaveforms\n  method: get\n  operationId: get-sensors-timewaveforms-metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sensors/timewaveforms/{ftwfId}\n  method: get\n  operationId: get-sensors-timewaveforms-ftwfid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sensors/{macAddress}\n  method: get\n  operationId: get-sensors-mac-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sensors/{macAddress}/readings\n\
  \  method: get\n  operationId: get-sensors-mac-address-readings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergateways\n  method: get\n  operationId: get-gateways\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - integration-partner\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergateways/{gatewayIdOrSerialNumber}\n  method: get\n  operationId: get-gateways-gatewayIdOrSerialNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergateways/{gatewayIdOrSerialNumber}\n  method: put\n  operationId: put-gateways-gatewayIdOrSerialNumber\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset-manager\n    - customer-admin\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evergateways/{gatewayIdOrSerialNumber}/status/v1\n  method: get\n  operationId: get-gateways-gatewayIdOrSerialNumber-status-v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergateways/{gatewayIdOrSerialNumber}/status/v3\n  method: get\n  operationId: get-gateways-gatewayIdOrSerialNumber-status-v3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n\
  \    - customer-admin\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergateways/{gatewayIdOrSerialNumber}/status/v3/daily\n  method: get\n  operationId: get-gateways-gatewayIdOrSerialNumber-status-v3-daily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eversensors\n  method: get\n  operationId: get-eversensors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - customer-admin\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eversensors/{macAddress}/readings\n  method: get\n  operationId: get-eversensors-macaddress-readings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - asset-manager\n    - customer-admin\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eversensors/{macAddress}/readings/last\n  method: get\n  operationId: get-eversensors-macaddress-readings-last\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eversensors/{macAddress}/timewaveforms\n  method: get\n  operationId: get-eversensors-macaddress-time-waveforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - integration-partner\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eversensors/{macAddress}/timewaveforms/{waveformId}\n  method: get\n\
  \  operationId: get-eversensors-macaddress-time-waveforms-waveform-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset-manager\n    - customer-admin\n    - integration-partner\n    - read-only\n    - super-admin\n    - user\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: get-health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mqtt-subscriptions\n  method: post\n  operationId: post-mqtt-subscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mqtt-subscriptions\n  method:\
  \ get\n  operationId: get-mqtt-subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - developer\n    - super-admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mqtt-subscriptions/{mqttSubscriptionId}\n  method: get\n  operationId: get-mqtt-subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - developer\n    - super-admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mqtt-subscriptions/{mqttSubscriptionId}\n  method: put\n  operationId: update-mqtt-subscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mqtt-subscriptions/{mqttSubscriptionId}\n\
  \  method: delete\n  operationId: delete-mqtt-subscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: post\n  operationId: post-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: get-webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - developer\n    - super-admin\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: get\n  operationId: get-webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - developer\n    - super-admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: put\n  operationId: update-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: patch\n  operationId: partial-update-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: delete-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - developer\n    - super-admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: get\n  operationId: getConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/ethernet\n  method: get\n  operationId: getETHConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/ethernet\n  method: post\n\
  \  operationId: updateETHConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logs\n  method: get\n  operationId: get-logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mqtt-configuration\n  method: get\n  operationId: getMQTTConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mqtt-configuration\n  method: post\n  operationId: updateMQTTConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ntp\n  method: get\n  operationId: get-ntp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ntp\n  method: post\n  operationId: post-ntp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service-configuration\n  method: get\n  operationId: get-service-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service-configuration\n  method: post\n  operationId: post-service-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/everactive/agentic-access/everactive-agentic-access.yml
summary_line: 50 operations · 17 acting
tags:
- Company
- IoT
- Sensors
- Energy Harvesting
- Ambient Computing
---
