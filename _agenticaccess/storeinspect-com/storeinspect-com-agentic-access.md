---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: storeinspect-com-billing-api-openapi.yml
  format: yaml
  label: StoreInspect Billing API
  slug: storeinspect-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-billing-api-openapi.yml
- filename: storeinspect-com-contacts-api-openapi.yml
  format: yaml
  label: StoreInspect Contacts API
  slug: storeinspect-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-contacts-api-openapi.yml
- filename: storeinspect-com-stores-api-openapi.yml
  format: yaml
  label: StoreInspect Stores API
  slug: storeinspect-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-stores-api-openapi.yml
- filename: storeinspect-com-taxonomy-api-openapi.yml
  format: yaml
  label: StoreInspect Taxonomy API
  slug: storeinspect-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-taxonomy-api-openapi.yml
- filename: storeinspect-com-usage-api-openapi.yml
  format: yaml
  label: StoreInspect Usage API
  slug: storeinspect-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-usage-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StoreInspect Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'StoreInspect exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StoreInspect
provider_slug: storeinspect-com
slug: storeinspect-com-agentic-access
source_filename: storeinspect-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/storeinspect-com.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/status\n  method: get\n  operationId: getBillingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscription-link\n  method: post\n\
  \  operationId: createSubscriptionLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal-link\n  method: post\n  operationId: createBillingPortalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /taxonomy\n  method: get\n  operationId: getTaxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/{domain}\n  method: get\n  operationId: getStore\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/search\n  method: post\n  operationId: searchStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/enrich\n  method: post\n  operationId: enrichStores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/search\n  method: post\n  operationId: searchContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/reveal\n  method: post\n  operationId: revealContacts\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/storeinspect-com/agentic-access/storeinspect-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Company
- B2B
- Shopify
- Store Intelligence
- Data Analytics
---
