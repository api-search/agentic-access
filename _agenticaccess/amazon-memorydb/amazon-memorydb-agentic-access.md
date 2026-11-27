---
acting_count: 45
action_class_counts:
  acting: 45
  connected: 1
api_specs:
- filename: amazon-memorydb-clusters-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Clusters API
  slug: amazon-memorydb-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-clusters-api-openapi.yml
- filename: amazon-memorydb-events-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Events API
  slug: amazon-memorydb-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-events-api-openapi.yml
- filename: amazon-memorydb-nodetypes-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB NodeTypes API
  slug: amazon-memorydb-nodetypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-nodetypes-api-openapi.yml
- filename: amazon-memorydb-reservednodes-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB ReservedNodes API
  slug: amazon-memorydb-reservednodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-reservednodes-api-openapi.yml
- filename: amazon-memorydb-shards-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Shards API
  slug: amazon-memorydb-shards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-shards-api-openapi.yml
- filename: amazon-memorydb-snapshots-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Snapshots API
  slug: amazon-memorydb-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-snapshots-api-openapi.yml
- filename: amazon-memorydb-tags-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Tags API
  slug: amazon-memorydb-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-tags-api-openapi.yml
- filename: amazon-memorydb-users-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Users API
  slug: amazon-memorydb-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-users-api-openapi.yml
- filename: amazon-memorydb-acls-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB AC Ls API
  slug: amazon-memorydb-acls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-acls-api-openapi.yml
- filename: amazon-memorydb-engine-versions-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Engine Versions API
  slug: amazon-memorydb-engine-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-engine-versions-api-openapi.yml
- filename: amazon-memorydb-parameter-groups-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Parameter Groups API
  slug: amazon-memorydb-parameter-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-parameter-groups-api-openapi.yml
- filename: amazon-memorydb-subnet-groups-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Subnet Groups API
  slug: amazon-memorydb-subnet-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-subnet-groups-api-openapi.yml
- filename: amazon-memorydb-multi-region-cluster-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Memorydb Multi Region Cluster API
  slug: amazon-memorydb-multi-region-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-multi-region-cluster-api-openapi.yml
- filename: amazon-memorydb-operations-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Memorydb Operations API
  slug: amazon-memorydb-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-operations-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  safety-critical: 1
  write: 43
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MemoryDB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#ResetParameterGroup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#PurchaseReservedNodesOffering
operation_count: 46
overview: 'Amazon MemoryDB exposes 46 API operations that an AI agent could call, of which 45 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 43 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MemoryDB
provider_slug: amazon-memorydb
slug: amazon-memorydb-agentic-access
source_filename: amazon-memorydb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-memorydb-acls-api-openapi.yml, openapi/amazon-memorydb-clusters-api-openapi.yml,\n  openapi/amazon-memorydb-engine-versions-api-openapi.yml, openapi/amazon-memorydb-events-api-openapi.yml,\n  openapi/amazon-memorydb-multi-region-cluster-api-openapi.yml, openapi/amazon-memorydb-nodetypes-api-openapi.yml,\n  openapi/amazon-memorydb-operations-api-openapi.yml, openapi/amazon-memorydb-parameter-groups-api-openapi.yml,\n  openapi/amazon-memorydb-reservednodes-api-openapi.yml, openapi/amazon-memorydb-shards-api-openapi.yml,\n  openapi/amazon-memorydb-snapshots-api-openapi.yml, openapi/amazon-memorydb-subnet-groups-api-openapi.yml,\n  openapi/amazon-memorydb-tags-api-openapi.yml, openapi/amazon-memorydb-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n\
  \  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    acting: 45\n    connected: 1\n  by_consequence:\n    write: 43\n    physical: 1\n    safety-critical: 1\n    read: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#CreateACL\n  method: post\n  operationId: CreateACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteACL\n  method: post\n  operationId: DeleteACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeACLs\n  method:\
  \ post\n  operationId: DescribeACLs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateACL\n  method: post\n  operationId: UpdateACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchUpdateCluster\n  method: post\n  operationId: BatchUpdateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /#CreateCluster\n  method: post\n  operationId: CreateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCluster\n  method: post\n  operationId: DeleteCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeClusters\n  method: post\n  operationId: DescribeClusters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateCluster\n  method: post\n  operationId: UpdateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEngineVersions\n  method: post\n  operationId: DescribeEngineVersions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEvents\n  method: post\n  operationId: DescribeEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateMultiRegionCluster\n  method: post\n  operationId: CreateMultiRegionCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteMultiRegionCluster\n  method: post\n  operationId: DeleteMultiRegionCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeMultiRegionClusters\n  method: post\n  operationId: DescribeMultiRegionClusters\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateMultiRegionCluster\n  method: post\n  operationId: UpdateMultiRegionCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAllowedNodeTypeUpdates\n  method: post\n  operationId: ListAllowedNodeTypeUpdates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CopySnapshot\n\
  \  method: post\n  operationId: CopySnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#FailoverShard\n  method: post\n  operationId: FailoverShard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#PurchaseReservedNodesOffering\n  method: post\n  operationId: PurchaseReservedNodesOffering\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeMultiRegionParameterGroups\n  method: post\n  operationId: DescribeMultiRegionParameterGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeMultiRegionParameters\n  method: post\n  operationId: DescribeMultiRegionParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeParameters\n  method: post\n  operationId: DescribeParameters\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeReservedNodesOfferings\n  method: post\n  operationId: DescribeReservedNodesOfferings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeServiceUpdates\n  method: post\n  operationId: DescribeServiceUpdates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAllowedMultiRegionClusterUpdates\n\
  \  method: post\n  operationId: ListAllowedMultiRegionClusterUpdates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /#CreateParameterGroup\n  method: post\n  operationId: CreateParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteParameterGroup\n  method: post\n  operationId: DeleteParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeParameterGroups\n  method: post\n  operationId: DescribeParameterGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ResetParameterGroup\n  method: post\n  operationId: ResetParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#UpdateParameterGroup\n  method: post\n  operationId: UpdateParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeReservedNodes\n  method: post\n  operationId: DescribeReservedNodes\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#FailoverShard\n  method: post\n  operationId: FailoverShard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSnapshot\n  method: post\n  operationId: CreateSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSnapshot\n  method: post\n  operationId:\
  \ DeleteSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSnapshots\n  method: post\n  operationId: DescribeSnapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSubnetGroup\n  method: post\n  operationId: CreateSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#DeleteSubnetGroup\n  method: post\n  operationId: DeleteSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSubnetGroups\n  method: post\n  operationId: DescribeSubnetGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateSubnetGroup\n  method: post\n  operationId: UpdateSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTags\n  method: post\n  operationId: ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateUser\n  method: post\n  operationId: CreateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteUser\n  method: post\n  operationId: DeleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeUsers\n  method:\
  \ post\n  operationId: DescribeUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateUser\n  method: post\n  operationId: UpdateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-memorydb/agentic-access/amazon-memorydb-agentic-access.yml
summary_line: 46 operations · 45 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Database
- Redis
- In-Memory
---
