---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: crawlwise-site-audits-api-openapi.yml
  format: yaml
  label: Crawlwise Audits API
  slug: crawlwise-site-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-audits-api-openapi.yml
- filename: crawlwise-site-crawls-api-openapi.yml
  format: yaml
  label: Crawlwise Crawls API
  slug: crawlwise-site-crawls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-crawls-api-openapi.yml
- filename: crawlwise-site-credits-api-openapi.yml
  format: yaml
  label: Crawlwise Credits API
  slug: crawlwise-site-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-credits-api-openapi.yml
- filename: crawlwise-site-estimate-api-openapi.yml
  format: yaml
  label: Crawlwise Estimate API
  slug: crawlwise-site-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-estimate-api-openapi.yml
- filename: crawlwise-site-openapi-json-api-openapi.yml
  format: yaml
  label: Crawlwise Openapi.json API
  slug: crawlwise-site-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-openapi-json-api-openapi.yml
- filename: crawlwise-site-sites-api-openapi.yml
  format: yaml
  label: Crawlwise Sites API
  slug: crawlwise-site-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-sites-api-openapi.yml
- filename: crawlwise-site-tools-api-openapi.yml
  format: yaml
  label: Crawlwise Tools API
  slug: crawlwise-site-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Crawlwise Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/estimate
operation_count: 17
overview: 'Crawlwise exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crawlwise
provider_slug: crawlwise-site
slug: crawlwise-site-agentic-access
source_filename: crawlwise-site-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/crawlwise-site-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 8\n    connected: 9\n  by_consequence:\n    write: 7\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/audits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audits\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawls\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawls/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawls/{id}/pages\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawls/{id}/links\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/ai-crawlers\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/schema-validate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/vitals\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crawlwise-site/agentic-access/crawlwise-site-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Company
- SEO
- SEO Audit
- AI Crawlers
- Web Crawling
- Site Monitoring
- MCP
- Developer Tools
---
