---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 7
api_specs:
- filename: amazon-aurora-dsql-clusters-api-openapi.yml
  format: yaml
  label: Amazon Aurora DSQL Clusters API
  slug: amazon-aurora-dsql-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-aurora-dsql/openapi/amazon-aurora-dsql-clusters-api-openapi.yml
- filename: amazon-aurora-dsql-operations-api-openapi.yml
  format: yaml
  label: Amazon Aurora DSQL Aurora Dsql Operations API
  slug: amazon-aurora-dsql-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-aurora-dsql/openapi/amazon-aurora-dsql-operations-api-openapi.yml
- filename: amazon-aurora-dsql-policy-api-openapi.yml
  format: yaml
  label: Amazon Aurora DSQL Aurora Dsql Policy API
  slug: amazon-aurora-dsql-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-aurora-dsql/openapi/amazon-aurora-dsql-policy-api-openapi.yml
- filename: amazon-aurora-dsql-stream-api-openapi.yml
  format: yaml
  label: Amazon Aurora DSQL Aurora Dsql Stream API
  slug: amazon-aurora-dsql-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-aurora-dsql/openapi/amazon-aurora-dsql-stream-api-openapi.yml
consequence_counts:
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Aurora DSQL Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Amazon Aurora DSQL exposes 16 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Aurora DSQL
provider_slug: amazon-aurora-dsql
slug: amazon-aurora-dsql-agentic-access
source_filename: amazon-aurora-dsql-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-aurora-dsql-clusters-api-openapi.yml, openapi/amazon-aurora-dsql-operations-api-openapi.yml,\n  openapi/amazon-aurora-dsql-policy-api-openapi.yml, openapi/amazon-aurora-dsql-stream-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 9\n    connected: 7\n  by_consequence:\n    write: 9\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /cluster\n  method: post\n  operationId: CreateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /cluster\n  method: get\n  operationId: ListClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cluster/{identifier}\n  method: get\n  operationId: GetCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cluster/{identifier}\n  method: post\n  operationId: UpdateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cluster/{identifier}\n  method: delete\n  operationId: DeleteCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clusters/{identifier}/vpc-endpoint-service-name\n  method: get\n  operationId: GetVpcEndpointServiceName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cluster/{identifier}/policy\n  method: delete\n  operationId: DeleteClusterPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cluster/{identifier}/policy\n  method: get\n  operationId: GetClusterPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cluster/{identifier}/policy\n\
  \  method: post\n  operationId: PutClusterPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/{clusterIdentifier}\n  method: post\n  operationId: CreateStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/{clusterIdentifier}\n  method: get\n  operationId: ListStreams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/{clusterIdentifier}/{streamIdentifier}\n  method: get\n  operationId: GetStream\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/{clusterIdentifier}/{streamIdentifier}\n  method: delete\n  operationId: DeleteStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-aurora-dsql/agentic-access/amazon-aurora-dsql-agentic-access.yml
summary_line: 16 operations · 9 acting
tags:
- Amazon Aurora DSQL
- Distributed SQL
- PostgreSQL
- Serverless
- Amazon Web Services
---
