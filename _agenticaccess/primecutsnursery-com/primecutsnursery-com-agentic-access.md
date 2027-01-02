---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: primecutsnursery-com-articles-api-openapi.yml
  format: yaml
  label: Prime Cuts Nursery Articles API
  slug: primecutsnursery-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primecutsnursery-com/openapi/primecutsnursery-com-articles-api-openapi.yml
- filename: primecutsnursery-com-breeders-api-openapi.yml
  format: yaml
  label: Prime Cuts Nursery Breeders API
  slug: primecutsnursery-com-breeders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primecutsnursery-com/openapi/primecutsnursery-com-breeders-api-openapi.yml
- filename: primecutsnursery-com-business-api-openapi.yml
  format: yaml
  label: Prime Cuts Nursery Business API
  slug: primecutsnursery-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primecutsnursery-com/openapi/primecutsnursery-com-business-api-openapi.yml
- filename: primecutsnursery-com-inventory-api-openapi.yml
  format: yaml
  label: Prime Cuts Nursery Inventory API
  slug: primecutsnursery-com-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primecutsnursery-com/openapi/primecutsnursery-com-inventory-api-openapi.yml
- filename: primecutsnursery-com-search-api-openapi.yml
  format: yaml
  label: Prime Cuts Nursery Search API
  slug: primecutsnursery-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primecutsnursery-com/openapi/primecutsnursery-com-search-api-openapi.yml
- filename: primecutsnursery-com-strains-api-openapi.yml
  format: yaml
  label: Prime Cuts Nursery Strains API
  slug: primecutsnursery-com-strains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primecutsnursery-com/openapi/primecutsnursery-com-strains-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prime Cuts Nursery Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Prime Cuts Nursery exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prime Cuts Nursery
provider_slug: primecutsnursery-com
slug: primecutsnursery-com-agentic-access
source_filename: primecutsnursery-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/primecutsnursery-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /business\n  method: get\n  operationId: getBusiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /testing\n  method: get\n  operationId: getTesting\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations\n  method: get\n  operationId: getLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /delivery-quote\n  method: get\n  operationId: getDeliveryQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /strains\n  method: get\n  operationId: listStrains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /strains/{slug}\n  method: get\n  operationId: getStrain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /breeders\n  method:\
  \ get\n  operationId: listBreeders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /breeders/{slug}\n  method: get\n  operationId: getBreeder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /inventory\n  method: get\n  operationId: getInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/teens\n  method: get\n  operationId: getTeenInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/{strain}\n  method: get\n  operationId: getStrainAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availability\n  method: get\n  operationId: listAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/primecutsnursery-com/agentic-access/primecutsnursery-com-agentic-access.yml
summary_line: 16 operations
tags:
- Cannabis
- Nursery
- Clones
- California
- Agriculture
- Company
---
