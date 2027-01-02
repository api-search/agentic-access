---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: fairseal-io-anchoring-api-openapi.yml
  format: yaml
  label: FairSeal Anchoring API
  slug: fairseal-io-anchoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-anchoring-api-openapi.yml
- filename: fairseal-io-data-safety-api-openapi.yml
  format: yaml
  label: FairSeal Data Safety API
  slug: fairseal-io-data-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-data-safety-api-openapi.yml
- filename: fairseal-io-discovery-api-openapi.yml
  format: yaml
  label: FairSeal Discovery API
  slug: fairseal-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-discovery-api-openapi.yml
- filename: fairseal-io-entropy-api-openapi.yml
  format: yaml
  label: FairSeal Entropy API
  slug: fairseal-io-entropy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-entropy-api-openapi.yml
- filename: fairseal-io-games-api-openapi.yml
  format: yaml
  label: FairSeal Games API
  slug: fairseal-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-games-api-openapi.yml
- filename: fairseal-io-randomness-api-openapi.yml
  format: yaml
  label: FairSeal Randomness API
  slug: fairseal-io-randomness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-randomness-api-openapi.yml
- filename: fairseal-io-system-api-openapi.yml
  format: yaml
  label: FairSeal System API
  slug: fairseal-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-system-api-openapi.yml
- filename: fairseal-io-verification-api-openapi.yml
  format: yaml
  label: FairSeal Verification API
  slug: fairseal-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-verification-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FairSeal Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/pii/detect
operation_count: 16
overview: 'FairSeal exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FairSeal
provider_slug: fairseal-io
slug: fairseal-io-agentic-access
source_filename: fairseal-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fairseal-io-api-openapi.yml, openapi/fairseal-io-x402-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: getServiceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/entropy\n  method: get\n  operationId: getEntropy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/games\n  method: get\n  operationId: getGameCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/games/dice/bet\n  method: post\n  operationId: placeDiceBet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/games/sicbo/bet\n  method: post\n  operationId: placeSicBoBet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rng/generate\n  method: post\n  operationId: generateRNG\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/games/{gameId}\n  method: get\n  operationId: getGameResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/{gameId}\n  method: get\n  operationId: verifyGame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recent\n  method: get\n  operationId: getRecentGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rng/latest\n  method: get\n  operationId: getRngLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/veo/verify\n  method: post\n  operationId: verifyVEO\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pii/detect\n  method: post\n  operationId: detectPII\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/x402\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/anchor\n  method: post\n  operationId: postAnchorV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fairseal-io/agentic-access/fairseal-io-agentic-access.yml
summary_line: 16 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- Cryptography
- Randomness
- Provably Fair
- AI Agents
- Notarization
- Blockchain
- x402
- Gaming
- Verification
---
