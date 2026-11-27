---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 10
api_specs:
- filename: eclipse-rdf4j-namespaces-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Namespaces API
  slug: eclipse-rdf4j-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-namespaces-api-openapi.yml
- filename: eclipse-rdf4j-protocol-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Protocol API
  slug: eclipse-rdf4j-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-protocol-api-openapi.yml
- filename: eclipse-rdf4j-repositories-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Repositories API
  slug: eclipse-rdf4j-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-repositories-api-openapi.yml
- filename: eclipse-rdf4j-transactions-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Transactions API
  slug: eclipse-rdf4j-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-transactions-api-openapi.yml
- filename: eclipse-rdf4j-graph-store-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Graph Store API
  slug: eclipse-rdf4j-graph-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-graph-store-api-openapi.yml
- filename: eclipse-rdf4j-sparql-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J SPARQL API
  slug: eclipse-rdf4j-sparql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-sparql-api-openapi.yml
consequence_counts:
  read: 10
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Eclipse RDF4J Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Eclipse RDF4J exposes 24 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Eclipse RDF4J
provider_slug: eclipse-rdf4j
slug: eclipse-rdf4j-agentic-access
source_filename: eclipse-rdf4j-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/eclipse-rdf4j-graph-store-api-openapi.yml, openapi/eclipse-rdf4j-namespaces-api-openapi.yml,\n  openapi/eclipse-rdf4j-protocol-api-openapi.yml, openapi/eclipse-rdf4j-repositories-api-openapi.yml,\n  openapi/eclipse-rdf4j-sparql-api-openapi.yml, openapi/eclipse-rdf4j-transactions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 10\n    acting: 14\n  by_consequence:\n    read: 10\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /repositories/{repositoryID}/rdf-graphs/{graph}\n  method: get\n  operationId: getRepositoriesByRepositoryIDRdfGraphsByGraph\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}/rdf-graphs/{graph}\n  method: post\n  operationId: postRepositoriesByRepositoryIDRdfGraphsByGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/rdf-graphs/{graph}\n  method: delete\n  operationId: deleteRepositoriesByRepositoryIDRdfGraphsByGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/rdf-graphs/service\n  method: get\n  operationId: getRepositoriesByRepositoryIDRdfGraphsService\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}/namespaces\n  method: get\n  operationId: getRepositoriesByRepositoryIDNamespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}/namespaces\n  method: delete\n  operationId: deleteRepositoriesByRepositoryIDNamespaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/namespaces/{namespacesPrefix}\n  method: get\n  operationId: getRepositoriesByRepositoryIDNamespacesByNamespacesPrefix\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}/namespaces/{namespacesPrefix}\n  method: put\n  operationId: putRepositoriesByRepositoryIDNamespacesByNamespacesPrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/namespaces/{namespacesPrefix}\n  method: delete\n  operationId: deleteRepositoriesByRepositoryIDNamespacesByNamespacesPrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /protocol\n\
  \  method: get\n  operationId: getProtocol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories\n  method: get\n  operationId: getRepositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}\n  method: delete\n  operationId: deleteRepositoriesByRepositoryID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}\n  method: put\n  operationId: putRepositoriesByRepositoryID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/statements\n  method: get\n  operationId: getRepositoriesByRepositoryIDStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}/statements\n  method: delete\n  operationId: deleteRepositoriesByRepositoryIDStatements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/statements\n  method: put\n  operationId: putRepositoriesByRepositoryIDStatements\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/size\n  method: get\n  operationId: getRepositoriesByRepositoryIDSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}/contexts\n  method: get\n  operationId: getRepositoriesByRepositoryIDContexts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{repositoryID}\n  method: get\n  operationId: getRepositoriesByRepositoryID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /repositories/{repositoryID}\n  method: post\n  operationId: postRepositoriesByRepositoryID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/statements\n  method: post\n  operationId: postRepositoriesByRepositoryIDStatements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/transactions\n  method: post\n  operationId: postRepositoriesByRepositoryIDTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/transactions/{transactionID}\n  method: put\n  operationId: putRepositoriesByRepositoryIDTransactionsByTransactionID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{repositoryID}/transactions/{transactionID}\n  method: delete\n  operationId: deleteRepositoriesByRepositoryIDTransactionsByTransactionID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/eclipse-rdf4j/agentic-access/eclipse-rdf4j-agentic-access.yml
summary_line: 24 operations · 14 acting
tags:
- Eclipse Foundation
- Java
- Linked Data
- Open Source
- RDF
- Semantic Web
- SPARQL
- Triple Store
---
