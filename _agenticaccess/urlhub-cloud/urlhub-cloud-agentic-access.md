---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: urlhub-cloud-c-api-openapi.yml
  format: yaml
  label: urlhub C API
  slug: urlhub-cloud-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlhub-cloud/openapi/urlhub-cloud-c-api-openapi.yml
- filename: urlhub-cloud-collections-api-openapi.yml
  format: yaml
  label: urlhub Collections API
  slug: urlhub-cloud-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlhub-cloud/openapi/urlhub-cloud-collections-api-openapi.yml
- filename: urlhub-cloud-l-api-openapi.yml
  format: yaml
  label: urlhub L API
  slug: urlhub-cloud-l-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlhub-cloud/openapi/urlhub-cloud-l-api-openapi.yml
- filename: urlhub-cloud-qr-api-openapi.yml
  format: yaml
  label: urlhub Qr API
  slug: urlhub-cloud-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlhub-cloud/openapi/urlhub-cloud-qr-api-openapi.yml
- filename: urlhub-cloud-s-api-openapi.yml
  format: yaml
  label: urlhub S API
  slug: urlhub-cloud-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlhub-cloud/openapi/urlhub-cloud-s-api-openapi.yml
- filename: urlhub-cloud-urlhub-api-openapi.yml
  format: yaml
  label: urlhub Urlhub API
  slug: urlhub-cloud-urlhub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlhub-cloud/openapi/urlhub-cloud-urlhub-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: urlhub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'urlhub exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: urlhub
provider_slug: urlhub-cloud
slug: urlhub-cloud-agentic-access
source_filename: urlhub-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/urlhub-cloud-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: readLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{id}\n  method: get\n  operationId: readShortLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l/{id}\n  method: get\n  operationId: readPublishedSet\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{id}/qr.{format}\n  method: get\n  operationId: qrOfShortLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l/{id}/qr.{format}\n  method: get\n  operationId: qrOfPublishedSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qr\n  method: get\n  operationId: makeQrCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /s/{lang}/{id}\n  method: get\n  operationId: readFeaturedSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/collections\n  method: post\n  operationId: makeShortLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/urlhub-cloud/agentic-access/urlhub-cloud-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Software-as-a-Service
- Link-in-bio
- QR Codes
- Multi-language
- Marketing
---
