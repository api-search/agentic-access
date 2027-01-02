---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 17
api_specs:
- filename: zairalabs-ai-account-api-openapi.yml
  format: yaml
  label: Zaira Labs Account API
  slug: zairalabs-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-account-api-openapi.yml
- filename: zairalabs-ai-bug-report-api-openapi.yml
  format: yaml
  label: Zaira Labs Bug Report API
  slug: zairalabs-ai-bug-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-bug-report-api-openapi.yml
- filename: zairalabs-ai-catalog-api-openapi.yml
  format: yaml
  label: Zaira Labs Catalog API
  slug: zairalabs-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-catalog-api-openapi.yml
- filename: zairalabs-ai-categories-api-openapi.yml
  format: yaml
  label: Zaira Labs Categories API
  slug: zairalabs-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-categories-api-openapi.yml
- filename: zairalabs-ai-compare-api-openapi.yml
  format: yaml
  label: Zaira Labs Compare API
  slug: zairalabs-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-compare-api-openapi.yml
- filename: zairalabs-ai-health-api-openapi.yml
  format: yaml
  label: Zaira Labs Health API
  slug: zairalabs-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-health-api-openapi.yml
- filename: zairalabs-ai-report-api-openapi.yml
  format: yaml
  label: Zaira Labs Report API
  slug: zairalabs-ai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-report-api-openapi.yml
- filename: zairalabs-ai-request-tool-api-openapi.yml
  format: yaml
  label: Zaira Labs Request Tool API
  slug: zairalabs-ai-request-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-request-tool-api-openapi.yml
- filename: zairalabs-ai-scopes-api-openapi.yml
  format: yaml
  label: Zaira Labs Scopes API
  slug: zairalabs-ai-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-scopes-api-openapi.yml
- filename: zairalabs-ai-search-api-openapi.yml
  format: yaml
  label: Zaira Labs Search API
  slug: zairalabs-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-search-api-openapi.yml
- filename: zairalabs-ai-stacks-api-openapi.yml
  format: yaml
  label: Zaira Labs Stacks API
  slug: zairalabs-ai-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-stacks-api-openapi.yml
- filename: zairalabs-ai-tools-api-openapi.yml
  format: yaml
  label: Zaira Labs Tools API
  slug: zairalabs-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-tools-api-openapi.yml
- filename: zairalabs-ai-typeahead-api-openapi.yml
  format: yaml
  label: Zaira Labs Typeahead API
  slug: zairalabs-ai-typeahead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-typeahead-api-openapi.yml
- filename: zairalabs-ai-versions-api-openapi.yml
  format: yaml
  label: Zaira Labs Versions API
  slug: zairalabs-ai-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-versions-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Zaira Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /stacks/{idOrName}/members/{slug}
operation_count: 26
overview: 'Zaira Labs exposes 26 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 8 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zaira Labs
provider_slug: zairalabs-ai
slug: zairalabs-ai-agentic-access
source_filename: zairalabs-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/klaxon-api-guide-openapi.json, openapi/klaxon-api-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 17\n    acting: 9\n  by_consequence:\n    read: 17\n    write: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{slug}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /tools/{slug}/alternatives\n  method: get\n  operationId: getAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /versions\n  method: get\n  operationId: listVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report\n  method: get\n  operationId: getStackReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report\n  method: post\n  operationId: postStackReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /typeahead\n  method: get\n  operationId: typeahead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-tool\n  method: post\n  operationId: requestTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scopes\n  method: get\n  operationId: scopes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stacks\n  method: get\n  operationId: listStacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /stacks\n  method: post\n  operationId: registerStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stacks/{idOrName}\n  method: delete\n  operationId: deleteStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stacks/{idOrName}/status\n  method: get\n  operationId: stackStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stacks/{idOrName}/members/{slug}\n  method: patch\n  operationId: setMemberLevel\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stacks/{idOrName}/members/{slug}\n  method: delete\n  operationId: unwatchMember\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stacks/{idOrName}/context\n  method: patch\n  operationId: setContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stacks/{idOrName}/routes\n  method: get\n  operationId: listRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stacks/{idOrName}/routes\n  method: post\n  operationId: addRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stacks/{idOrName}/export/cyclonedx\n  method: get\n  operationId: exportCyclonedx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /bug-report\n  method: post\n  operationId: fileBugReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zairalabs-ai/agentic-access/zairalabs-ai-agentic-access.yml
summary_line: 26 operations · 9 acting · 1 human-in-the-loop
tags:
- AI Agents
- Developer Tools
- guide
---
