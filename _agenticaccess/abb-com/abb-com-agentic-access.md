---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 42
api_specs:
- filename: abb-com-auth-api-openapi.yml
  format: yaml
  label: ABB Auth API
  slug: abb-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-auth-api-openapi.yml
- filename: abb-com-companies-api-openapi.yml
  format: yaml
  label: ABB Companies API
  slug: abb-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-companies-api-openapi.yml
- filename: abb-com-devices-api-openapi.yml
  format: yaml
  label: ABB Devices API
  slug: abb-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-devices-api-openapi.yml
- filename: abb-com-drives-api-openapi.yml
  format: yaml
  label: ABB Drives API
  slug: abb-com-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-drives-api-openapi.yml
- filename: abb-com-experimental-api-api-openapi.yml
  format: yaml
  label: ABB experimental API
  slug: abb-com-experimental-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-experimental-api-api-openapi.yml
- filename: abb-com-locations-api-openapi.yml
  format: yaml
  label: ABB Locations API
  slug: abb-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-locations-api-openapi.yml
- filename: abb-com-maintenanceplans-api-openapi.yml
  format: yaml
  label: ABB Maintenance Plans API
  slug: abb-com-maintenanceplans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-maintenanceplans-api-openapi.yml
- filename: abb-com-rest-api-openapi.yml
  format: yaml
  label: ABB Rest API
  slug: abb-com-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-rest-api-openapi.yml
- filename: abb-com-serviceevents-api-openapi.yml
  format: yaml
  label: ABB Service Events API
  slug: abb-com-serviceevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-serviceevents-api-openapi.yml
- filename: abb-com-sites-api-openapi.yml
  format: yaml
  label: ABB Sites API
  slug: abb-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-sites-api-openapi.yml
- filename: abb-com-user-api-openapi.yml
  format: yaml
  label: ABB User API
  slug: abb-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-user-api-openapi.yml
- filename: abb-com-users-api-openapi.yml
  format: yaml
  label: ABB Users API
  slug: abb-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-users-api-openapi.yml
- filename: abb-com-users-data-api-openapi.yml
  format: yaml
  label: ABB Users / Data API
  slug: abb-com-users-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-users-data-api-openapi.yml
- filename: abb-com-values-api-openapi.yml
  format: yaml
  label: ABB Values API
  slug: abb-com-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-values-api-openapi.yml
- filename: abb-com-ws-api-openapi.yml
  format: yaml
  label: ABB Ws API
  slug: abb-com-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-ws-api-openapi.yml
consequence_counts:
  read: 42
  safety-critical: 9
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 9
kind: agentic-access
layout: agentic-access
method: generated
name: ABB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/car-charger/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/car-charging-system/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/heat-pump/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/inverter/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/smart-plug/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/switch/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/control/water-heater/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/control/battery/{sensorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/control/v2x/{sensorId}
operation_count: 69
overview: 'ABB exposes 69 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 18 write, and 9 safety-critical.


  9 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ABB
provider_slug: abb-com
slug: abb-com-agentic-access
source_filename: abb-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/abb-com-free-at-home-local-api-openapi.yml, openapi/abb-com-lca-web-api-openapi.yml,\n  openapi/abb-com-mybuildings-energy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    connected: 42\n    acting: 27\n  by_consequence:\n    read: 42\n    write: 18\n    safety-critical: 9\n  human_in_the_loop_required: 9\noperations:\n- path: /api/rest/configuration\n  method: get\n  operationId: getconfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/devicelist\n  method: get\n  operationId: getdevicelist\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/device/{sysap}/{device}\n  method: get\n  operationId: getdevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/device/{sysap}/{device}\n  method: post\n  operationId: patchDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rest/datapoint/{sysap}/{device}.{channel}.{datapoint}\n  method: get\n  operationId: getdatapoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/datapoint/{sysap}/{device}.{channel}.{datapoint}\n\
  \  method: put\n  operationId: putdatapoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rest/auxiliarydata/{sysap}/{device}/{channel}/{index}\n  method: put\n  operationId: putAuxiliaryData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ws\n  method: get\n  operationId: ws\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/virtualdevice/{sysap}/{serial}\n  method: put\n  operationId: create-virtual-device\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rest/notification\n  method: post\n  operationId: postnotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rest/proxydevice/{sysap}/{deviceClass}/{device}/action/{action}\n  method: get\n  operationId: proxydevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/proxydevice/{sysap}/{deviceClass}/{device}/value/{value}\n  method: put\n  operationId:\
  \ proxydevice_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rest/sysap\n  method: get\n  operationId: getsysap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rest/pairings\n  method: get\n  operationId: getpairings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/create-company\n  method: post\n  operationId: post-api-v1-companies-create-company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drives/edit-drive\n  method: put\n  operationId: put-api-v1-drives-edit-drive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drives/register-drive\n  method: post\n  operationId: post-api-v1-drives-register-drive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/locations/create-or-update-building\n  method: post\n  operationId: post-api-v1-locations-create-or-update-building\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/locations/create-or-update-room\n  method: post\n  operationId: post-api-v1-locations-create-or-update-room\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maintenanceplans/get-drive-maintenance-plan\n  method: post\n  operationId: post-api-v1-maintenanceplans-get-drive-maintenance-plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maintenanceplans/update-drive-maintenance-plan\n  method: put\n  operationId: put-api-v1-maintenanceplans-update-drive-maintenance-plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/serviceevents/get-service-events-by-serial\n  method: get\n  operationId: get-api-v1-serviceevents-get-service-events-by-serial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/serviceevents/create-new-service-event\n  method: post\n  operationId: post-api-v1-serviceevents-create-new-service-event\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/serviceevents/delete-service-event\n  method: delete\n  operationId: delete-api-v1-serviceevents-delete-service-event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/create-site\n  method: post\n  operationId: post-api-v1-sites-create-site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/values/get-states\n  method: get\n  operationId: get-api-v1-values-get-states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/values/get-product-data\n  method: get\n  operationId: get-api-v1-values-get-product-data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/get-company-list\n  method: get\n  operationId: get-api-v1-companies-get-company-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/get-company-details\n  method: get\n  operationId: get-api-v1-companies-get-company-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/drives/get-drive-details\n  method: get\n  operationId: get-api-v1-drives-get-drive-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/drives/get-drive-details-list\n  method: get\n  operationId: get-api-v1-drives-get-drive-details-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/get-company-site-list\n  method: get\n  operationId: get-api-v1-sites-get-company-site-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/get-company-site-details\n  method: get\n  operationId: get-api-v1-sites-get-company-site-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/get-dib-user-profile\n  method: get\n  operationId: get-api-v1-user-get-dib-user-profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/overview\n  method: get\n  operationId: getV1Overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscription\n  method: get\n  operationId: getV1Subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: get\n  operationId: getV1Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers\n  method:\
  \ get\n  operationId: getV2Customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/control/tariff\n  method: get\n  operationId: getV1ControlTariff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{abbId}\n  method: get\n  operationId: getV1CustomersSmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{userId}\n  method: get\n  operationId: getV1SubscriptionsUserid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers/{abbId}\n  method: get\n  operationId: getV2CustomersSmid\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/devices/supported\n  method: get\n  operationId: getV3DevicesSupported\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chart/gateway/{abbId}\n  method: get\n  operationId: getV1ChartGatewaySmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/consumption/gateway/{abbId}\n  method: get\n  operationId: getV1ConsumptionGatewaySmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/consumption/sensor/{sensorId}\n  method: get\n  operationId: getV1ConsumptionSensorSensorid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data/zev/{abbId}\n  method: get\n  operationId: getV1DataZevSmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/info/gateway/{abbId}\n  method: get\n  operationId: getV1InfoGatewaySmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/info/user/{uId}\n  method: get\n  operationId: getV1InfoUserUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statistics/gateways/{abbId}\n  method: get\n  operationId: getV1StatisticsGatewaysSmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tariff/gateways/{abbId}\n\
  \  method: get\n  operationId: getV1TariffGatewaysSmid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{abbId}/devices\n  method: get\n  operationId: getV3UsersSmidDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{abbId}/tariffs\n  method: get\n  operationId: getV3UsersSmidTariffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/devices/{deviceId}/data/range\n  method: get\n  operationId: getV3DevicesDeviceidDataRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{abbId}/tariff/dynamic\n  method: get\n  operationId: getV3UsersSmidTariffDynamic\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{abbId}/data/forecast\n  method: get\n  operationId: getV3UsersSmidDataForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{abbId}/data/stream\n  method: get\n  operationId: getV3UsersSmidDataStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{abbId}/data/range\n  method: get\n  operationId: getV3UsersSmidDataRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/auth/refresh\n  method: post\n  operationId: postV3AuthRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configure/sensor-priority/{sensorId}\n  method: put\n  operationId: putV1ConfigureSensorprioritySensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/control/car-charger/{sensorId}\n  method: put\n  operationId: putV1ControlCarchargerSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /v1/control/car-charging-system/{sensorId}\n  method: put\n  operationId: putV1ControlCarchargingsystemSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/control/heat-pump/{sensorId}\n  method: put\n  operationId: putV1ControlHeatpumpSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/control/inverter/{sensorId}\n  method: put\n  operationId: putV1ControlInverterSensorid\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/control/smart-plug/{sensorId}\n  method: put\n  operationId: putV1ControlSmartplugSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/control/switch/{sensorId}\n  method: put\n  operationId: putV1ControlSwitchSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n\
  \      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/control/water-heater/{sensorId}\n  method: put\n  operationId: putV1ControlWaterheaterSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/control/battery/{sensorId}\n  method: put\n  operationId: putV2ControlBatterySensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/control/v2x/{sensorId}\n  method: put\n  operationId:\
  \ putV2ControlV2xSensorid\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/abb-com/agentic-access/abb-com-agentic-access.yml
summary_line: 69 operations · 27 acting · 9 human-in-the-loop
tags:
- Company
- Electrification
- Automation
- Smart Buildings
- Home Automation
- Energy Management
- Industrial
- IoT
- Drives
---
