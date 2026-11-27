---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 12
api_specs:
- filename: glide-apps-stashes-api-openapi.yml
  format: yaml
  label: Glide Stashes API
  slug: glide-apps-stashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-stashes-api-openapi.yml
- filename: glide-apps-tables-api-openapi.yml
  format: yaml
  label: Glide Tables API
  slug: glide-apps-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-tables-api-openapi.yml
- filename: glide-apps-apps-api-openapi.yml
  format: yaml
  label: Glide Apps API
  slug: glide-apps-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-apps-api-openapi.yml
- filename: glide-apps-jobs-api-openapi.yml
  format: yaml
  label: Glide Jobs API
  slug: glide-apps-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-jobs-api-openapi.yml
- filename: glide-apps-me-api-openapi.yml
  format: yaml
  label: Glide Me API
  slug: glide-apps-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-me-api-openapi.yml
consequence_counts:
  read: 12
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Glide Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Glide exposes 27 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Glide
provider_slug: glide-apps
slug: glide-apps-agentic-access
source_filename: glide-apps-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/glide-apps-apps-api-openapi.yml, openapi/glide-apps-jobs-api-openapi.yml, openapi/glide-apps-me-api-openapi.yml,\n  openapi/glide-apps-stashes-api-openapi.yml, openapi/glide-apps-tables-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 12\n    acting: 15\n  by_consequence:\n    read: 12\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /apps\n  method: get\n  operationId: getApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appID}/uploads\n  method: post\n  operationId: POSTAppUploads\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appID}/uploads/{uploadID}/complete\n  method: post\n  operationId: POSTAppUploadComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appID}/tables\n  method: get\n  operationId: GETAppTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appID}/tables/{tableID}\n  method: get\n  operationId: getAppsByAppIDTablesByTableID\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appID}/tables/{tableID}\n  method: delete\n  operationId: DELETEAppTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appID}/tables/{tableID}/schema\n  method: get\n  operationId: getAppsByAppIDTablesByTableIDSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appID}/tables/{tableID}/rows\n  method: get\n  operationId: GETAppTableRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appID}/tables/{tableID}/rows\n\
  \  method: post\n  operationId: POSTAppTableRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appID}/tables/{tableID}/rows\n  method: delete\n  operationId: deleteAppsByAppIDTablesByTableIDRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appID}/tables/{tableID}/rows/{rowID}\n  method: get\n  operationId: GETAppTableRow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appID}/tables/{tableID}/rows/{rowID}\n\
  \  method: patch\n  operationId: patchAppsByAppIDTablesByTableIDRowsByRowID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appID}/tables/{tableID}/rows/{rowID}\n  method: delete\n  operationId: deleteAppsByAppIDTablesByTableIDRowsByRowID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{jobID}\n  method: get\n  operationId: getJobsByJobID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method:\
  \ get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stashes/{stashID}/{serial}\n  method: put\n  operationId: putStashesByStashIDBySerial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stashes/{stashID}\n  method: delete\n  operationId: deleteStashesByStashID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables\n  method: get\n  operationId: getTables\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables\n  method: post\n  operationId: postTables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/import\n  method: post\n  operationId: postTablesImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{tableID}\n  method: put\n  operationId: putTablesByTableID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{tableID}/rows\n  method: head\n  operationId: headTablesByTableIDRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/{tableID}/rows\n  method: get\n  operationId: getTablesByTableIDRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/{tableID}/rows\n  method: post\n  operationId: postTablesByTableIDRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{tableID}/rows/{rowID}\n\
  \  method: get\n  operationId: getTablesByTableIDRowsByRowID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/{tableID}/rows/{rowID}\n  method: patch\n  operationId: patchTablesByTableIDRowsByRowID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{tableID}/rows/{rowID}\n  method: delete\n  operationId: deleteTablesByTableIDRowsByRowID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/glide-apps/agentic-access/glide-apps-agentic-access.yml
summary_line: 27 operations · 15 acting
tags:
- No-Code
- App Builder
- Tables
- Big Tables
- Data
- Artificial Intelligence
---
