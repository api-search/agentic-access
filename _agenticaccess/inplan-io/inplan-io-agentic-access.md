---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: inplan-io-check-api-openapi.yml
  format: yaml
  label: InPlan Check API
  slug: inplan-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-check-api-openapi.yml
- filename: inplan-io-coverage-api-openapi.yml
  format: yaml
  label: InPlan Coverage API
  slug: inplan-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-coverage-api-openapi.yml
- filename: inplan-io-plans-api-openapi.yml
  format: yaml
  label: InPlan Plans API
  slug: inplan-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-plans-api-openapi.yml
- filename: inplan-io-providers-api-openapi.yml
  format: yaml
  label: InPlan Providers API
  slug: inplan-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-providers-api-openapi.yml
- filename: inplan-io-status-api-openapi.yml
  format: yaml
  label: InPlan Status API
  slug: inplan-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-status-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: InPlan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'InPlan exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InPlan
provider_slug: inplan-io
slug: inplan-io-agentic-access
source_filename: inplan-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/inplan-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/providers/{npi}\n  method: get\n  operationId: getProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}/plans\n  method: get\n  operationId: listProviderPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}/employer-networks\n\
  \  method: get\n  operationId: listEmployerNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}/medicaid-plans\n  method: get\n  operationId: listMedicaidPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}/locations\n  method: get\n  operationId: listLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}/tax-ids\n  method: get\n  operationId: listTaxIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  operationId: check\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check/batch\n  method: post\n  operationId: checkBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/plans\n  method: get\n  operationId: searchPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans/{plan_id}\n  method: get\n  operationId: getPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans/{plan_id}/benefits\n  method: get\n  operationId: getPlanBenefits\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans/{plan_id}/drugs/{drug}\n  method: get\n  operationId: getPlanDrug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans/{plan_id}/providers\n  method: get\n  operationId: listPlanProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inplan-io/agentic-access/inplan-io-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Company
- Healthcare
- Health Insurance
- Provider Networks
- Health Plans
- Medicare Advantage
- NPI
- MCP
---
