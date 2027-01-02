---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 17
api_specs:
- filename: saaskly-com-articles-api-openapi.yml
  format: yaml
  label: Saaskly Articles API
  slug: saaskly-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-articles-api-openapi.yml
- filename: saaskly-com-categories-api-openapi.yml
  format: yaml
  label: Saaskly Categories API
  slug: saaskly-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-categories-api-openapi.yml
- filename: saaskly-com-discovery-api-openapi.yml
  format: yaml
  label: Saaskly Discovery API
  slug: saaskly-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-discovery-api-openapi.yml
- filename: saaskly-com-markdown-mirrors-api-openapi.yml
  format: yaml
  label: Saaskly Markdown mirrors API
  slug: saaskly-com-markdown-mirrors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-markdown-mirrors-api-openapi.yml
- filename: saaskly-com-pages-api-openapi.yml
  format: yaml
  label: Saaskly Pages API
  slug: saaskly-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-pages-api-openapi.yml
- filename: saaskly-com-providers-api-openapi.yml
  format: yaml
  label: Saaskly Providers API
  slug: saaskly-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-providers-api-openapi.yml
- filename: saaskly-com-readiness-api-openapi.yml
  format: yaml
  label: Saaskly Readiness API
  slug: saaskly-com-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-readiness-api-openapi.yml
- filename: saaskly-com-vendor-portal-api-openapi.yml
  format: yaml
  label: Saaskly Vendor portal API
  slug: saaskly-com-vendor-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saaskly-com/openapi/saaskly-com-vendor-portal-api-openapi.yml
consequence_counts:
  read: 17
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Saaskly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Saaskly exposes 21 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Saaskly
provider_slug: saaskly-com
slug: saaskly-com-agentic-access
source_filename: saaskly-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/saaskly-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 4\n    connected: 17\n  by_consequence:\n    write: 4\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/readiness\n  method: post\n  operationId: startReadinessScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/readiness/{domain}\n  method: get\n  operationId: getReadinessScan\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/{id}\n  method: get\n  operationId: getProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/batch\n  method: post\n  operationId: batchGetProviders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/providers/batch\n  method: get\n  operationId: batchGetProvidersQuery\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vendors/register\n  method: post\n  operationId: registerVendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/categories\n  method: get\n  operationId: listCategorys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories/{id}\n  method: get\n  operationId: getCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{id}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pages\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pages/{id}\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index.md\n  method:\
  \ get\n  operationId: getHomeMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /category/{category}.md\n  method: get\n  operationId: getCategoryMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /category/{category}/{slug}.md\n  method: get\n  operationId: getProviderMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{section}/{slug}.md\n  method: get\n  operationId: getArticleMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{page}.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: healthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/saaskly-com/agentic-access/saaskly-com-agentic-access.yml
summary_line: 21 operations · 4 acting
tags:
- Software-as-a-Service
- Business Software
- Rankings
- Reviews
- Artificial Intelligence
---
