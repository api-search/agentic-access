---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: university-of-florida-analytics-api-openapi.yml
  format: yaml
  label: University of Florida Analytics API
  slug: university-of-florida-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-analytics-api-openapi.yml
- filename: university-of-florida-discovery-api-openapi.yml
  format: yaml
  label: University of Florida Discovery API
  slug: university-of-florida-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-discovery-api-openapi.yml
- filename: university-of-florida-filters-api-openapi.yml
  format: yaml
  label: University of Florida Filters API
  slug: university-of-florida-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-filters-api-openapi.yml
- filename: university-of-florida-harvest-api-openapi.yml
  format: yaml
  label: University of Florida Harvest API
  slug: university-of-florida-harvest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-harvest-api-openapi.yml
- filename: university-of-florida-item-api-openapi.yml
  format: yaml
  label: University of Florida Item API
  slug: university-of-florida-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-item-api-openapi.yml
- filename: university-of-florida-schedule-api-openapi.yml
  format: yaml
  label: University of Florida Schedule API
  slug: university-of-florida-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-schedule-api-openapi.yml
- filename: university-of-florida-search-api-openapi.yml
  format: yaml
  label: University of Florida Search API
  slug: university-of-florida-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-search-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: University of Florida Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'University of Florida exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Florida
provider_slug: university-of-florida
slug: university-of-florida-agentic-access
source_filename: university-of-florida-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/university-of-florida-analytics-api-openapi.yml, openapi/university-of-florida-discovery-api-openapi.yml,\n  openapi/university-of-florida-filters-api-openapi.yml, openapi/university-of-florida-harvest-api-openapi.yml,\n  openapi/university-of-florida-item-api-openapi.yml, openapi/university-of-florida-schedule-api-openapi.yml,\n  openapi/university-of-florida-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getRootIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /types\n  method: get\n  operationId: listTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publishers\n  method: get\n  operationId: listPublishers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recent_additions\n  method: get\n  operationId: getRecentAdditions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fdnl_titles_list\n  method: get\n  operationId: listFdnlTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filters\n  method: get\n  operationId: getFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai\n  method: get\n  operationId: oaiPmh\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai_by_title\n  method: get\n  operationId: oaiPmhByTitle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rss\n  method: get\n  operationId: listRssFeeds\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rss_ufdc\n  method: get\n  operationId: getUfdcRss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rss_dloc\n  method: get\n  operationId: getDlocRss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rss_fdnl\n  method: get\n  operationId: getFdnlRss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /serialhierarchy\n  method: get\n  operationId: getSerialHierarchy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /all_vids_in_bibid\n\
  \  method: get\n  operationId: listVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{bibid}/{vid}/citation\n  method: get\n  operationId: getCitation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{bibid}/{vid}/downloads\n  method: get\n  operationId: getDownloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedule\n  method: get\n  operationId: searchSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exactsearch\n  method: get\n  operationId: exactSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /pagetext\n  method: get\n  operationId: searchPageText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mapsearch\n  method: get\n  operationId: mapSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /serialtitles\n  method: get\n  operationId: searchSerialTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/university-of-florida/agentic-access/university-of-florida-agentic-access.yml
summary_line: 23 operations
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Florida
- Association of American Universities
- Course Catalog
- Digital Collections
- Library
- Research Data
- Identity Federation
- OAI-PMH
- Research Computing
---
