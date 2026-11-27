---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 12
api_specs:
- filename: curecancerwithai-com-blog-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Blog API
  slug: curecancerwithai-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-blog-api-openapi.yml
- filename: curecancerwithai-com-clinical-trials-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Clinical Trials API
  slug: curecancerwithai-com-clinical-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-clinical-trials-api-openapi.yml
- filename: curecancerwithai-com-fda-approvals-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI FDA Approvals API
  slug: curecancerwithai-com-fda-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-fda-approvals-api-openapi.yml
- filename: curecancerwithai-com-inference-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Inference API
  slug: curecancerwithai-com-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-inference-api-openapi.yml
- filename: curecancerwithai-com-mammal-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI MAMMAL API
  slug: curecancerwithai-com-mammal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-mammal-api-openapi.yml
- filename: curecancerwithai-com-meta-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Meta API
  slug: curecancerwithai-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-meta-api-openapi.yml
- filename: curecancerwithai-com-news-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI News API
  slug: curecancerwithai-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-news-api-openapi.yml
- filename: curecancerwithai-com-pharma-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Pharma API
  slug: curecancerwithai-com-pharma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-pharma-api-openapi.yml
- filename: curecancerwithai-com-research-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Research API
  slug: curecancerwithai-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-research-api-openapi.yml
- filename: curecancerwithai-com-search-api-openapi.yml
  format: yaml
  label: Cure Cancer With AI Search API
  slug: curecancerwithai-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curecancerwithai-com/openapi/curecancerwithai-com-search-api-openapi.yml
consequence_counts:
  read: 12
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cure Cancer With AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Cure Cancer With AI exposes 18 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cure Cancer With AI
provider_slug: curecancerwithai-com
slug: curecancerwithai-com-agentic-access
source_filename: curecancerwithai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/curecancerwithai-com-blog-api-openapi.yml, openapi/curecancerwithai-com-clinical-trials-api-openapi.yml,\n  openapi/curecancerwithai-com-fda-approvals-api-openapi.yml, openapi/curecancerwithai-com-inference-api-openapi.yml,\n  openapi/curecancerwithai-com-mammal-api-openapi.yml, openapi/curecancerwithai-com-meta-api-openapi.yml,\n  openapi/curecancerwithai-com-news-api-openapi.yml, openapi/curecancerwithai-com-pharma-api-openapi.yml,\n  openapi/curecancerwithai-com-research-api-openapi.yml, openapi/curecancerwithai-com-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 12\n    acting: 6\n  by_consequence:\n    read: 12\n   \
  \ write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/blog\n  method: get\n  operationId: listBlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blog/{slug}\n  method: get\n  operationId: getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clinical-trials\n  method: get\n  operationId: listClinicalTrials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clinical-trials/{nctId}\n  method: get\n  operationId: getClinicalTrial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fda-approvals\n  method: get\n  operationId:\
  \ listFdaApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ppi\n  method: post\n  operationId: ppi_ppi_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dti\n  method: post\n  operationId: dti_dti_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clintox_tox\n  method: post\n  operationId: clintox_tox_clintox_tox_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mammal/ppi\n  method: post\n  operationId: predictPpi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mammal/dti\n  method: post\n  operationId: predictDti\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mammal/clintox\n  method: post\n  operationId: predictClintox\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/news\n  method: get\n  operationId: listNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pharma/search\n  method: post\n  operationId: searchCompounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pharma/characteristics\n  method: get\n  operationId: listCompoundCharacteristics\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research\n  method: get\n  operationId: listResearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/{idOrPubmedId}\n  method: get\n  operationId: getResearchPaper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: massSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/curecancerwithai-com/agentic-access/curecancerwithai-com-agentic-access.yml
summary_line: 18 operations · 6 acting
tags:
- Company
- Cancer
- Oncology
- Healthcare
- Clinical Trials
- Biomedical AI
- Medical Research
- MCP
---
