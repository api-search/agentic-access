---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 12
api_specs:
- filename: hemrock-com-access-api-openapi.yml
  format: yaml
  label: Hemrock Access API
  slug: hemrock-com-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-access-api-openapi.yml
- filename: hemrock-com-cap-table-api-openapi.yml
  format: yaml
  label: Hemrock Cap Table API
  slug: hemrock-com-cap-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-cap-table-api-openapi.yml
- filename: hemrock-com-compute-api-openapi.yml
  format: yaml
  label: Hemrock Compute API
  slug: hemrock-com-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-compute-api-openapi.yml
- filename: hemrock-com-ecommerce-forecasting-api-openapi.yml
  format: yaml
  label: Hemrock Ecommerce Forecasting API
  slug: hemrock-com-ecommerce-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-ecommerce-forecasting-api-openapi.yml
- filename: hemrock-com-exit-waterfall-api-openapi.yml
  format: yaml
  label: Hemrock Exit Waterfall API
  slug: hemrock-com-exit-waterfall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-exit-waterfall-api-openapi.yml
- filename: hemrock-com-fund-economics-api-openapi.yml
  format: yaml
  label: Hemrock Fund Economics API
  slug: hemrock-com-fund-economics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-fund-economics-api-openapi.yml
- filename: hemrock-com-models-api-openapi.yml
  format: yaml
  label: Hemrock Models API
  slug: hemrock-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-models-api-openapi.yml
- filename: hemrock-com-results-api-openapi.yml
  format: yaml
  label: Hemrock Results API
  slug: hemrock-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-results-api-openapi.yml
- filename: hemrock-com-saas-forecasting-api-openapi.yml
  format: yaml
  label: Hemrock Saas Forecasting API
  slug: hemrock-com-saas-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-saas-forecasting-api-openapi.yml
- filename: hemrock-com-unit-economics-api-openapi.yml
  format: yaml
  label: Hemrock Unit Economics API
  slug: hemrock-com-unit-economics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-unit-economics-api-openapi.yml
- filename: hemrock-com-usage-api-openapi.yml
  format: yaml
  label: Hemrock Usage API
  slug: hemrock-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemrock-com/openapi/hemrock-com-usage-api-openapi.yml
consequence_counts:
  read: 12
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hemrock Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Hemrock exposes 32 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hemrock
provider_slug: hemrock-com
slug: hemrock-com-agentic-access
source_filename: hemrock-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hemrock-com-openapi.json, openapi/hemrock_com_openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 20\n    connected: 12\n  by_consequence:\n    write: 20\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /unit-economics/compute\n  method: post\n  operationId: computeUnitEconomics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas-forecasting/compute\n  method: post\n  operationId: computeSaasForecasting\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ecommerce-forecasting/compute\n  method: post\n  operationId: computeEcommerceForecasting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cap-table/to-waterfall\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compute/batch\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /results/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{kind}/{id}\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{kind}/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{kind}/{id}/run\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cap-table/compute\n  method: post\n  operationId: computeCapTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /exit-waterfall/compute\n  method: post\n  operationId: computeExitWaterfall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fund-economics/compute\n  method: post\n  operationId: computeFundEconomics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access\n  method: get\n  operationId: getAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unit-economics/compute\n  method: post\n  operationId: computeUnitEconomics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas-forecasting/compute\n  method: post\n  operationId: computeSaasForecasting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ecommerce-forecasting/compute\n  method: post\n  operationId: computeEcommerceForecasting\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cap-table/to-waterfall\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compute/batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /results/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{kind}/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{kind}/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{kind}/{id}/run\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cap-table/compute\n  method: post\n  operationId: computeCapTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exit-waterfall/compute\n  method: post\n  operationId: computeExitWaterfall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fund-economics/compute\n\
  \  method: post\n  operationId: computeFundEconomics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access\n  method: get\n  operationId: getAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hemrock-com/agentic-access/hemrock-com-agentic-access.yml
summary_line: 32 operations · 20 acting
tags:
- Finance
- Open Source
- Artificial Intelligence
- Modeling
- Community
- Company
---
