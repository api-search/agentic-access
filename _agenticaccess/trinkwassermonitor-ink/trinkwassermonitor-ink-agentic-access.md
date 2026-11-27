---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: trinkwassermonitor-ink-changes-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Changes API
  slug: trinkwassermonitor-ink-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-changes-api-openapi.yml
- filename: trinkwassermonitor-ink-changes-atom-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Changes.atom API
  slug: trinkwassermonitor-ink-changes-atom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-changes-atom-api-openapi.yml
- filename: trinkwassermonitor-ink-evidence-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Evidence API
  slug: trinkwassermonitor-ink-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-evidence-api-openapi.yml
- filename: trinkwassermonitor-ink-gaps-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Gaps API
  slug: trinkwassermonitor-ink-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-gaps-api-openapi.yml
- filename: trinkwassermonitor-ink-location-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Location API
  slug: trinkwassermonitor-ink-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-location-api-openapi.yml
- filename: trinkwassermonitor-ink-nearby-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Nearby API
  slug: trinkwassermonitor-ink-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-nearby-api-openapi.yml
- filename: trinkwassermonitor-ink-nearest-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Nearest API
  slug: trinkwassermonitor-ink-nearest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-nearest-api-openapi.yml
- filename: trinkwassermonitor-ink-site-stats-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Site Stats API
  slug: trinkwassermonitor-ink-site-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-site-stats-api-openapi.yml
- filename: trinkwassermonitor-ink-substances-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Substances API
  slug: trinkwassermonitor-ink-substances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-substances-api-openapi.yml
- filename: trinkwassermonitor-ink-verify-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Verify API
  slug: trinkwassermonitor-ink-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-verify-api-openapi.yml
- filename: trinkwassermonitor-ink-water-api-openapi.yml
  format: yaml
  label: Trinkwassermonitor Water API
  slug: trinkwassermonitor-ink-water-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinkwassermonitor-ink/openapi/trinkwassermonitor-ink-water-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trinkwassermonitor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Trinkwassermonitor exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trinkwassermonitor
provider_slug: trinkwassermonitor-ink
slug: trinkwassermonitor-ink-agentic-access
source_filename: trinkwassermonitor-ink-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trinkwassermonitor-ink-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/location\n  method: get\n  operationId: findLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/water\n  method: get\n  operationId: getWaterQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nearby\n  method: get\n  operationId:\
  \ findNearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nearest\n  method: get\n  operationId: findNearest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence\n  method: get\n  operationId: getEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: get\n  operationId: verifyClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gaps\n  method: get\n  operationId: getDataGaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes.atom\n  method: get\n  operationId: getChangesFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/substances\n  method: get\n  operationId: listSubstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/substances/{key}\n  method: get\n  operationId: getSubstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-stats\n  method: get\n  operationId: getSiteStats\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trinkwassermonitor-ink/agentic-access/trinkwassermonitor-ink-agentic-access.yml
summary_line: 12 operations
tags:
- Water
- Data
- Environment
- Germany
- Public
---
