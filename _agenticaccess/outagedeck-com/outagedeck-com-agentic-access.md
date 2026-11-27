---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: outagedeck-com-badges-api-openapi.yml
  format: yaml
  label: OutageDeck Badges API
  slug: outagedeck-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-badges-api-openapi.yml
- filename: outagedeck-com-incidents-api-openapi.yml
  format: yaml
  label: OutageDeck Incidents API
  slug: outagedeck-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-incidents-api-openapi.yml
- filename: outagedeck-com-monitoring-api-openapi.yml
  format: yaml
  label: OutageDeck Monitoring API
  slug: outagedeck-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-monitoring-api-openapi.yml
- filename: outagedeck-com-providers-api-openapi.yml
  format: yaml
  label: OutageDeck Providers API
  slug: outagedeck-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-providers-api-openapi.yml
- filename: outagedeck-com-services-api-openapi.yml
  format: yaml
  label: OutageDeck Services API
  slug: outagedeck-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-services-api-openapi.yml
- filename: outagedeck-com-status-api-openapi.yml
  format: yaml
  label: OutageDeck Status API
  slug: outagedeck-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-status-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OutageDeck Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'OutageDeck exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OutageDeck
provider_slug: outagedeck-com
slug: outagedeck-com-agentic-access
source_filename: outagedeck-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/outagedeck-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/status\n  method: get\n  operationId: getStatusOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/{providerSlug}\n  method: get\n\
  \  operationId: getProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incidents\n  method: get\n  operationId: listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incidents/{incidentSlug}\n  method: get\n  operationId: getIncident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/services/{serviceSlug}\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/badges/{providerSlug}\n  method: get\n  operationId: getProviderBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/badges/services/{serviceSlug}\n  method: get\n  operationId: getServiceBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/outagedeck-com/agentic-access/outagedeck-com-agentic-access.yml
summary_line: 10 operations
tags:
- Cloud Status
- incident tracking
- Alerts
- Developer Tools
---
