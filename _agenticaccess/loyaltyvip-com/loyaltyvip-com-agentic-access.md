---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: loyaltyvip-com-account-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Account API
  slug: loyaltyvip-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-account-api-openapi.yml
- filename: loyaltyvip-com-directory-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Directory API
  slug: loyaltyvip-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-directory-api-openapi.yml
- filename: loyaltyvip-com-features-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Features API
  slug: loyaltyvip-com-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-features-api-openapi.yml
- filename: loyaltyvip-com-player-api-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Player API
  slug: loyaltyvip-com-player-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-player-api-api-openapi.yml
consequence_counts:
  read: 8
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LoyaltyVIP Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'LoyaltyVIP exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LoyaltyVIP
provider_slug: loyaltyvip-com
slug: loyaltyvip-com-agentic-access
source_filename: loyaltyvip-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/loyaltyvip-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/casinos\n  method: get\n  operationId: listCasinos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/casinos/{slug}\n  method: get\n  operationId: getCasino\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rewards-programs\n  method: get\n\
  \  operationId: listRewardsPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rewards-programs/{id}\n  method: get\n  operationId: getRewardsProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tiers\n  method: get\n  operationId: listTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trips\n  method: get\n  operationId: listTrips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/player\n  method: post\n  operationId: playerAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/comp/calculate\n  method: post\n  operationId: compCalculate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/comp/predict\n  method: post\n  operationId: compPredict\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tier-match\n  method: post\n  operationId: tierMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rg\n  method: post\n  operationId: responsibleGaming\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hosts/discover\n  method: post\n  operationId:\
  \ discoverHosts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/match-hosts\n  method: post\n  operationId: matchHosts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tax-report\n  method: post\n  operationId: taxReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/loyaltyvip-com/agentic-access/loyaltyvip-com-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Casinos
- Player Intelligence
- Loyalty
- Data Analytics
- Gaming
---
