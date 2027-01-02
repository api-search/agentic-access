---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 14
api_specs:
- filename: firmwareindex-com-open-data-api-openapi.yml
  format: yaml
  label: FirmwareIndex Open data API
  slug: firmwareindex-com-open-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmwareindex-com/openapi/firmwareindex-com-open-data-api-openapi.yml
- filename: firmwareindex-com-paid-plans-api-openapi.yml
  format: yaml
  label: FirmwareIndex Paid plans API
  slug: firmwareindex-com-paid-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmwareindex-com/openapi/firmwareindex-com-paid-plans-api-openapi.yml
consequence_counts:
  read: 14
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FirmwareIndex Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'FirmwareIndex exposes 18 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FirmwareIndex
provider_slug: firmwareindex-com
slug: firmwareindex-com-agentic-access
source_filename: firmwareindex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/firmwareindex-com-openapi.json, openapi/firmwareindex-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 14\n    acting: 4\n  by_consequence:\n    read: 14\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/models/{model}.json\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prefixes.json\n  method: get\n  operationId: getBuildPrefixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/smr.json\n  method: get\n  operationId: getSecurityBulletins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tac.json\n  method: get\n  operationId: getTacList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hardware.json\n  method: get\n  operationId: getHardware\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pro/changes/latest.json\n  method: get\n  operationId: getLatestChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pro/changes/{date}.json\n  method: get\n  operationId: getChangesByDate\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pro/verify\n  method: post\n  operationId: verifyBuilds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pro/fleet-check\n  method: post\n  operationId: checkFleet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models/{model}.json\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prefixes.json\n  method: get\n  operationId: getBuildPrefixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/smr.json\n  method: get\n  operationId: getSecurityBulletins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tac.json\n  method: get\n  operationId: getTacList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hardware.json\n  method: get\n  operationId: getHardware\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pro/changes/latest.json\n \
  \ method: get\n  operationId: getLatestChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pro/changes/{date}.json\n  method: get\n  operationId: getChangesByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pro/verify\n  method: post\n  operationId: verifyBuilds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pro/fleet-check\n  method: post\n  operationId: checkFleet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/firmwareindex-com/agentic-access/firmwareindex-com-agentic-access.yml
summary_line: 18 operations · 4 acting
tags:
- Company
- Firmware
- Samsung
- Metadata
- API
---
