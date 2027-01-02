---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 18
api_specs:
- filename: shruwd-io-brands-api-openapi.yml
  format: yaml
  label: Shruwd Brands API
  slug: shruwd-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-brands-api-openapi.yml
- filename: shruwd-io-connections-api-openapi.yml
  format: yaml
  label: Shruwd Connections API
  slug: shruwd-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-connections-api-openapi.yml
- filename: shruwd-io-discovery-api-openapi.yml
  format: yaml
  label: Shruwd Discovery API
  slug: shruwd-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-discovery-api-openapi.yml
- filename: shruwd-io-entities-api-openapi.yml
  format: yaml
  label: Shruwd Entities API
  slug: shruwd-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-entities-api-openapi.yml
- filename: shruwd-io-findings-api-openapi.yml
  format: yaml
  label: Shruwd Findings API
  slug: shruwd-io-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-findings-api-openapi.yml
- filename: shruwd-io-measurement-api-openapi.yml
  format: yaml
  label: Shruwd Measurement API
  slug: shruwd-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-measurement-api-openapi.yml
- filename: shruwd-io-prompts-api-openapi.yml
  format: yaml
  label: Shruwd Prompts API
  slug: shruwd-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-prompts-api-openapi.yml
- filename: shruwd-io-workspace-api-openapi.yml
  format: yaml
  label: Shruwd Workspace API
  slug: shruwd-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-workspace-api-openapi.yml
consequence_counts:
  read: 18
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shruwd Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Shruwd exposes 33 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shruwd
provider_slug: shruwd-io
slug: shruwd-io-agentic-access
source_filename: shruwd-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shruwd-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 18\n    acting: 15\n  by_consequence:\n    read: 18\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /workspace\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: post\n  operationId: createBrand\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}\n  method: patch\n  operationId: updateBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}\n  method: delete\n  operationId: archiveBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/prompts\n  method: get\n  operationId: listPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/prompts\n  method: post\n  operationId: addPrompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/{promptGroupId}\n  method: patch\n  operationId: updatePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/{promptGroupId}\n  method: delete\n  operationId: removePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/entities\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/entities\n  method: post\n  operationId: addEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityId}\n  method: put\n  operationId: setEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityId}\n  method: delete\n  operationId: removeEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/cycles\n  method: get\n  operationId: listCycles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/cycles\n\
  \  method: post\n  operationId: runMeasurement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/visibility\n  method: get\n  operationId: getVisibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/visibility/series\n  method: get\n  operationId: getVisibilitySeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/crawlers\n  method: get\n  operationId: getCrawlers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /brands/{brandId}/crawlers/paths\n  method: get\n  operationId: listCrawlerPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/crawlers/pages\n  method: get\n  operationId: listCrawlerPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/findings\n  method: get\n  operationId: listFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /findings/{findingId}\n  method: get\n  operationId:\
  \ getFinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /findings/{findingId}/transition\n  method: post\n  operationId: transitionFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/ingest-token\n  method: post\n  operationId: createIngestToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/suggestions\n  method: get\n  operationId: listSuggestions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/setup-suggestions\n  method: get\n  operationId: getSetupSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/setup-suggestions\n  method: post\n  operationId: createSetupSuggestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/answers\n  method: get\n  operationId: listAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suggestions/{suggestionId}/accept\n\
  \  method: post\n  operationId: acceptSuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suggestions/{suggestionId}/dismiss\n  method: post\n  operationId: dismissSuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shruwd-io/agentic-access/shruwd-io-agentic-access.yml
summary_line: 33 operations · 15 acting
tags:
- Artificial Intelligence
- Search Visibility
- Marketing
- Analytics
- B2B
---
