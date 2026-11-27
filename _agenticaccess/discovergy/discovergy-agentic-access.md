---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 15
api_specs:
- filename: discovergy-access-api-openapi.yml
  format: yaml
  label: inexogy Access API
  slug: discovergy-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-access-api-openapi.yml
- filename: discovergy-calendar-api-openapi.yml
  format: yaml
  label: inexogy Calendar API
  slug: discovergy-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-calendar-api-openapi.yml
- filename: discovergy-disaggregation-api-openapi.yml
  format: yaml
  label: inexogy Disaggregation API
  slug: discovergy-disaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-disaggregation-api-openapi.yml
- filename: discovergy-loadprofile-api-openapi.yml
  format: yaml
  label: inexogy Load Profile API
  slug: discovergy-loadprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-loadprofile-api-openapi.yml
- filename: discovergy-metadata-api-openapi.yml
  format: yaml
  label: inexogy Metadata API
  slug: discovergy-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-metadata-api-openapi.yml
- filename: discovergy-oauth1-api-openapi.yml
  format: yaml
  label: inexogy O Auth1 API
  slug: discovergy-oauth1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-oauth1-api-openapi.yml
- filename: discovergy-readings-api-openapi.yml
  format: yaml
  label: inexogy Readings API
  slug: discovergy-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-readings-api-openapi.yml
- filename: discovergy-virtual-api-openapi.yml
  format: yaml
  label: inexogy Virtual API
  slug: discovergy-virtual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-virtual-api-openapi.yml
consequence_counts:
  read: 15
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: inexogy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'inexogy exposes 26 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: inexogy
provider_slug: discovergy
slug: discovergy-agentic-access
source_filename: discovergy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/discovergy-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 11\n    connected: 15\n  by_consequence:\n    write: 11\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth1/access_token\n  method: post\n  operationId: getAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth1/authorize\n  method: get\n  operationId: getVerifier\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth1/consumer_token\n  method: post\n  operationId: getConsumerCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth1/request_token\n  method: post\n  operationId: getRequestToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activities\n  method: get\n  operationId: getActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /alert\n  method: post\n  operationId: addAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices\n  method: get\n  operationId: getDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disaggregation\n  method: get\n  operationId: getDisaggregationResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disaggregation\n  method: post\n  operationId: pushDisaggregationResults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /field_names\n  method: get\n  operationId: getFieldNamesFromMeter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /last_reading\n  method: get\n  operationId: getLastReading\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /load_profile\n  method: get\n  operationId: getLoadProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters\n  method: get\n  operationId: getAccessibleMetersForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /nilm\n  method: post\n  operationId: getDisaggregationResults_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readings\n  method: get\n  operationId: getReadings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readings\n  method: post\n  operationId: storeReadings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statistics\n  method: get\n  operationId: getStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /tariff\n  method: post\n  operationId: setTariff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /virtual_meter\n  method: get\n  operationId: getSubmeters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtual_meter\n  method: post\n  operationId: createVirtualMeter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /virtual_meter\n  method: delete\n  operationId: destroyVirtualMeter\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /website_access_code\n  method: get\n  operationId: getAccessCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendars\n  method: get\n  operationId: listCalendars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendars\n  method: post\n  operationId: addInterval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /calendars\n  method: delete\n  operationId: removeInterval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/intervals\n  method: get\n  operationId: listIntervals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/discovergy/agentic-access/discovergy-agentic-access.yml
summary_line: 26 operations · 11 acting
tags:
- Company
- Smart Metering
- Energy
- Data Platform
- Germany
---
