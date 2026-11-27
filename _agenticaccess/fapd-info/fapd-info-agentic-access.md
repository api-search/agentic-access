---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: fapd-info-day-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Day API
  slug: fapd-info-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-day-api-openapi.yml
- filename: fapd-info-digests-json-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Digests.json API
  slug: fapd-info-digests-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-digests-json-api-openapi.yml
- filename: fapd-info-feed-xml-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Feed.xml API
  slug: fapd-info-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-feed-xml-api-openapi.yml
- filename: fapd-info-free-agentic-publication-digester-static-read-api-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Free Agentic Publication Digester — Static Read API
  slug: fapd-info-free-agentic-publication-digester-static-read-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-free-agentic-publication-digester-static-read-api-api-openapi.yml
- filename: fapd-info-llms-txt-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Llms.txt API
  slug: fapd-info-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-llms-txt-api-openapi.yml
- filename: fapd-info-sources-json-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Sources.json API
  slug: fapd-info-sources-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-sources-json-api-openapi.yml
- filename: fapd-info-today-json-api-openapi.yml
  format: yaml
  label: Free Agentic Publication Digester Today.json API
  slug: fapd-info-today-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fapd-info/openapi/fapd-info-today-json-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Free Agentic Publication Digester Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Free Agentic Publication Digester exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Free Agentic Publication Digester
provider_slug: fapd-info
slug: fapd-info-agentic-access
source_filename: fapd-info-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fapd-info-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /day/{date}.json\n  method: get\n  operationId: getDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /digests.json\n  method: get\n  operationId: listDigests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources.json\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /today.json\n  method: get\n  operationId: getToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{date}.md\n  method: get\n  operationId: getDigestMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fapd-info/agentic-access/fapd-info-agentic-access.yml
summary_line: 7 operations
tags:
- Government
- Data
- Daily Digest
- Open Data
---
