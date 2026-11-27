---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 17
api_specs:
- filename: mindmeister-com-files-api-openapi.yml
  format: yaml
  label: MindMeister Files API
  slug: mindmeister-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-files-api-openapi.yml
- filename: mindmeister-com-map-images-api-openapi.yml
  format: yaml
  label: MindMeister Map Images API
  slug: mindmeister-com-map-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-map-images-api-openapi.yml
- filename: mindmeister-com-maps-api-openapi.yml
  format: yaml
  label: MindMeister Maps API
  slug: mindmeister-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-maps-api-openapi.yml
- filename: mindmeister-com-user-preferences-api-openapi.yml
  format: yaml
  label: MindMeister User Preferences API
  slug: mindmeister-com-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-user-preferences-api-openapi.yml
- filename: mindmeister-com-users-api-openapi.yml
  format: yaml
  label: MindMeister Users API
  slug: mindmeister-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-users-api-openapi.yml
consequence_counts:
  read: 17
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MindMeister Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'MindMeister exposes 19 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MindMeister
provider_slug: mindmeister-com
slug: mindmeister-com-agentic-access
source_filename: mindmeister-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mindmeister-com-api-settings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 17\n    acting: 2\n  by_consequence:\n    read: 17\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /files/{id}/attachment\n  method: get\n  operationId: files-attachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{id}/image\n  method: get\n  operationId: files-image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /files/{id}/theme_background\n  method: get\n  operationId: files-theme-background\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map_images/{id}.{image_format}\n  method: get\n  operationId: map_images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}\n  method: get\n  operationId: maps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}.docx\n  method: get\n  operationId: maps-as-docxc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}.pdf\n  method: get\n  operationId: maps-as-pdf\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}.pptx\n  method: get\n  operationId: maps-as-pptx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}.rtf\n  method: get\n  operationId: maps-as-rtf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}.{file_format}\n  method: get\n  operationId: maps-as-file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}.{image_format}\n  method: get\n  operationId: maps-as-image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{id}/presentation.zip\n\
  \  method: get\n  operationId: maps-presentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{map_id/rights/{id}\n  method: get\n  operationId: mapsmap_idrightsid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /maps/{map_id}/rights\n  method: get\n  operationId: mapsidrights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_preferences\n  method: get\n  operationId: user_preferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_preferences\n  method: post\n  operationId: user_preferences-1\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user_preferences/{name}\n  method: get\n  operationId: user_preferencesname\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_preferences/{name}\n  method: put\n  operationId: user_preferencesname-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  operationId: users-me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mindmeister-com/agentic-access/mindmeister-com-agentic-access.yml
summary_line: 19 operations · 2 acting
tags:
- Mind Mapping
- Collaboration
- Productivity
- Artificial Intelligence
- Education
- Enterprise
---
