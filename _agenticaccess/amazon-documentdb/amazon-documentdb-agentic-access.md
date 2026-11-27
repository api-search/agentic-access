---
acting_count: 54
action_class_counts:
  acting: 54
  connected: 1
api_specs:
- filename: amazon-documentdb-amazon-documentdb-api-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Amazon DocumentDB API
  slug: amazon-documentdb-amazon-documentdb-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-amazon-documentdb-api-api-openapi.yml
- filename: amazon-documentdb-db-cluster-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Cluster API
  slug: amazon-documentdb-db-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-cluster-api-openapi.yml
- filename: amazon-documentdb-db-cluster-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Cluster Parameter Group API
  slug: amazon-documentdb-db-cluster-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-cluster-parameter-group-api-openapi.yml
- filename: amazon-documentdb-db-cluster-snapshot-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Cluster Snapshot API
  slug: amazon-documentdb-db-cluster-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-cluster-snapshot-api-openapi.yml
- filename: amazon-documentdb-db-subnet-group-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Subnet Group API
  slug: amazon-documentdb-db-subnet-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-subnet-group-api-openapi.yml
- filename: amazon-documentdb-event-subscription-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Event Subscription API
  slug: amazon-documentdb-event-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-event-subscription-api-openapi.yml
- filename: amazon-documentdb-global-cluster-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Global Cluster API
  slug: amazon-documentdb-global-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-global-cluster-api-openapi.yml
- filename: amazon-documentdb-operations-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Operations API
  slug: amazon-documentdb-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-operations-api-openapi.yml
- filename: amazon-documentdb-tag-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Tag API
  slug: amazon-documentdb-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-tag-api-openapi.yml
- filename: amazon-documentdb-cluster-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Cluster API
  slug: amazon-documentdb-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-cluster-api-openapi.yml
- filename: amazon-documentdb-cluster-snapshot-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Cluster Snapshot API
  slug: amazon-documentdb-cluster-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-cluster-snapshot-api-openapi.yml
consequence_counts:
  read: 1
  safety-critical: 3
  write: 51
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon DocumentDB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=RebootDBInstance
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=ResetDBClusterParameterGroup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /?Action=StopDBCluster
operation_count: 55
overview: 'Amazon DocumentDB exposes 55 API operations that an AI agent could call, of which 54 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 51 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon DocumentDB
provider_slug: amazon-documentdb
slug: amazon-documentdb-agentic-access
source_filename: amazon-documentdb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-documentdb-amazon-documentdb-api-api-openapi.yml, openapi/amazon-documentdb-db-cluster-api-openapi.yml,\n  openapi/amazon-documentdb-db-cluster-parameter-group-api-openapi.yml, openapi/amazon-documentdb-db-cluster-snapshot-api-openapi.yml,\n  openapi/amazon-documentdb-db-subnet-group-api-openapi.yml, openapi/amazon-documentdb-event-subscription-api-openapi.yml,\n  openapi/amazon-documentdb-global-cluster-api-openapi.yml, openapi/amazon-documentdb-operations-api-openapi.yml,\n  openapi/amazon-documentdb-tag-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    acting: 54\n    connected: 1\n  by_consequence:\n    write: 51\n    safety-critical:\
  \ 3\n    read: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /?Action=CreateDBCluster\n  method: post\n  operationId: CreateDBCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteDBCluster\n  method: post\n  operationId: DeleteDBCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBClusters\n  method: post\n  operationId: DescribeDBClusters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateDBInstance\n  method: post\n  operationId: CreateDBInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBInstances\n  method: post\n  operationId: DescribeDBInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyDBCluster\n  method: post\n  operationId: ModifyDBCluster\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RestoreDBClusterFromSnapshot\n  method: post\n  operationId: RestoreDBClusterFromSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RestoreDBClusterToPointInTime\n  method: post\n  operationId: RestoreDBClusterToPointInTime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /?Action=StartDBCluster\n  method: post\n  operationId: StartDBCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=StopDBCluster\n  method: post\n  operationId: StopDBCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=CreateDBClusterParameterGroup\n  method: post\n  operationId: CreateDBClusterParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteDBClusterParameterGroup\n  method: post\n  operationId: DeleteDBClusterParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBClusterParameterGroups\n  method: post\n  operationId: DescribeDBClusterParameterGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyDBClusterParameterGroup\n  method: post\n  operationId: ModifyDBClusterParameterGroup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ResetDBClusterParameterGroup\n  method: post\n  operationId: ResetDBClusterParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=CreateDBClusterSnapshot\n  method: post\n  operationId: CreateDBClusterSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteDBClusterSnapshot\n  method: post\n  operationId: DeleteDBClusterSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBClusterSnapshots\n  method: post\n  operationId: DescribeDBClusterSnapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateDBSubnetGroup\n  method: post\n  operationId: CreateDBSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteDBSubnetGroup\n  method: post\n  operationId: DeleteDBSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBSubnetGroups\n  method: post\n  operationId: DescribeDBSubnetGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyDBSubnetGroup\n  method: post\n  operationId:\
  \ ModifyDBSubnetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateEventSubscription\n  method: post\n  operationId: CreateEventSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteEventSubscription\n  method: post\n  operationId: DeleteEventSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /?Action=DescribeEventSubscriptions\n  method: post\n  operationId: DescribeEventSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyEventSubscription\n  method: post\n  operationId: ModifyEventSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreateGlobalCluster\n  method: post\n  operationId: CreateGlobalCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteGlobalCluster\n  method: post\n  operationId: DeleteGlobalCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeGlobalClusters\n  method: post\n  operationId: DescribeGlobalClusters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyGlobalCluster\n  method: post\n  operationId: ModifyGlobalCluster\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CopyDBClusterParameterGroup\n  method: post\n  operationId: CopyDBClusterParameterGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CopyDBClusterSnapshot\n  method: post\n  operationId: CopyDBClusterSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /?Action=FailoverDBCluster\n  method: post\n  operationId: FailoverDBCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=FailoverGlobalCluster\n  method: post\n  operationId: FailoverGlobalCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RebootDBInstance\n  method: post\n  operationId: RebootDBInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=RemoveFromGlobalCluster\n  method: post\n  operationId: RemoveFromGlobalCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=SwitchoverGlobalCluster\n  method: post\n  operationId: SwitchoverGlobalCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=AddSourceIdentifierToSubscription\n  method: post\n  operationId: AddSourceIdentifierToSubscription\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RemoveSourceIdentifierFromSubscription\n  method: post\n  operationId: RemoveSourceIdentifierFromSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ApplyPendingMaintenanceAction\n  method: post\n  operationId: ApplyPendingMaintenanceAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribePendingMaintenanceActions\n  method: post\n  operationId: DescribePendingMaintenanceActions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteDBInstance\n  method: post\n  operationId: DeleteDBInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyDBInstance\n  method: post\n  operationId: ModifyDBInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeCertificates\n  method: post\n  operationId: DescribeCertificates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBClusterParameters\n  method: post\n  operationId: DescribeDBClusterParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBClusterSnapshotAttributes\n  method:\
  \ post\n  operationId: DescribeDBClusterSnapshotAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ModifyDBClusterSnapshotAttribute\n  method: post\n  operationId: ModifyDBClusterSnapshotAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeDBEngineVersions\n  method: post\n  operationId: DescribeDBEngineVersions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeEngineDefaultClusterParameters\n  method: post\n  operationId: DescribeEngineDefaultClusterParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeEventCategories\n  method: post\n  operationId: DescribeEventCategories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeEvents\n  method: post\n  operationId: DescribeEvents\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DescribeOrderableDBInstanceOptions\n  method: post\n  operationId: DescribeOrderableDBInstanceOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=AddTagsToResource\n  method: post\n  operationId: AddTagsToResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListTagsForResource\n\
  \  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=RemoveTagsFromResource\n  method: post\n  operationId: RemoveTagsFromResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-documentdb/agentic-access/amazon-documentdb-agentic-access.yml
summary_line: 55 operations · 54 acting · 3 human-in-the-loop
tags:
- Amazon Web Services
- Database
- Document Database
- DocumentDB
- Managed Database
- MongoDB
- NoSQL
---
