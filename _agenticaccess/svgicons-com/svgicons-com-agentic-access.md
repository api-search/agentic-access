---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: svgicons-com-auth-api-openapi.yml
  format: yaml
  label: SVG Icons Auth API
  slug: svgicons-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-auth-api-openapi.yml
- filename: svgicons-com-exports-api-openapi.yml
  format: yaml
  label: SVG Icons Exports API
  slug: svgicons-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-exports-api-openapi.yml
- filename: svgicons-com-icon-collections-api-openapi.yml
  format: yaml
  label: SVG Icons Icon Collections API
  slug: svgicons-com-icon-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-icon-collections-api-openapi.yml
- filename: svgicons-com-icons-api-openapi.yml
  format: yaml
  label: SVG Icons Icons API
  slug: svgicons-com-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-icons-api-openapi.yml
- filename: svgicons-com-search-api-openapi.yml
  format: yaml
  label: SVG Icons Search API
  slug: svgicons-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-search-api-openapi.yml
consequence_counts:
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SVG Icons Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'SVG Icons exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SVG Icons
provider_slug: svgicons-com
slug: svgicons-com-agentic-access
source_filename: svgicons-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/svgicons-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 9\n    acting: 8\n  by_consequence:\n    read: 9\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/pro/scopes\n  method: get\n  operationId: listProApiScopes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/me\n  method: get\n  operationId: getProApiMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/search\n  method: get\n\
  \  operationId: searchProIcons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/icons/{icon}\n  method: get\n  operationId: getProIcon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/icons/{icon}/svg\n  method: get\n  operationId: getProIconSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/icons/{icon}/png-export\n  method: post\n  operationId: exportProIconPng\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits\n\
  \  method: get\n  operationId: listProProjectKits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/project-kits\n  method: post\n  operationId: createProProjectKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}\n  method: get\n  operationId: getProProjectKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/project-kits/{projectKit}\n  method: patch\n  operationId: updateProProjectKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}\n  method: delete\n  operationId: deleteProProjectKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}/icons\n  method: post\n  operationId: addProProjectKitIcon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}/icons/bulk\n  method: post\n  operationId:\
  \ bulkAddProProjectKitIcons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}/icons/{icon}\n  method: delete\n  operationId: removeProProjectKitIcon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}/exports\n  method: post\n  operationId: createProProjectKitExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pro/project-kits/{projectKit}/exports/{export}\n  method: get\n  operationId: getProProjectKitExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pro/project-kits/{projectKit}/exports/{export}/download\n  method: get\n  operationId: downloadProProjectKitExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/svgicons-com/agentic-access/svgicons-com-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Company
- Icons
- SVG
- Open Source
---
