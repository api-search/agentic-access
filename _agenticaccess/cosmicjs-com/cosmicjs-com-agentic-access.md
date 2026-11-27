---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 11
api_specs:
- filename: cosmicjs-com-blocks-api-openapi.yml
  format: yaml
  label: Cosmic Blocks API
  slug: cosmicjs-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-blocks-api-openapi.yml
- filename: cosmicjs-com-media-api-openapi.yml
  format: yaml
  label: Cosmic Media API
  slug: cosmicjs-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-media-api-openapi.yml
- filename: cosmicjs-com-object-revisions-api-openapi.yml
  format: yaml
  label: Cosmic Object revisions API
  slug: cosmicjs-com-object-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-object-revisions-api-openapi.yml
- filename: cosmicjs-com-object-types-api-openapi.yml
  format: yaml
  label: Cosmic Object types API
  slug: cosmicjs-com-object-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-object-types-api-openapi.yml
- filename: cosmicjs-com-objects-api-openapi.yml
  format: yaml
  label: Cosmic Objects API
  slug: cosmicjs-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-objects-api-openapi.yml
- filename: cosmicjs-com-status-api-openapi.yml
  format: yaml
  label: Cosmic Status API
  slug: cosmicjs-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-status-api-openapi.yml
consequence_counts:
  read: 11
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cosmic Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Cosmic exposes 21 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cosmic
provider_slug: cosmicjs-com
slug: cosmicjs-com-agentic-access
source_filename: cosmicjs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/cosmicjs-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 11\n    acting: 10\n  by_consequence:\n    read: 11\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/object-types\n  method:\
  \ get\n  operationId: listObjectTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/object-types\n  method: post\n  operationId: createObjectType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/object-types/{type_slug}\n  method: get\n  operationId: getObjectType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/object-types/{type_slug}\n  method: patch\n  operationId: updateObjectType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/object-types/{type_slug}\n  method: delete\n  operationId: deleteObjectType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/blocks\n  method: get\n  operationId: listBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/objects\n  method: get\n  operationId: listObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/objects\n\
  \  method: post\n  operationId: createObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/objects/batch\n  method: post\n  operationId: batchObjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/objects/{object_id}\n  method: get\n  operationId: getObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/objects/{object_id}\n  method: patch\n  operationId: updateObject\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/objects/{object_id}\n  method: delete\n  operationId: deleteObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/objects/{object_id}/revisions\n  method: get\n  operationId: listObjectRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/objects/{object_id}/revisions\n  method: post\n  operationId: createObjectRevision\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/objects/{object_id}/revisions/{revision_id}\n  method: get\n  operationId: getObjectRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/media\n  method: get\n  operationId: listMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/media/{media_id}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{slug}/media/{media_id}\n\
  \  method: patch\n  operationId: updateMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{slug}/media/{media_id}\n  method: delete\n  operationId: deleteMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cosmicjs-com/agentic-access/cosmicjs-com-agentic-access.yml
summary_line: 21 operations · 10 acting
tags:
- Company
- Headless CMS
- Content Management
- content-api
- AI Agents
- MCP
- Webhook
- JAMstack
---
