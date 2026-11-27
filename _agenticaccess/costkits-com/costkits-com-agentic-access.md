---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 18
api_specs:
- filename: costkits-com-bill-analysis-api-openapi.yml
  format: yaml
  label: CostKits Bill Analysis API
  slug: costkits-com-bill-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-bill-analysis-api-openapi.yml
- filename: costkits-com-cost-estimation-api-openapi.yml
  format: yaml
  label: CostKits Cost Estimation API
  slug: costkits-com-cost-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-cost-estimation-api-openapi.yml
- filename: costkits-com-coverage-rules-api-openapi.yml
  format: yaml
  label: CostKits Coverage Rules API
  slug: costkits-com-coverage-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-coverage-rules-api-openapi.yml
- filename: costkits-com-demo-api-openapi.yml
  format: yaml
  label: CostKits Demo API
  slug: costkits-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-demo-api-openapi.yml
- filename: costkits-com-procedure-ontology-api-openapi.yml
  format: yaml
  label: CostKits Procedure Ontology API
  slug: costkits-com-procedure-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-procedure-ontology-api-openapi.yml
- filename: costkits-com-provider-graph-api-openapi.yml
  format: yaml
  label: CostKits Provider Graph API
  slug: costkits-com-provider-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-provider-graph-api-openapi.yml
consequence_counts:
  read: 18
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CostKits Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'CostKits exposes 19 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CostKits
provider_slug: costkits-com
slug: costkits-com-agentic-access
source_filename: costkits-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/costkits-com-bill-analysis-api-openapi.yml, openapi/costkits-com-cost-estimation-api-openapi.yml,\n  openapi/costkits-com-coverage-rules-api-openapi.yml, openapi/costkits-com-demo-api-openapi.yml,\n  openapi/costkits-com-procedure-ontology-api-openapi.yml, openapi/costkits-com-provider-graph-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 1\n    connected: 18\n  by_consequence:\n    write: 1\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/bill-analysis\n  method: post\n  operationId: billAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/estimate/procedure\n  method: post\n  operationId: estimateProcedure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate/liability\n  method: post\n  operationId: estimateLiability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate/full\n  method: post\n  operationId: estimateFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/summary\n  method: get\n  operationId: getCoverageSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/prior-auth\n  method: get\n  operationId: getCoveragePriorAuth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/cost-sharing\n  method: get\n  operationId: getCoverageCostSharing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/frequency\n  method: get\n  operationId: getCoverageFrequency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/triggers\n  method: get\n  operationId: getCoverageTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/procedures\n\
  \  method: get\n  operationId: getCoverageProcedures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/carriers\n  method: get\n  operationId: getCoverageCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/estimate\n  method: get\n  operationId: demoEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/procedures\n  method: get\n  operationId: listProcedures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/procedures/resolve\n  method: get\n  operationId: resolveProcedure\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/procedure/{slug}\n  method: get\n  operationId: getProcedureOntology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/procedure/{slug}/bundle\n  method: get\n  operationId: getProcedureBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/procedure/{slug}/facts\n  method: get\n  operationId: getProcedureFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: getProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}\n\
  \  method: get\n  operationId: getProviderByNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/costkits-com/agentic-access/costkits-com-agentic-access.yml
summary_line: 19 operations · 1 acting
tags:
- Company
- Healthcare
- Medical Billing
- Healthcare Costs
- Price Transparency
- Caregivers
- Insurance
- MCP
---
