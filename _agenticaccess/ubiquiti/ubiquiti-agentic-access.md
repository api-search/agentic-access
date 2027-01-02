---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: ubiquiti-devices-api-openapi.yml
  format: yaml
  label: Ubiquiti Devices API
  slug: ubiquiti-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-devices-api-openapi.yml
- filename: ubiquiti-hosts-api-openapi.yml
  format: yaml
  label: Ubiquiti Hosts API
  slug: ubiquiti-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-hosts-api-openapi.yml
- filename: ubiquiti-isp-metrics-api-openapi.yml
  format: yaml
  label: Ubiquiti ISP Metrics API
  slug: ubiquiti-isp-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-isp-metrics-api-openapi.yml
- filename: ubiquiti-sd-wan-api-openapi.yml
  format: yaml
  label: Ubiquiti SD-WAN API
  slug: ubiquiti-sd-wan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-sd-wan-api-openapi.yml
- filename: ubiquiti-sites-api-openapi.yml
  format: yaml
  label: Ubiquiti Sites API
  slug: ubiquiti-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-sites-api-openapi.yml
- filename: ubiquiti-access-points-api-openapi.yml
  format: yaml
  label: Ubiquiti Access Points API
  slug: ubiquiti-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-access-points-api-openapi.yml
- filename: ubiquiti-assets-api-openapi.yml
  format: yaml
  label: Ubiquiti Assets API
  slug: ubiquiti-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-assets-api-openapi.yml
- filename: ubiquiti-floor-plans-api-openapi.yml
  format: yaml
  label: Ubiquiti Floor Plans API
  slug: ubiquiti-floor-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-floor-plans-api-openapi.yml
- filename: ubiquiti-inventory-api-openapi.yml
  format: yaml
  label: Ubiquiti Inventory API
  slug: ubiquiti-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-inventory-api-openapi.yml
- filename: ubiquiti-project-api-openapi.yml
  format: yaml
  label: Ubiquiti Project API
  slug: ubiquiti-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-project-api-openapi.yml
- filename: ubiquiti-switches-api-openapi.yml
  format: yaml
  label: Ubiquiti Switches API
  slug: ubiquiti-switches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-switches-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ubiquiti Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Ubiquiti exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ubiquiti
provider_slug: ubiquiti
slug: ubiquiti-agentic-access
source_filename: ubiquiti-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/ubiquiti-devices-api-openapi.yml, openapi/ubiquiti-hosts-api-openapi.yml, openapi/ubiquiti-isp-metrics-api-openapi.yml,\n  openapi/ubiquiti-sd-wan-api-openapi.yml, openapi/ubiquiti-sites-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/devices\n  method: get\n  operationId: listDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hosts\n  method: get\n  operationId: listHosts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hosts/{id}\n  method: get\n  operationId: getHostById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ea/isp-metrics/{type}\n  method: get\n  operationId: getIspMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ea/isp-metrics/{type}/query\n  method: post\n  operationId: queryIspMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ea/sd-wan-configs\n  method: get\n  operationId: listSdwanConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ea/sd-wan-configs/{id}\n\
  \  method: get\n  operationId: getSdwanConfigById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ea/sd-wan-configs/{id}/status\n  method: get\n  operationId: getSdwanConfigStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ubiquiti/agentic-access/ubiquiti-agentic-access.yml
summary_line: 9 operations
tags:
- Networking
- Wi-Fi
- Switching
- Routing
- Surveillance
- Access Control
- ISP
- WISP
- UniFi
- UISP
- Ampli FI
---
