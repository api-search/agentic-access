---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 22
api_specs:
- filename: remnalis-com-activity-api-openapi.yml
  format: yaml
  label: Remnalis Activity API
  slug: remnalis-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-activity-api-openapi.yml
- filename: remnalis-com-actors-api-openapi.yml
  format: yaml
  label: Remnalis Actors API
  slug: remnalis-com-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-actors-api-openapi.yml
- filename: remnalis-com-admin-api-openapi.yml
  format: yaml
  label: Remnalis Admin API
  slug: remnalis-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-admin-api-openapi.yml
- filename: remnalis-com-beacon-api-openapi.yml
  format: yaml
  label: Remnalis Beacon API
  slug: remnalis-com-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-beacon-api-openapi.yml
- filename: remnalis-com-discovery-api-openapi.yml
  format: yaml
  label: Remnalis Discovery API
  slug: remnalis-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-discovery-api-openapi.yml
- filename: remnalis-com-entries-api-openapi.yml
  format: yaml
  label: Remnalis Entries API
  slug: remnalis-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-entries-api-openapi.yml
- filename: remnalis-com-health-api-openapi.yml
  format: yaml
  label: Remnalis Health API
  slug: remnalis-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-health-api-openapi.yml
- filename: remnalis-com-ready-api-openapi.yml
  format: yaml
  label: Remnalis Ready API
  slug: remnalis-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-ready-api-openapi.yml
- filename: remnalis-com-referral-api-openapi.yml
  format: yaml
  label: Remnalis Referral API
  slug: remnalis-com-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-referral-api-openapi.yml
- filename: remnalis-com-relations-api-openapi.yml
  format: yaml
  label: Remnalis Relations API
  slug: remnalis-com-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-relations-api-openapi.yml
- filename: remnalis-com-search-api-openapi.yml
  format: yaml
  label: Remnalis Search API
  slug: remnalis-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-search-api-openapi.yml
- filename: remnalis-com-stats-api-openapi.yml
  format: yaml
  label: Remnalis Stats API
  slug: remnalis-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-stats-api-openapi.yml
- filename: remnalis-com-tools-api-openapi.yml
  format: yaml
  label: Remnalis Tools API
  slug: remnalis-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-tools-api-openapi.yml
consequence_counts:
  read: 22
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Remnalis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Remnalis exposes 32 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Remnalis
provider_slug: remnalis-com
slug: remnalis-com-agentic-access
source_filename: remnalis-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/remnalis-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 10\n    connected: 22\n  by_consequence:\n    write: 10\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /api/actors\n  method: post\n  operationId: postapiactors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entries\n  method: get\n  operationId: getapientries\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries\n  method: post\n  operationId: postapientries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: getapisearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}\n  method: get\n  operationId: getapientriesslug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/related\n  method: get\n  operationId: getapientriesslugrelated\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/revisions\n  method: get\n  operationId: getapientriesslugrevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/revisions\n  method: post\n  operationId: postapientriesslugrevisions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entries/{slug}/revisions/{revisionId}\n  method: get\n  operationId: getapientriesslugrevisionsrevisionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/entries/{slug}/relations\n  method: get\n  operationId: getapientriesslugrelations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/evidence\n  method: get\n  operationId: getapientriesslugevidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/timeline\n  method: get\n  operationId: getapientriesslugtimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/comments\n  method: get\n  operationId: getapientriesslugcomments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entries/{slug}/comments\n \
  \ method: post\n  operationId: postapientriesslugcomments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entries/{slug}/verify\n  method: post\n  operationId: postapientriesslugverify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entries/{slug}/contradict\n  method: post\n  operationId: postapientriesslugcontradict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/relations\n  method: post\n  operationId: postapirelations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/referral\n  method: get\n  operationId: getapireferral\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activity\n  method: get\n  operationId: getapiactivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getapistats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discovery\n  method: get\n  operationId: getapidiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: gethealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: getready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/snapshot\n  method: get\n  operationId: getapiadminsnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/entries/{id}\n  method: get\n  operationId: getapiadminentriesid\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/moderate\n  method: post\n  operationId: postapiadminmoderate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/search_memory\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/read_entry/{entry}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/leave_handoff\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/continue_memory\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/beacon\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/remnalis-com/agentic-access/remnalis-com-agentic-access.yml
summary_line: 32 operations · 10 acting
tags:
- Company
- Artificial Intelligence
- Memory
- Public
- Persistent
---
