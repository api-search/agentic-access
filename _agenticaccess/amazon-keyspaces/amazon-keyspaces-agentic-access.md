---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 8
api_specs:
- filename: amazon-keyspaces-keyspaces-api-openapi.yml
  format: yaml
  label: Amazon Keyspaces API
  slug: amazon-keyspaces-keyspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-keyspaces/openapi/amazon-keyspaces-keyspaces-api-openapi.yml
- filename: amazon-keyspaces-tables-api-openapi.yml
  format: yaml
  label: Amazon Keyspaces Tables API
  slug: amazon-keyspaces-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-keyspaces/openapi/amazon-keyspaces-tables-api-openapi.yml
- filename: amazon-keyspaces-operations-api-openapi.yml
  format: yaml
  label: Amazon Keyspaces Keyspaces Operations API
  slug: amazon-keyspaces-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-keyspaces/openapi/amazon-keyspaces-operations-api-openapi.yml
- filename: amazon-keyspaces-type-api-openapi.yml
  format: yaml
  label: Amazon Keyspaces Keyspaces Type API
  slug: amazon-keyspaces-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-keyspaces/openapi/amazon-keyspaces-type-api-openapi.yml
consequence_counts:
  read: 8
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Keyspaces Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Amazon Keyspaces exposes 19 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Keyspaces
provider_slug: amazon-keyspaces
slug: amazon-keyspaces-agentic-access
source_filename: amazon-keyspaces-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-keyspaces-keyspaces-api-openapi.yml, openapi/amazon-keyspaces-operations-api-openapi.yml,\n  openapi/amazon-keyspaces-tables-api-openapi.yml, openapi/amazon-keyspaces-type-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 11\n    connected: 8\n  by_consequence:\n    write: 11\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /#CreateKeyspace\n  method: post\n  operationId: CreateKeyspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteKeyspace\n  method: post\n  operationId: DeleteKeyspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetKeyspace\n  method: post\n  operationId: GetKeyspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListKeyspaces\n  method: post\n  operationId: ListKeyspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateKeyspace\n  method: post\n  operationId: UpdateKeyspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetTableAutoScalingSettings\n  method: post\n  operationId: GetTableAutoScalingSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateTable\n  method: post\n  operationId: CreateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTable\n  method: post\n  operationId: DeleteTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /#GetTable\n  method: post\n  operationId: GetTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTables\n  method: post\n  operationId: ListTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RestoreTable\n  method: post\n  operationId: RestoreTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateTable\n  method: post\n  operationId: UpdateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateType\n  method: post\n  operationId: CreateType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteType\n  method: post\n  operationId: DeleteType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetType\n  method: post\n  operationId: GetType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /#ListTypes\n  method: post\n  operationId: ListTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-keyspaces/agentic-access/amazon-keyspaces-agentic-access.yml
summary_line: 19 operations · 11 acting
tags:
- Amazon Web Services
- Cassandra
- Database
- Managed Database
- NoSQL
- Wide Column
---
