---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: giornatamondiale-it-calendar-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Calendar API
  slug: giornatamondiale-it-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-calendar-api-openapi.yml
- filename: giornatamondiale-it-dati-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Dati API
  slug: giornatamondiale-it-dati-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-dati-api-openapi.yml
- filename: giornatamondiale-it-feed-xml-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Feed.xml API
  slug: giornatamondiale-it-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-feed-xml-api-openapi.yml
- filename: giornatamondiale-it-llms-full-txt-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Llms Full.txt API
  slug: giornatamondiale-it-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-llms-full-txt-api-openapi.yml
- filename: giornatamondiale-it-llms-txt-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Llms.txt API
  slug: giornatamondiale-it-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-llms-txt-api-openapi.yml
- filename: giornatamondiale-it-sitemap-md-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Sitemap.md API
  slug: giornatamondiale-it-sitemap-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-sitemap-md-api-openapi.yml
- filename: giornatamondiale-it-sitemap-xml-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Sitemap.xml API
  slug: giornatamondiale-it-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-sitemap-xml-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Giornata Mondiale Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Giornata Mondiale exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Giornata Mondiale
provider_slug: giornatamondiale-it
slug: giornatamondiale-it-agentic-access
source_filename: giornatamondiale-it-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/giornatamondiale-it-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getLlmsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsCorpus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getXmlSitemap\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.md\n  method: get\n  operationId: getMarkdownSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getRssFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dati/giornate-mondiali.json\n  method: get\n  operationId: getWorldDaysDatasetJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dati/giornate-mondiali.csv\n  method: get\n  operationId: getWorldDaysDatasetCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /dati/osservatorio-giornate-mondiali.json\n  method: get\n  operationId: getWorldDaysObservatory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dati/osservatorio-giornate-mondiali.csv\n  method: get\n  operationId: getWorldDaysObservatoryCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dati/calendario-editoriale-90-giorni.csv\n  method: get\n  operationId: getWorldDaysEditorialCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendar/feed.ics\n  method: get\n  operationId: getWorldDaysCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/giornatamondiale-it/agentic-access/giornatamondiale-it-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Education
- Culture
- Calendar
- International
---
