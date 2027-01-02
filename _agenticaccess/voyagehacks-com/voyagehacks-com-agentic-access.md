---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: voyagehacks-com-a2a-api-openapi.yml
  format: yaml
  label: VoyageHacks A2a API
  slug: voyagehacks-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-a2a-api-openapi.yml
- filename: voyagehacks-com-destinations-json-api-openapi.yml
  format: yaml
  label: VoyageHacks Destinations.json API
  slug: voyagehacks-com-destinations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-destinations-json-api-openapi.yml
- filename: voyagehacks-com-gear-json-api-openapi.yml
  format: yaml
  label: VoyageHacks Gear.json API
  slug: voyagehacks-com-gear-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-gear-json-api-openapi.yml
- filename: voyagehacks-com-index-json-api-openapi.yml
  format: yaml
  label: VoyageHacks Index.json API
  slug: voyagehacks-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-index-json-api-openapi.yml
- filename: voyagehacks-com-index-xml-api-openapi.yml
  format: yaml
  label: VoyageHacks Index.xml API
  slug: voyagehacks-com-index-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-index-xml-api-openapi.yml
- filename: voyagehacks-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: VoyageHacks Llms Full.txt API
  slug: voyagehacks-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-llms-full-txt-api-openapi.yml
- filename: voyagehacks-com-llms-txt-api-openapi.yml
  format: yaml
  label: VoyageHacks Llms.txt API
  slug: voyagehacks-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-llms-txt-api-openapi.yml
- filename: voyagehacks-com-mcp-api-openapi.yml
  format: yaml
  label: VoyageHacks MCP API
  slug: voyagehacks-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-mcp-api-openapi.yml
- filename: voyagehacks-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: VoyageHacks Sitemap.xml API
  slug: voyagehacks-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-sitemap-xml-api-openapi.yml
- filename: voyagehacks-com-voyagehacks-read-only-content-api-api-openapi.yml
  format: yaml
  label: VoyageHacks VoyageHacks Read Only Content API
  slug: voyagehacks-com-voyagehacks-read-only-content-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-voyagehacks-read-only-content-api-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VoyageHacks Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
operation_count: 11
overview: 'VoyageHacks exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VoyageHacks
provider_slug: voyagehacks-com
slug: voyagehacks-com-agentic-access
source_filename: voyagehacks-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/voyagehacks-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getSiteGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/llms-full.txt\n  method: get\n  operationId: getGuideDigest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n\
  \  method: get\n  operationId: getSitemapIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/sitemap.xml\n  method: get\n  operationId: getLanguageSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/index.xml\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/gear.json\n  method: get\n  operationId: getGearCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/destinations.json\n  method: get\n  operationId: getDestinationIndex\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/index.json\n  method: get\n  operationId: getSearchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/{path}/\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/voyagehacks-com/agentic-access/voyagehacks-com-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Travel
- Deals
- Flights
- Hotels
- Car Rentals
---
