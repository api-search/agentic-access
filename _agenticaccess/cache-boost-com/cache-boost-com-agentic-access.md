---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 9
api_specs:
- filename: cache-boost-com-auth-api-openapi.yml
  format: yaml
  label: CacheBoost Auth API
  slug: cache-boost-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-auth-api-openapi.yml
- filename: cache-boost-com-boosts-api-openapi.yml
  format: yaml
  label: CacheBoost Boosts API
  slug: cache-boost-com-boosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-boosts-api-openapi.yml
- filename: cache-boost-com-runs-api-openapi.yml
  format: yaml
  label: CacheBoost Runs API
  slug: cache-boost-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-runs-api-openapi.yml
- filename: cache-boost-com-sitemaps-api-openapi.yml
  format: yaml
  label: CacheBoost Sitemaps API
  slug: cache-boost-com-sitemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-sitemaps-api-openapi.yml
- filename: cache-boost-com-sites-api-openapi.yml
  format: yaml
  label: CacheBoost Sites API
  slug: cache-boost-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-sites-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CacheBoost Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sites/{id}/validate
operation_count: 19
overview: 'CacheBoost exposes 19 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CacheBoost
provider_slug: cache-boost-com
slug: cache-boost-com-agentic-access
source_filename: cache-boost-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cache-boost-com-auth-api-openapi.yml, openapi/cache-boost-com-boosts-api-openapi.yml,\n  openapi/cache-boost-com-runs-api-openapi.yml, openapi/cache-boost-com-sitemaps-api-openapi.yml,\n  openapi/cache-boost-com-sites-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 9\n    acting: 10\n  by_consequence:\n    read: 9\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /boosts\n  method: get\n  operationId:\
  \ listBoosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - boosts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /boosts\n  method: post\n  operationId: createBoost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - boosts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /boosts/{id}\n  method: get\n  operationId: getBoost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - boosts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /boosts/{id}\n  method: put\n  operationId: updateBoost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - boosts:write\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /boosts/{id}\n  method: delete\n  operationId: deleteBoost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - boosts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /boosts/{id}/run\n  method: post\n  operationId: runBoost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - boosts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{id}/sitemaps\n  method: get\n  operationId: listSitemaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{id}/sitemaps\n  method: post\n  operationId: createSitemap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /sitemaps/{id}\n  method: delete\n  operationId: deleteSitemap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites\n  method: post\n  operationId: createSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /sites/{id}\n  method: get\n  operationId: getSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{id}\n  method: delete\n  operationId: deleteSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{id}/warm\n  method: post\n  operationId: warmSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - boosts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{id}/warm-runs\n\
  \  method: get\n  operationId: listWarmRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - boosts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{id}/validate\n  method: post\n  operationId: validateSite\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cache-boost-com/agentic-access/cache-boost-com-agentic-access.yml
summary_line: 19 operations · 10 acting
tags:
- Cache
- Performance
- SEO
- WordPress
- CDN
---
