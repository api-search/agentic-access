---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 14
api_specs:
- filename: stackscan-com-openapi.yml
  format: yaml
  label: StackScan API
  slug: stackscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscan-com/openapi/stackscan-com-openapi.yml
consequence_counts:
  read: 14
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StackScan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'StackScan exposes 20 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StackScan
provider_slug: stackscan-com
slug: stackscan-com-agentic-access
source_filename: stackscan-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/stackscan-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 14\n    acting: 6\n  by_consequence:\n    read: 14\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tech-lookup/credits\n  method: get\n  operationId: v1.tech-lookup.credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: v1.me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/domains/lookup\n\
  \  method: get\n  operationId: v1.tech-lookup.domains.lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/technologies/lookup\n  method: get\n  operationId: v1.tech-lookup.technologies.lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/domains/batch\n  method: post\n  operationId: v1.tech-lookup.domains.batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tech-lookup/lists\n  method: post\n  operationId: v1.tech-lookup.lists.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tech-lookup/lists\n  method: get\n  operationId: v1.tech-lookup.lists.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/lists/{id}\n  method: get\n  operationId: v1.tech-lookup.lists.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/lists/{id}/download\n  method: get\n  operationId: v1.tech-lookup.lists.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/companies/lookup\n  method: get\n  operationId:\
  \ v1.tech-lookup.companies.lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-lookup/companies/batch\n  method: post\n  operationId: v1.tech-lookup.companies.batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/history/domain\n  method: get\n  operationId: v1.tech-lookup.history.domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/technology\n  method: get\n  operationId: v1.tech-lookup.history.technology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/history/domains/batch\n  method: post\n  operationId: v1.tech-lookup.history.domains.batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ecommerce/lists/count\n  method: post\n  operationId: v1.tech-lookup.ecommerce.lists.count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ecommerce/lists/products\n  method: post\n  operationId: v1.tech-lookup.ecommerce.lists.products\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /v1/ecommerce/lists/stores\n  method: post\n  operationId: v1.tech-lookup.ecommerce.lists.stores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ecommerce/lists\n  method: get\n  operationId: v1.tech-lookup.ecommerce.lists.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ecommerce/lists/{id}\n  method: get\n  operationId: v1.tech-lookup.ecommerce.lists.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ecommerce/lists/{id}/download\n  method: get\n  operationId:\
  \ v1.tech-lookup.ecommerce.lists.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stackscan-com/agentic-access/stackscan-com-agentic-access.yml
summary_line: 20 operations · 6 acting
tags:
- Company
- Technographics
- Lead Generation
- Data Enrichment
- E-Commerce
- Sales Intelligence
---
