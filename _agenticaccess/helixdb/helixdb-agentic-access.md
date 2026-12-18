---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 12
api_specs:
- filename: helixdb-cypher-api-openapi.yml
  format: yaml
  label: HelixDB Cypher API
  slug: helixdb-cypher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-cypher-api-openapi.yml
- filename: helixdb-health-api-openapi.yml
  format: yaml
  label: HelixDB Health API
  slug: helixdb-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-health-api-openapi.yml
- filename: helixdb-ontologies-api-openapi.yml
  format: yaml
  label: HelixDB Ontologies API
  slug: helixdb-ontologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-ontologies-api-openapi.yml
- filename: helixdb-queries-api-openapi.yml
  format: yaml
  label: HelixDB Queries API
  slug: helixdb-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-queries-api-openapi.yml
- filename: helixdb-sources-api-openapi.yml
  format: yaml
  label: HelixDB Sources API
  slug: helixdb-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sources-api-openapi.yml
- filename: helixdb-sql-api-openapi.yml
  format: yaml
  label: HelixDB SQL API
  slug: helixdb-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sql-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HelixDB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sources/{sourceId}/pieces
operation_count: 20
overview: 'HelixDB exposes 20 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HelixDB
provider_slug: helixdb
slug: helixdb-agentic-access
source_filename: helixdb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/helixdb-foundry-openapi.yml, openapi/helixdb-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 12\n    acting: 8\n  by_consequence:\n    read: 12\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ontologies\n  method: get\n  operationId: listFoundryOntologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.ask\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}\n  method: get\n  operationId: getFoundryOntology\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - foundry.ask\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}/schema\n  method: get\n  operationId: getFoundrySchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}/reads\n  method: post\n  operationId: readFoundryGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - foundry.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ontologies/{ontologyId}/loads/{loadId}\n  method: get\n  operationId: getFoundryLoad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  scope:\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}/documents\n  method: get\n  operationId: listFoundryDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}/documents/{documentId}\n  method: get\n  operationId: getFoundryDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}/ask\n  method: post\n  operationId: askFoundry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - foundry.ask\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/ontologies/{ontologyId}/questions\n  method: get\n  operationId: listFoundryQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.ask\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ontologies/{ontologyId}/questions/{questionId}\n  method: get\n  operationId: getFoundryQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.ask\n    - foundry.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: listFoundrySources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - foundry.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{sourceId}/pieces\n  method: post\n  operationId: sendFoundryPieces\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - foundry.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/query\n  method: post\n  operationId: executeQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: getReadiness\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/diagnostics\n  method: get\n  operationId: getDiagnostics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/cypher\n  method: post\n  operationId: executeCypher\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cypher/explain\n  method: post\n  operationId: explainCypher\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/sql\n  method: post\n  operationId: executeSql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sql/explain\n  method: post\n  operationId: explainSql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/helixdb/agentic-access/helixdb-agentic-access.yml
summary_line: 20 operations · 8 acting
tags:
- Company
- Database
- Graph Database
- Vector Database
- AI Memory
- Business Intelligence
- Open Source
- AI Agents
---
