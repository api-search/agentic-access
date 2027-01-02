---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: phalangeai-com-agent-api-openapi.yml
  format: yaml
  label: Phalange Agent API
  slug: phalangeai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-agent-api-openapi.yml
- filename: phalangeai-com-catalog-api-openapi.yml
  format: yaml
  label: Phalange Catalog API
  slug: phalangeai-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-catalog-api-openapi.yml
- filename: phalangeai-com-changes-api-openapi.yml
  format: yaml
  label: Phalange Changes API
  slug: phalangeai-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-changes-api-openapi.yml
- filename: phalangeai-com-cities-api-openapi.yml
  format: yaml
  label: Phalange Cities API
  slug: phalangeai-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-cities-api-openapi.yml
- filename: phalangeai-com-compliance-api-openapi.yml
  format: yaml
  label: Phalange Compliance API
  slug: phalangeai-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-compliance-api-openapi.yml
- filename: phalangeai-com-openapi-json-api-openapi.yml
  format: yaml
  label: Phalange Openapi.json API
  slug: phalangeai-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-openapi-json-api-openapi.yml
- filename: phalangeai-com-paid-api-openapi.yml
  format: yaml
  label: Phalange Paid API
  slug: phalangeai-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-paid-api-openapi.yml
- filename: phalangeai-com-risk-summary-api-openapi.yml
  format: yaml
  label: Phalange Risk Summary API
  slug: phalangeai-com-risk-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-risk-summary-api-openapi.yml
- filename: phalangeai-com-usage-api-openapi.yml
  format: yaml
  label: Phalange Usage API
  slug: phalangeai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-usage-api-openapi.yml
- filename: phalangeai-com-venues-api-openapi.yml
  format: yaml
  label: Phalange Venues API
  slug: phalangeai-com-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-venues-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Phalange Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Phalange exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Phalange
provider_slug: phalangeai-com
slug: phalangeai-com-agentic-access
source_filename: phalangeai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/phalangeai-com-api-openapi.json, openapi/phalangeai-com-api-paid-openapi.yaml,\n  openapi/phalangeai-com-eat-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 11\n    acting: 1\n  by_consequence:\n    read: 11\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/paid/nursing/evidence-pack\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/agent/call\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/paid/nursing/evidence-pack\n  method: get\n  operationId: getNursingEvidencePack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compliance/lookup\n  method: get\n  operationId: complianceLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/v1/venues/search\n  method: get\n  operationId: searchVenues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/venues/{cityId}/{venueKey}\n  method: get\n  operationId: getVenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk-summary\n  method: get\n  operationId: riskSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/phalangeai-com/agentic-access/phalangeai-com-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Company
- Public Records
- AI
- Data Intelligence
- Open Data
---
