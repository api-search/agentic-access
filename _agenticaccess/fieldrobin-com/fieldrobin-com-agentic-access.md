---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 17
api_specs:
- filename: fieldrobin-com-agent-commerce-api-openapi.yml
  format: yaml
  label: FieldRobin Agent Commerce API
  slug: fieldrobin-com-agent-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldrobin-com/openapi/fieldrobin-com-agent-commerce-api-openapi.yml
- filename: fieldrobin-com-public-api-openapi.yml
  format: yaml
  label: FieldRobin Public API
  slug: fieldrobin-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldrobin-com/openapi/fieldrobin-com-public-api-openapi.yml
consequence_counts:
  physical: 2
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FieldRobin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent/a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent/ucp/checkout
operation_count: 19
overview: 'FieldRobin exposes 19 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FieldRobin
provider_slug: fieldrobin-com
slug: fieldrobin-com-agentic-access
source_filename: fieldrobin-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fieldrobin-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 17\n    acting: 2\n  by_consequence:\n    read: 17\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/posts\n  method: get\n  operationId: listPublicBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/posts/categories\n\
  \  method: get\n  operationId: listPublicBlogCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/sitemap\n  method: get\n  operationId: listPublicBlogSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/posts/{slug}\n  method: get\n  operationId: showPublicBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/media/{publicId}\n  method: get\n  operationId: showPublicBlogMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/government-opportunities/public\n  method: get\n  operationId: listPublicGovernmentOpportunities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/government-opportunities/public/filter-options\n  method: get\n  operationId: listPublicGovernmentOpportunityFilterOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/public\n  method: get\n  operationId: listPublicDirectoryListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/public/filter-options\n  method: get\n  operationId: listPublicDirectoryFilterOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/public/{slug}\n  method: get\n  operationId: getPublicDirectoryListing\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/government-opportunities/public/sitemap\n  method: get\n  operationId: listPublicGovernmentOpportunitySitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/government-opportunities/public/{identifier}\n  method: get\n  operationId: showPublicGovernmentOpportunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent\n  method: get\n  operationId: getAgentCommerceDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/paid-reference\n  method: get\n  operationId: getPaidAgentReference\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/a2a\n  method: get\n  operationId: getAgentCommerceCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/a2a\n  method: post\n  operationId: sendAgentCommerceMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/ucp\n  method: get\n  operationId: getUcpAgentService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/ucp/checkout\n  method:\
  \ post\n  operationId: createUcpAgentCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fieldrobin-com/agentic-access/fieldrobin-com-agentic-access.yml
summary_line: 19 operations · 2 acting
tags:
- Field Service Management
- Artificial Intelligence
- Automation
- Scheduling
- Invoicing
---
