---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 8
api_specs:
- filename: context7-add-api-openapi.yml
  format: yaml
  label: Context7 Add API
  slug: context7-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-add-api-openapi.yml
- filename: context7-context-api-openapi.yml
  format: yaml
  label: Context7 Context API
  slug: context7-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-context-api-openapi.yml
- filename: context7-libs-api-openapi.yml
  format: yaml
  label: Context7 Libs API
  slug: context7-libs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-libs-api-openapi.yml
- filename: context7-policies-api-openapi.yml
  format: yaml
  label: Context7 Policies API
  slug: context7-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-policies-api-openapi.yml
- filename: context7-refresh-api-openapi.yml
  format: yaml
  label: Context7 Refresh API
  slug: context7-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-refresh-api-openapi.yml
- filename: context7-add-library-api-openapi.yml
  format: yaml
  label: Context7 Add Library API
  slug: context7-add-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-add-library-api-openapi.yml
- filename: context7-ask-api-openapi.yml
  format: yaml
  label: Context7 Ask API
  slug: context7-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-ask-api-openapi.yml
- filename: context7-metrics-api-openapi.yml
  format: yaml
  label: Context7 Metrics API
  slug: context7-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-metrics-api-openapi.yml
- filename: context7-search-api-openapi.yml
  format: yaml
  label: Context7 Search API
  slug: context7-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-search-api-openapi.yml
- filename: context7-usage-api-openapi.yml
  format: yaml
  label: Context7 Usage API
  slug: context7-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Context7 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Context7 exposes 29 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Context7
provider_slug: context7
slug: context7-agentic-access
source_filename: context7-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/context7-add-api-openapi.yml, openapi/context7-add-library-api-openapi.yml,\n  openapi/context7-ask-api-openapi.yml, openapi/context7-context-api-openapi.yml, openapi/context7-libs-api-openapi.yml,\n  openapi/context7-metrics-api-openapi.yml, openapi/context7-policies-api-openapi.yml, openapi/context7-refresh-api-openapi.yml,\n  openapi/context7-search-api-openapi.yml, openapi/context7-usage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 21\n    connected: 8\n  by_consequence:\n    write: 21\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/add/repo/{provider}\n  method: post\n  operationId: addRepo\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/openapi\n  method: post\n  operationId: addOpenApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/openapi-upload\n  method: post\n  operationId: uploadOpenApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/llmstxt\n  method: post\n \
  \ operationId: addLlmsTxt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/website\n  method: post\n  operationId: addWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/confluence\n  method: post\n  operationId: addConfluence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/add/repo/github\n  method: post\n  operationId: addGitHubRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/repo/gitlab\n  method: post\n  operationId: addGitLabRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/repo/bitbucket\n  method: post\n  operationId: addBitbucketRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/repo/git\n  method: post\n  operationId: addGitRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/openapi\n  method: post\n  operationId: addOpenApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/openapi-upload\n  method: post\n  operationId: addOpenApiUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/pdf-upload\n  method: post\n  operationId: addPdfUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/file-upload\n  method: post\n  operationId: addFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/docx-upload\n  method: post\n  operationId: addDocxUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/llmstxt\n  method: post\n  operationId: addLlmsTxt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/website\n  method: post\n  operationId: addWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/confluence\n  method: post\n  operationId: addConfluence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/add/notion\n  method: post\n  operationId: addNotion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ask\n  method: get\n  operationId: askSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/context\n  method: get\n  operationId: getContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/libs/search\n  method: get\n\
  \  operationId: searchLibraries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/libs/metrics\n  method: get\n  operationId: getLibraryMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/policies\n  method: get\n  operationId: getPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/policies\n  method: patch\n  operationId: updatePolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/refresh\n  method: post\n  operationId:\
  \ refreshLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/libs/search\n  method: get\n  operationId: searchLibraries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search\n  method: get\n  operationId: searchDocumentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/context7/agentic-access/context7-agentic-access.yml
summary_line: 29 operations · 21 acting
tags:
- Artificial Intelligence
- Context
- Documentation
- LLM
- MCP
---
