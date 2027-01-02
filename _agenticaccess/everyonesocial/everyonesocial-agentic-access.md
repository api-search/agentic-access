---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: everyonesocial-endpoints-content-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Content API
  slug: everyonesocial-endpoints-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-content-api-openapi.yml
- filename: everyonesocial-endpoints-disclosure-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Disclosure API
  slug: everyonesocial-endpoints-disclosure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-disclosure-api-openapi.yml
- filename: everyonesocial-endpoints-group-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Group API
  slug: everyonesocial-endpoints-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-group-api-openapi.yml
- filename: everyonesocial-endpoints-sharestat-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - ShareStat API
  slug: everyonesocial-endpoints-sharestat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-sharestat-api-openapi.yml
- filename: everyonesocial-publish-content-process-api-openapi.yml
  format: yaml
  label: EveryoneSocial Publish Content Process API
  slug: everyonesocial-publish-content-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-publish-content-process-api-openapi.yml
consequence_counts:
  read: 8
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EveryoneSocial Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'EveryoneSocial exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EveryoneSocial
provider_slug: everyonesocial
slug: everyonesocial-agentic-access
source_filename: everyonesocial-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: generated\nsource: openapi/everyonesocial-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 8\n    acting: 7\n  by_consequence:\n    read: 8\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /disclosure\n  method: get\n  operationId: getDisclosureList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disclosure/{disclosure_id}\n  method: get\n  operationId: getDisclosure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/{content_id}\n\
  \  method: get\n  operationId: getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group\n  method: get\n  operationId: getGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group/{group_id}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group/{group_id}/content\n  method: post\n  operationId: postGroupContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group/{group_id}/content\n\
  \  method: get\n  operationId: getGroupContentList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group/{group_id}/content/{content_id}\n  method: get\n  operationId: getGroupContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group/{group_id}/content/{content_id}\n  method: delete\n  operationId: deleteGroupContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group/{group_id}/content/{content_id}\n  method: patch\n  operationId: patchGroupContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group/{group_id}/content/{content_id}/image\n  method: post\n  operationId: postGroupContentImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group/{group_id}/content/{content_id}/video\n  method: post\n  operationId: postGroupContentVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group/{group_id}/content/{content_id}/repost\n\
  \  method: post\n  operationId: repostGroupContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group/{group_id}/content/{content_id}/publish\n  method: post\n  operationId: publishGroupContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /share/stat\n  method: get\n  operationId: getShareStat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/everyonesocial/agentic-access/everyonesocial-agentic-access.yml
summary_line: 15 operations · 7 acting
tags:
- Company
- Employee Advocacy
- Marketing
- Software-as-a-Service
- Enterprise
---
