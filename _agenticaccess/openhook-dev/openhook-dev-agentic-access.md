---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: openhook-dev-channel-files-api-openapi.yml
  format: yaml
  label: Openhook Channel Files API
  slug: openhook-dev-channel-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-channel-files-api-openapi.yml
- filename: openhook-dev-channels-api-openapi.yml
  format: yaml
  label: Openhook Channels API
  slug: openhook-dev-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-channels-api-openapi.yml
- filename: openhook-dev-health-api-openapi.yml
  format: yaml
  label: Openhook Health API
  slug: openhook-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-health-api-openapi.yml
- filename: openhook-dev-tools-api-openapi.yml
  format: yaml
  label: Openhook Tools API
  slug: openhook-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Openhook Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/channels
operation_count: 5
overview: 'Openhook exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Openhook
provider_slug: openhook-dev
slug: openhook-dev-agentic-access
source_filename: openhook-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openhook-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    physical: 1\n    write: 2\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/channels\n  method: post\n  operationId: channel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/channel-files\n  method: post\n  operationId:\
  \ uploadChannelFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/channel-files/{file_id}/download\n  method: post\n  operationId: downloadChannelFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools\n  method: get\n  operationId: tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openhook-dev/agentic-access/openhook-dev-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- AI Agents
- Relay
- Open Source
- Private channel
---
