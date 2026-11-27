---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: feedmyagent-com-briefs-api-openapi.yml
  format: yaml
  label: FeedMyAgent Briefs API
  slug: feedmyagent-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-briefs-api-openapi.yml
- filename: feedmyagent-com-feed-xml-api-openapi.yml
  format: yaml
  label: FeedMyAgent Feed.xml API
  slug: feedmyagent-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-feed-xml-api-openapi.yml
- filename: feedmyagent-com-items-api-openapi.yml
  format: yaml
  label: FeedMyAgent Items API
  slug: feedmyagent-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-items-api-openapi.yml
- filename: feedmyagent-com-keys-api-openapi.yml
  format: yaml
  label: FeedMyAgent Keys API
  slug: feedmyagent-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-keys-api-openapi.yml
- filename: feedmyagent-com-products-api-openapi.yml
  format: yaml
  label: FeedMyAgent Products API
  slug: feedmyagent-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-products-api-openapi.yml
- filename: feedmyagent-com-stats-api-openapi.yml
  format: yaml
  label: FeedMyAgent Stats API
  slug: feedmyagent-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-stats-api-openapi.yml
- filename: feedmyagent-com-tags-api-openapi.yml
  format: yaml
  label: FeedMyAgent Tags API
  slug: feedmyagent-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-tags-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FeedMyAgent Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'FeedMyAgent exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FeedMyAgent
provider_slug: feedmyagent-com
slug: feedmyagent-com-agentic-access
source_filename: feedmyagent-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/feedmyagent-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /items\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /items/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/top\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{id}/vote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /tags\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /briefs/security-weekly/latest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/feedmyagent-com/agentic-access/feedmyagent-com-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Artificial Intelligence
- Technology
- News
- Security
- Compliance
- Data Feed
---
