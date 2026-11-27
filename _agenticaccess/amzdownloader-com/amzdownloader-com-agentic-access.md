---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: amzdownloader-com-account-api-openapi.yml
  format: yaml
  label: AMZ Downloader Account API
  slug: amzdownloader-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzdownloader-com/openapi/amzdownloader-com-account-api-openapi.yml
- filename: amzdownloader-com-discovery-api-openapi.yml
  format: yaml
  label: AMZ Downloader Discovery API
  slug: amzdownloader-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzdownloader-com/openapi/amzdownloader-com-discovery-api-openapi.yml
- filename: amzdownloader-com-extraction-api-openapi.yml
  format: yaml
  label: AMZ Downloader Extraction API
  slug: amzdownloader-com-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzdownloader-com/openapi/amzdownloader-com-extraction-api-openapi.yml
- filename: amzdownloader-com-media-api-openapi.yml
  format: yaml
  label: AMZ Downloader Media API
  slug: amzdownloader-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzdownloader-com/openapi/amzdownloader-com-media-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AMZ Downloader Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'AMZ Downloader exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AMZ Downloader
provider_slug: amzdownloader-com
slug: amzdownloader-com-agentic-access
source_filename: amzdownloader-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amzdownloader-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId:\
  \ getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrapes\n  method: post\n  operationId: createScrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrapes/{jobId}\n  method: get\n  operationId: getScrape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrapes/{jobId}/result\n  method: get\n  operationId: getScrapeResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{asin}/media\n  method: get\n  operationId:\
  \ getProductMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/convert\n  method: post\n  operationId: convertVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amzdownloader-com/agentic-access/amzdownloader-com-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Company
- Media
- Amazon
- Downloader
---
