---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 31
api_specs:
- filename: exspeedite-com-a2a-api-openapi.yml
  format: yaml
  label: EXSPEEDITE A2a API
  slug: exspeedite-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-a2a-api-openapi.yml
- filename: exspeedite-com-agent-tools-json-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Agent Tools.json API
  slug: exspeedite-com-agent-tools-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-agent-tools-json-api-openapi.yml
- filename: exspeedite-com-agentic-discovery-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Agentic Discovery API
  slug: exspeedite-com-agentic-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-agentic-discovery-api-openapi.yml
- filename: exspeedite-com-ask-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Ask API
  slug: exspeedite-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-ask-api-openapi.yml
- filename: exspeedite-com-carrier-lookup-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Carrier Lookup API
  slug: exspeedite-com-carrier-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-carrier-lookup-api-openapi.yml
- filename: exspeedite-com-data-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Data API
  slug: exspeedite-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-data-api-openapi.yml
- filename: exspeedite-com-entity-profile-json-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Entity Profile.json API
  slug: exspeedite-com-entity-profile-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-entity-profile-json-api-openapi.yml
- filename: exspeedite-com-knowledge-graph-jsonld-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Knowledge Graph.jsonld API
  slug: exspeedite-com-knowledge-graph-jsonld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-knowledge-graph-jsonld-api-openapi.yml
- filename: exspeedite-com-llms-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Llms API
  slug: exspeedite-com-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-llms-api-openapi.yml
- filename: exspeedite-com-lookup-carrier-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Lookup Carrier API
  slug: exspeedite-com-lookup-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-lookup-carrier-api-openapi.yml
- filename: exspeedite-com-mcp-api-openapi.yml
  format: yaml
  label: EXSPEEDITE MCP API
  slug: exspeedite-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-mcp-api-openapi.yml
- filename: exspeedite-com-open-freight-ai-datasets-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Open Freight AI Datasets API
  slug: exspeedite-com-open-freight-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-open-freight-ai-datasets-api-openapi.yml
- filename: exspeedite-com-well-known-api-openapi.yml
  format: yaml
  label: EXSPEEDITE .well Known API
  slug: exspeedite-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 31
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EXSPEEDITE Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
operation_count: 34
overview: 'EXSPEEDITE exposes 34 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EXSPEEDITE
provider_slug: exspeedite-com
slug: exspeedite-com-agentic-access
source_filename: exspeedite-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/exspeedite-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 31\n    acting: 3\n  by_consequence:\n    read: 31\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: get\n  operationId: getMcpEndpointInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: invokeMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/server-card\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lookup_carrier\n  method: get\n  operationId: lookupFmcsaCarrier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/carrier_lookup\n  method: get\n  operationId: lookupCarrierTelemetryFlat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity-profile.json\n  method: get\n  operationId: getEntityProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /agent-tools.json\n  method: get\n  operationId: getWebMcpToolsManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/us-commercial-fleet-capacity-2026-summary.json\n  method: get\n  operationId: getFleetCapacityDatasetJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/us-commercial-fleet-capacity-2026-summary.csv\n  method: get\n  operationId: getFleetCapacityDatasetCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/mid-market-carrier-margin-leakage-benchmark.csv\n  method: get\n  operationId: getMarginLeakageMethodCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /data/eia-on-highway-diesel-2026-11-23.csv\n  method: get\n  operationId: getEiaDieselWeeklyCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/us-motor-carrier-state-index-2026.json\n  method: get\n  operationId: getStateFleetIndexDatasetJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/us-motor-carrier-state-index-2026.csv\n  method: get\n  operationId: getStateFleetIndexDatasetCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/us-canada-border-gateways-2026.json\n  method: get\n  operationId: getUsCanadaBorderGatewaysJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /data/us-canada-border-gateways-2026.csv\n  method: get\n  operationId: getUsCanadaBorderGatewaysCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/usda-freight-scale-conversion-factors-2026.json\n  method: get\n  operationId: getUsdaFreightScaleConversionFactorsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/usda-freight-scale-conversion-factors-2026.csv\n  method: get\n  operationId: getUsdaFreightScaleConversionFactorsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/tms-ai-safety-rung-governance-2026.json\n  method: get\n  operationId: getTmsAiSafetyRungGovernanceJson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/exspeedite-mcp-client-configs.json\n  method: get\n  operationId: getExspeediteMcpClientConfigsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms/{brief}.md\n  method: get\n  operationId: getPureMarkdownRagBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-graph.jsonld\n  method: get\n  operationId: getUnifiedKnowledgeGraphJsonLd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/carrier-onboarding-fraud-scoring-rubric-2026.json\n  method: get\n  operationId: getCarrierFraudScoringRubricJson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/carrier-onboarding-fraud-scoring-rubric-2026.csv\n  method: get\n  operationId: getCarrierFraudScoringRubricCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: get\n  operationId: getA2aServiceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: invokeA2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /ask\n  method: get\n  operationId: askNlwebGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askNlwebPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: getAgentSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/nlweb.json\n  method: get\n  operationId: getNlwebDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getA2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpWellKnownServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-eval-benchmarks.json\n  method: get\n  operationId: getAiEvalBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /widgets/manifest.json\n  method: get\n  operationId: getEmbeddableWidgetsManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exspeedite-agentic-web.postman_collection.json\n\
  \  method: get\n  operationId: getPostmanCollectionV21\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/exspeedite-com/agentic-access/exspeedite-com-agentic-access.yml
summary_line: 34 operations · 3 acting
tags:
- Company
- Transportation Management System
- Freight
- Logistics
- Trucking
- EDI
- MCP
- A2A
- Open Data
---
