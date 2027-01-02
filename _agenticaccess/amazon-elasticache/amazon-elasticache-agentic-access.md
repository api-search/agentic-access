---
acting_count: 75
action_class_counts:
  acting: 75
  connected: 2
api_specs:
- filename: amazon-elasticache-amazon-elasticache-api-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Amazon ElastiCache API
  slug: amazon-elasticache-amazon-elasticache-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-amazon-elasticache-api-api-openapi.yml
- filename: amazon-elasticache-cache-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Cache Parameter Group API
  slug: amazon-elasticache-cache-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-cache-parameter-group-api-openapi.yml
- filename: amazon-elasticache-cache-security-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Cache Security Group API
  slug: amazon-elasticache-cache-security-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-cache-security-group-api-openapi.yml
- filename: amazon-elasticache-cache-subnet-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Cache Subnet Group API
  slug: amazon-elasticache-cache-subnet-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-cache-subnet-group-api-openapi.yml
- filename: amazon-elasticache-global-replication-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Global Replication Group API
  slug: amazon-elasticache-global-replication-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-global-replication-group-api-openapi.yml
- filename: amazon-elasticache-migration-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Migration API
  slug: amazon-elasticache-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-migration-api-openapi.yml
- filename: amazon-elasticache-operations-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Operations API
  slug: amazon-elasticache-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-operations-api-openapi.yml
- filename: amazon-elasticache-serverless-cache-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Serverless Cache API
  slug: amazon-elasticache-serverless-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-serverless-cache-api-openapi.yml
- filename: amazon-elasticache-serverless-cache-snapshot-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Serverless Cache Snapshot API
  slug: amazon-elasticache-serverless-cache-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-serverless-cache-snapshot-api-openapi.yml
- filename: amazon-elasticache-snapshot-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Snapshot API
  slug: amazon-elasticache-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-snapshot-api-openapi.yml
- filename: amazon-elasticache-tag-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Tag API
  slug: amazon-elasticache-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-tag-api-openapi.yml
- filename: amazon-elasticache-update-action-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Update Action API
  slug: amazon-elasticache-update-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-update-action-api-openapi.yml
- filename: amazon-elasticache-user-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache User API
  slug: amazon-elasticache-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-user-api-openapi.yml
- filename: amazon-elasticache-user-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache User Group API
  slug: amazon-elasticache-user-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-user-group-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  safety-critical: 5
  write: 69
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon ElastiCache Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=BatchStopUpdateAction
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=RebootCacheCluster
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=ResetCacheParameterGroup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=RevokeCacheSecurityGroupIngress
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=StopMigration
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=PurchaseReservedCacheNodesOffering
operation_count: 77
overview: 'Amazon ElastiCache exposes 77 API operations that an AI agent could call, of which 75 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 69 write, 1 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon ElastiCache
provider_slug: amazon-elasticache
slug: amazon-elasticache-agentic-access
source_filename: amazon-elasticache-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-elasticache-amazon-elasticache-api-api-openapi.yml, openapi/amazon-elasticache-cache-parameter-group-api-openapi.yml,\n  openapi/amazon-elasticache-cache-security-group-api-openapi.yml, openapi/amazon-elasticache-cache-subnet-group-api-openapi.yml,\n  openapi/amazon-elasticache-global-replication-group-api-openapi.yml, openapi/amazon-elasticache-migration-api-openapi.yml,\n  openapi/amazon-elasticache-operations-api-openapi.yml, openapi/amazon-elasticache-serverless-cache-api-openapi.yml,\n  openapi/amazon-elasticache-serverless-cache-snapshot-api-openapi.yml, openapi/amazon-elasticache-snapshot-api-openapi.yml,\n  openapi/amazon-elasticache-tag-api-openapi.yml, openapi/amazon-elasticache-update-action-api-openapi.yml,\n  openapi/amazon-elasticache-user-api-openapi.yml, openapi/amazon-elasticache-user-group-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically\
  \ from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    acting: 75\n    connected: 2\n  by_consequence:\n    write: 69\n    safety-critical: 5\n    physical: 1\n    read: 2\n  human_in_the_loop_required: 5\noperations:\n- path: /?Action=CreateCacheCluster\n  method: post\n  operationId: CreateCacheCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteCacheCluster\n  method: post\n  operationId: DeleteCacheCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeCacheClusters\n  method: post\n  operationId: DescribeCacheClusters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateReplicationGroup\n  method: post\n  operationId: CreateReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeReplicationGroups\n  method: post\n  operationId: DescribeReplicationGroups\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateCacheParameterGroup\n  method: post\n  operationId: CreateCacheParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteCacheParameterGroup\n  method: post\n  operationId: DeleteCacheParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /?Action=DescribeCacheParameterGroups\n  method: post\n  operationId: DescribeCacheParameterGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyCacheParameterGroup\n  method: post\n  operationId: ModifyCacheParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ResetCacheParameterGroup\n  method: post\n  operationId: ResetCacheParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=CreateCacheSecurityGroup\n  method: post\n  operationId: CreateCacheSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteCacheSecurityGroup\n  method: post\n  operationId: DeleteCacheSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeCacheSecurityGroups\n  method: post\n  operationId:\
  \ DescribeCacheSecurityGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateCacheSubnetGroup\n  method: post\n  operationId: CreateCacheSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteCacheSubnetGroup\n  method: post\n  operationId: DeleteCacheSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeCacheSubnetGroups\n  method: post\n  operationId: DescribeCacheSubnetGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyCacheSubnetGroup\n  method: post\n  operationId: ModifyCacheSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateGlobalReplicationGroup\n  method: post\n  operationId: CreateGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteGlobalReplicationGroup\n  method: post\n  operationId: DeleteGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeGlobalReplicationGroups\n  method: post\n  operationId: DescribeGlobalReplicationGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DisassociateGlobalReplicationGroup\n\
  \  method: post\n  operationId: DisassociateGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyGlobalReplicationGroup\n  method: post\n  operationId: ModifyGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=StartMigration\n  method: post\n  operationId: StartMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=StopMigration\n  method: post\n  operationId: StopMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=TestMigration\n  method: post\n  operationId: TestMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=AuthorizeCacheSecurityGroupIngress\n  method: post\n  operationId: AuthorizeCacheSecurityGroupIngress\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CompleteMigration\n  method: post\n  operationId: CompleteMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CopyServerlessCacheSnapshot\n  method: post\n  operationId: CopyServerlessCacheSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CopySnapshot\n  method:\
  \ post\n  operationId: CopySnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DecreaseNodeGroupsInGlobalReplicationGroup\n  method: post\n  operationId: DecreaseNodeGroupsInGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DecreaseReplicaCount\n  method: post\n  operationId: DecreaseReplicaCount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=FailoverGlobalReplicationGroup\n  method: post\n  operationId: FailoverGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=IncreaseNodeGroupsInGlobalReplicationGroup\n  method: post\n  operationId: IncreaseNodeGroupsInGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=IncreaseReplicaCount\n  method: post\n  operationId: IncreaseReplicaCount\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=PrepareMigration\n  method: post\n  operationId: PrepareMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=PurchaseReservedCacheNodesOffering\n  method: post\n  operationId: PurchaseReservedCacheNodesOffering\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RebalanceSlotsInGlobalReplicationGroup\n  method: post\n  operationId: RebalanceSlotsInGlobalReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RebootCacheCluster\n  method: post\n  operationId: RebootCacheCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=ModifyCacheCluster\n  method: post\n  operationId: ModifyCacheCluster\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteReplicationGroup\n  method: post\n  operationId: DeleteReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyReplicationGroup\n  method: post\n  operationId: ModifyReplicationGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeCacheEngineVersions\n\
  \  method: post\n  operationId: DescribeCacheEngineVersions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeCacheParameters\n  method: post\n  operationId: DescribeCacheParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeEngineDefaultParameters\n  method: post\n  operationId: DescribeEngineDefaultParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeEvents\n  method: post\n  operationId: DescribeEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeReservedCacheNodes\n  method: post\n  operationId: DescribeReservedCacheNodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeReservedCacheNodesOfferings\n  method: post\n  operationId: DescribeReservedCacheNodesOfferings\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeServiceUpdates\n  method: post\n  operationId: DescribeServiceUpdates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListAllowedNodeTypeModifications\n  method: post\n  operationId: ListAllowedNodeTypeModifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=ModifyReplicationGroupShardConfiguration\n  method: post\n  operationId: ModifyReplicationGroupShardConfiguration\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RevokeCacheSecurityGroupIngress\n  method: post\n  operationId: RevokeCacheSecurityGroupIngress\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=TestFailover\n  method: post\n  operationId: TestFailover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /?Action=CreateServerlessCache\n  method: post\n  operationId: CreateServerlessCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteServerlessCache\n  method: post\n  operationId: DeleteServerlessCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeServerlessCaches\n  method: post\n  operationId: DescribeServerlessCaches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyServerlessCache\n  method: post\n  operationId: ModifyServerlessCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateServerlessCacheSnapshot\n  method: post\n  operationId: CreateServerlessCacheSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteServerlessCacheSnapshot\n  method: post\n  operationId: DeleteServerlessCacheSnapshot\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeServerlessCacheSnapshots\n  method: post\n  operationId: DescribeServerlessCacheSnapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ExportServerlessCacheSnapshot\n  method: post\n  operationId: ExportServerlessCacheSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateSnapshot\n  method: post\n  operationId: CreateSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteSnapshot\n  method: post\n  operationId: DeleteSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeSnapshots\n  method: post\n  operationId: DescribeSnapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=AddTagsToResource\n  method: post\n  operationId: AddTagsToResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=RemoveTagsFromResource\n  method: post\n  operationId: RemoveTagsFromResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=BatchApplyUpdateAction\n  method: post\n  operationId: BatchApplyUpdateAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=BatchStopUpdateAction\n  method: post\n  operationId: BatchStopUpdateAction\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=DescribeUpdateActions\n  method: post\n  operationId: DescribeUpdateActions\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateUser\n  method: post\n  operationId: CreateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteUser\n  method: post\n  operationId: DeleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeUsers\n  method: post\n\
  \  operationId: DescribeUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyUser\n  method: post\n  operationId: ModifyUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateUserGroup\n  method: post\n  operationId: CreateUserGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /?Action=DeleteUserGroup\n  method: post\n  operationId: DeleteUserGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeUserGroups\n  method: post\n  operationId: DescribeUserGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyUserGroup\n  method: post\n  operationId: ModifyUserGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-elasticache/agentic-access/amazon-elasticache-agentic-access.yml
summary_line: 77 operations · 75 acting · 5 human-in-the-loop
tags:
- Amazon Web Services
- Caching
- Database
- Elasti Cache
- In-Memory
- Memcached
- Redis
---
