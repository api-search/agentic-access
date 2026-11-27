---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: meddra-dataimpact-api-openapi.yml
  format: yaml
  label: Meddra Data Impact API
  slug: meddra-dataimpact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-dataimpact-api-openapi.yml
- filename: meddra-details-api-openapi.yml
  format: yaml
  label: Meddra Details API
  slug: meddra-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-details-api-openapi.yml
- filename: meddra-download-api-openapi.yml
  format: yaml
  label: Meddra Download API
  slug: meddra-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-download-api-openapi.yml
- filename: meddra-export-api-openapi.yml
  format: yaml
  label: Meddra Export API
  slug: meddra-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-export-api-openapi.yml
- filename: meddra-gettop-api-openapi.yml
  format: yaml
  label: Meddra Get Top API
  slug: meddra-gettop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-gettop-api-openapi.yml
- filename: meddra-hierarchy-api-openapi.yml
  format: yaml
  label: Meddra Hierarchy API
  slug: meddra-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-hierarchy-api-openapi.yml
- filename: meddra-history-api-openapi.yml
  format: yaml
  label: Meddra History API
  slug: meddra-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-history-api-openapi.yml
- filename: meddra-language-api-openapi.yml
  format: yaml
  label: Meddra Language API
  slug: meddra-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-language-api-openapi.yml
- filename: meddra-release-api-openapi.yml
  format: yaml
  label: Meddra Release API
  slug: meddra-release-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-release-api-openapi.yml
- filename: meddra-search-api-openapi.yml
  format: yaml
  label: Meddra Search API
  slug: meddra-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-search-api-openapi.yml
- filename: meddra-smq-api-openapi.yml
  format: yaml
  label: Meddra SMQ API
  slug: meddra-smq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-smq-api-openapi.yml
- filename: meddra-status-api-openapi.yml
  format: yaml
  label: Meddra Status API
  slug: meddra-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-status-api-openapi.yml
- filename: meddra-svalidation-api-openapi.yml
  format: yaml
  label: Meddra S Validation API
  slug: meddra-svalidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-svalidation-api-openapi.yml
- filename: meddra-type-api-openapi.yml
  format: yaml
  label: Meddra Type API
  slug: meddra-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-type-api-openapi.yml
- filename: meddra-versionr-api-openapi.yml
  format: yaml
  label: Meddra Version R API
  slug: meddra-versionr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-versionr-api-openapi.yml
consequence_counts:
  read: 6
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Meddra Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Meddra exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Meddra
provider_slug: meddra
slug: meddra-agentic-access
source_filename: meddra-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/meddra-dataimpact-api-openapi.yml, openapi/meddra-details-api-openapi.yml, openapi/meddra-download-api-openapi.yml,\n  openapi/meddra-export-api-openapi.yml, openapi/meddra-gettop-api-openapi.yml, openapi/meddra-hierarchy-api-openapi.yml,\n  openapi/meddra-history-api-openapi.yml, openapi/meddra-language-api-openapi.yml, openapi/meddra-release-api-openapi.yml,\n  openapi/meddra-search-api-openapi.yml, openapi/meddra-smq-api-openapi.yml, openapi/meddra-status-api-openapi.yml,\n  openapi/meddra-svalidation-api-openapi.yml, openapi/meddra-type-api-openapi.yml, openapi/meddra-versionr-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 10\n\
  \    connected: 6\n  by_consequence:\n    write: 10\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/di\n  method: post\n  operationId: postApiDi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/detail\n  method: post\n  operationId: postApiDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/downld/{lang}/{ver}/{file}/{format}\n  method: get\n  operationId: getApiDownldByLangByVerByFileByFormat\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - meddraapi\n- path: /api/export\n  method: post\n  operationId: postApiExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/gt\n  method: post\n  operationId: postApiGt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/hier\n  method: post\n  operationId: postApiHier\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/hist/{code}/{htype}/{lang}/{rsview}\n  method: get\n  operationId: getApiHistByCodeByHtypeByLangByRsview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - meddraapi\n- path: /api/hist/{term}/{lang}/{rsview}\n  method: get\n  operationId: getApiHistByTermByLangByRsview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - meddraapi\n- path: /api/lang/{langt}\n  method: get\n  operationId: getApiLangByLangt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - meddraapi\n- path: /api/rel\n  method: get\n  operationId: getApiRel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - meddraapi\n- path: /api/search\n  method: post\n  operationId: postApiSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/smqa\n  method: post\n  operationId: postApiSmqa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n    scope:\n    - meddraapi\n- path: /api/status\n  method: get\n  operationId: getApiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - meddraapi\n- path: /api/sv\n  method: post\n  operationId: postApiSv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n- path: /api/type\n  method: post\n  operationId: postApiType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n \
  \   - meddraapi\n- path: /api/vr\n  method: post\n  operationId: postApiVr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - meddraapi\n"
source_yaml_url: https://artifacts.apis.io/meddra/agentic-access/meddra-agentic-access.yml
summary_line: 16 operations · 10 acting
tags:
- Medical Terminology
- Pharmacovigilance
- Drug Safety
- Adverse Events
- Regulatory
- Clinical Trials
- Healthcare
- Life Sciences
- Standards
- Ontology
---
