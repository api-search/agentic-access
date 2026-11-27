---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: hostilo-app-files-api-openapi.yml
  format: yaml
  label: Hostilo Files API
  slug: hostilo-app-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostilo-app/openapi/hostilo-app-files-api-openapi.yml
- filename: hostilo-app-sites-api-openapi.yml
  format: yaml
  label: Hostilo Sites API
  slug: hostilo-app-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostilo-app/openapi/hostilo-app-sites-api-openapi.yml
- filename: hostilo-app-statistics-api-openapi.yml
  format: yaml
  label: Hostilo Statistics API
  slug: hostilo-app-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostilo-app/openapi/hostilo-app-statistics-api-openapi.yml
- filename: hostilo-app-templates-api-openapi.yml
  format: yaml
  label: Hostilo Templates API
  slug: hostilo-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostilo-app/openapi/hostilo-app-templates-api-openapi.yml
- filename: hostilo-app-versions-api-openapi.yml
  format: yaml
  label: Hostilo Versions API
  slug: hostilo-app-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostilo-app/openapi/hostilo-app-versions-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hostilo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Hostilo exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hostilo
provider_slug: hostilo-app
slug: hostilo-app-agentic-access
source_filename: hostilo-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hostilo-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /list_sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_site\n  method: get\n  operationId: getSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create_site\n  method: post\n  operationId: createSite\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /update_site\n  method: post\n  operationId: updateSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /publish_files\n  method: post\n  operationId: publishFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import_zip\n  method: post\n\
  \  operationId: importZip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list_templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list_versions\n  method: get\n  operationId: listVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /restore_version\n  method: post\n  operationId: restoreVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get_ai_traffic\n  method: get\n  operationId: getAiTraffic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /site_stats\n  method: get\n  operationId: getSiteStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hostilo-app/agentic-access/hostilo-app-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Company
- Hosting
- Artificial Intelligence
- Free
- Static
---
