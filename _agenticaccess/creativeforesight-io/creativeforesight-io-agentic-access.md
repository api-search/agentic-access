---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 24
api_specs:
- filename: creativeforesight-io-catalog-api-openapi.yml
  format: yaml
  label: Creative Foresight Catalog API
  slug: creativeforesight-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-catalog-api-openapi.yml
- filename: creativeforesight-io-diagnostics-api-openapi.yml
  format: yaml
  label: Creative Foresight Diagnostics API
  slug: creativeforesight-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-diagnostics-api-openapi.yml
- filename: creativeforesight-io-flows-api-openapi.yml
  format: yaml
  label: Creative Foresight Flows API
  slug: creativeforesight-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-flows-api-openapi.yml
- filename: creativeforesight-io-insights-api-openapi.yml
  format: yaml
  label: Creative Foresight Insights API
  slug: creativeforesight-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-insights-api-openapi.yml
- filename: creativeforesight-io-keys-api-openapi.yml
  format: yaml
  label: Creative Foresight Keys API
  slug: creativeforesight-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-keys-api-openapi.yml
- filename: creativeforesight-io-observations-api-openapi.yml
  format: yaml
  label: Creative Foresight Observations API
  slug: creativeforesight-io-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-observations-api-openapi.yml
- filename: creativeforesight-io-signals-api-openapi.yml
  format: yaml
  label: Creative Foresight Signals API
  slug: creativeforesight-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signals-api-openapi.yml
- filename: creativeforesight-io-signing-api-openapi.yml
  format: yaml
  label: Creative Foresight Signing API
  slug: creativeforesight-io-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signing-api-openapi.yml
- filename: creativeforesight-io-signup-api-openapi.yml
  format: yaml
  label: Creative Foresight Signup API
  slug: creativeforesight-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signup-api-openapi.yml
consequence_counts:
  read: 24
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Creative Foresight Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys/revoke
operation_count: 34
overview: 'Creative Foresight exposes 34 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Creative Foresight
provider_slug: creativeforesight-io
slug: creativeforesight-io-agentic-access
source_filename: creativeforesight-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/creativeforesight-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 24\n    acting: 10\n  by_consequence:\n    read: 24\n    write: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regions\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/pages\n\
  \  method: get\n  operationId: listDataPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicators\n  method: get\n  operationId: listIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicators/{code}\n  method: get\n  operationId: getIndicator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/rotate\n  method:\
  \ post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/revoke\n  method: post\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/recover\n  method: post\n  operationId: requestKeyRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/recover/confirm\n  method: post\n  operationId: confirmKeyRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/observations\n  method: get\n  operationId: listObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/vintages\n  method: get\n  operationId: listObservationVintages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows\n  method: get\n  operationId: listFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/panel\n  method: get\n  operationId: getPanel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/latest\n  method: get\n  operationId: getLatestObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights\n  method: get\n  operationId: getInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask\n  method: get\n  operationId: ask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/briefings\n  method: get\n  operationId: listBriefings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/briefings\n  method: post\n  operationId: createBriefing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/briefings/public\n  method: get\n  operationId: listPublicBriefings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/briefings/public/{slug}\n  method: get\n  operationId: getPublicBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/briefings/{id}\n  method: get\n  operationId: getBriefing\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/briefings/{id}\n  method: delete\n  operationId: deleteBriefing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/briefings/{id}/runs\n  method: get\n  operationId: listBriefingRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/active\n  method: get\n  operationId: listActiveSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId:\
  \ listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sign\n  method: post\n  operationId: createSignatureEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sign/{envelopeId}\n  method: get\n  operationId: getSignatureEnvelope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sign/{envelopeId}/artifacts/{kind}\n  method: get\n  operationId: getSignatureArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sign/{envelopeId}/cancel\n\
  \  method: post\n  operationId: cancelSignatureEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sign/s/{token}\n  method: get\n  operationId: getSigningSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sign/s/{token}\n  method: post\n  operationId: submitSignature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sign/s/{token}/document\n  method: get\n  operationId: getSigningDocument\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/creativeforesight-io/agentic-access/creativeforesight-io-agentic-access.yml
summary_line: 34 operations · 10 acting · 1 human-in-the-loop
tags:
- Company
- Economic Data
- Time Series
- Statistics
- Financial Data
- MCP
- x402
- Agents
- E-Signature
---
