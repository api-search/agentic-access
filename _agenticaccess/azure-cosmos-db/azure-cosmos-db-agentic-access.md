---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: azure-cosmos-db-datatransfer-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Data Transfer API
  slug: azure-cosmos-db-datatransfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-datatransfer-api-openapi.yml
- filename: azure-cosmos-db-fleets-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Fleets API
  slug: azure-cosmos-db-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-fleets-api-openapi.yml
- filename: azure-cosmos-db-graphapicompute-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Graph API Compute API
  slug: azure-cosmos-db-graphapicompute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-graphapicompute-api-openapi.yml
- filename: azure-cosmos-db-materializedviewsbuilder-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Materialized Views Builder API
  slug: azure-cosmos-db-materializedviewsbuilder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-materializedviewsbuilder-api-openapi.yml
- filename: azure-cosmos-db-notebookworkspacesresource-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Notebook Workspaces Resource API
  slug: azure-cosmos-db-notebookworkspacesresource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-notebookworkspacesresource-api-openapi.yml
- filename: azure-cosmos-db-operations-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Operations API
  slug: azure-cosmos-db-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-operations-api-openapi.yml
- filename: azure-cosmos-db-privatelinkresources-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Private Link Resources API
  slug: azure-cosmos-db-privatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-privatelinkresources-api-openapi.yml
- filename: azure-cosmos-db-providers-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Providers API
  slug: azure-cosmos-db-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-providers-api-openapi.yml
- filename: azure-cosmos-db-sqldedicatedgateway-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Sql Dedicated Gateway API
  slug: azure-cosmos-db-sqldedicatedgateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-sqldedicatedgateway-api-openapi.yml
- filename: azure-cosmos-db-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Subscriptions API
  slug: azure-cosmos-db-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-subscriptions-api-openapi.yml
- filename: azure-cosmos-db-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Azure Cosmos DB Private Endpoint Connections API
  slug: azure-cosmos-db-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-cosmos-db/openapi/azure-cosmos-db-private-endpoint-connections-api-openapi.yml
consequence_counts:
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Cosmos DB Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Azure Cosmos DB exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Cosmos DB
provider_slug: azure-cosmos-db
slug: azure-cosmos-db-agentic-access
source_filename: azure-cosmos-db-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/azure-cosmos-db-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 12\n    acting: 9\n  by_consequence:\n    read: 12\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /dbs\n  method: get\n  operationId: listDatabases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs\n  method: post\n  operationId: createDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}\n  method: get\n  operationId: getDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}\n  method: delete\n  operationId: deleteDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/colls\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/colls\n  method: post\n  operationId: createCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/colls/{collId}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/colls/{collId}\n  method: delete\n  operationId: deleteCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/colls/{collId}/docs\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /dbs/{dbId}/colls/{collId}/docs\n  method: post\n  operationId: createOrQueryDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/colls/{collId}/docs/{docId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/colls/{collId}/docs/{docId}\n  method: put\n  operationId: replaceDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /dbs/{dbId}/colls/{collId}/docs/{docId}\n  method: delete\n  operationId: deleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/colls/{collId}/sprocs\n  method: get\n  operationId: listStoredProcedures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/colls/{collId}/sprocs\n  method: post\n  operationId: createStoredProcedure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/colls/{collId}/triggers\n\
  \  method: get\n  operationId: listTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/colls/{collId}/udfs\n  method: get\n  operationId: listUDFs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dbs/{dbId}/users\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbs/{dbId}/users/{userId}/permissions\n\
  \  method: get\n  operationId: listPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/azure-cosmos-db/agentic-access/azure-cosmos-db-agentic-access.yml
summary_line: 21 operations · 9 acting
tags:
- Database
- NoSQL
- Document Database
- Vector Search
- Globally Distributed
- Cloud
- Microsoft Azure
---
