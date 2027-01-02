---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: kylon-io-catalog-api-openapi.yml
  format: yaml
  label: Kylon Catalog API
  slug: kylon-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-catalog-api-openapi.yml
- filename: kylon-io-connections-api-openapi.yml
  format: yaml
  label: Kylon Connections API
  slug: kylon-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-connections-api-openapi.yml
- filename: kylon-io-demo-api-openapi.yml
  format: yaml
  label: Kylon Demo API
  slug: kylon-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-demo-api-openapi.yml
- filename: kylon-io-execution-api-openapi.yml
  format: yaml
  label: Kylon Execution API
  slug: kylon-io-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-execution-api-openapi.yml
- filename: kylon-io-help-center-api-openapi.yml
  format: yaml
  label: Kylon Help Center API
  slug: kylon-io-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-help-center-api-openapi.yml
- filename: kylon-io-toolkits-api-openapi.yml
  format: yaml
  label: Kylon Toolkits API
  slug: kylon-io-toolkits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-toolkits-api-openapi.yml
consequence_counts:
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kylon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Kylon exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kylon
provider_slug: kylon-io
slug: kylon-io-agentic-access
source_filename: kylon-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/kylon-docs-openapi.yml, openapi/kylon-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 10\n    acting: 5\n  by_consequence:\n    read: 10\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /proxy/tools/connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proxy/tools/search\n  method: get\n  operationId: searchToolkits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /proxy/tools/auth\n  method: post\n  operationId: getAuthUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proxy/tools/toolkit/{toolkit}\n  method: get\n  operationId: getToolkitDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proxy/tools/toolkit/{toolkit}/search\n  method: get\n  operationId: searchToolkitTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proxy/tools/execute\n  method: post\n  operationId: executeTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /proxy/tools/proxy\n  method: post\n  operationId: proxyRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy/tools/upload\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/use-cases\n  method: get\n  operationId: listUseCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/use-cases/{slug}\n\
  \  method: get\n  operationId: getUseCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/help\n  method: get\n  operationId: listHelpArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/help/{slug}\n  method: get\n  operationId: getHelpArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/demo-requests\n  method: post\n  operationId: createDemoRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/demo-requests\n  method: patch\n  operationId: updateDemoRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kylon-io/agentic-access/kylon-io-agentic-access.yml
summary_line: 15 operations · 5 acting
tags:
- Artificial Intelligence
- Automation
- Collaboration
- Productivity
- Software-as-a-Service
---
