---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: thommidhi-com-briefs-api-openapi.yml
  format: yaml
  label: Thommidhi Briefs API
  slug: thommidhi-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-briefs-api-openapi.yml
- filename: thommidhi-com-deals-api-openapi.yml
  format: yaml
  label: Thommidhi Deals API
  slug: thommidhi-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-deals-api-openapi.yml
- filename: thommidhi-com-offers-api-openapi.yml
  format: yaml
  label: Thommidhi Offers API
  slug: thommidhi-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-offers-api-openapi.yml
- filename: thommidhi-com-plans-api-openapi.yml
  format: yaml
  label: Thommidhi Plans API
  slug: thommidhi-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-plans-api-openapi.yml
- filename: thommidhi-com-profile-api-openapi.yml
  format: yaml
  label: Thommidhi Profile API
  slug: thommidhi-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-profile-api-openapi.yml
- filename: thommidhi-com-terms-api-openapi.yml
  format: yaml
  label: Thommidhi Terms API
  slug: thommidhi-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-terms-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Thommidhi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Thommidhi exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Thommidhi
provider_slug: thommidhi-com
slug: thommidhi-com-agentic-access
source_filename: thommidhi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thommidhi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /profile\n  method: get\n  operationId: get_my_creator_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: get_my_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - terms:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /offers/check\n  method: post\n  operationId: check_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - terms:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deals\n  method: get\n  operationId: list_my_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - deals:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals\n  method: post\n  operationId: save_deal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deals:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /briefs\n  method: get\n  operationId: list_paid_briefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - briefs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: post\n  operationId: save_work_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deals:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/thommidhi-com/agentic-access/thommidhi-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Creator Marketing
- Influencer Discovery
- Indian Languages
- Brand Engagement
- Free for Brands
---
