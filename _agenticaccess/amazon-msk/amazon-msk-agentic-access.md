---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 30
api_specs:
- filename: amazon-msk-clusters-api-openapi.yml
  format: yaml
  label: Amazon MSK Clusters API
  slug: amazon-msk-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-clusters-api-openapi.yml
- filename: amazon-msk-compatible-kafka-versions-api-openapi.yml
  format: yaml
  label: Amazon MSK Compatible Kafka Versions API
  slug: amazon-msk-compatible-kafka-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-compatible-kafka-versions-api-openapi.yml
- filename: amazon-msk-configurations-api-openapi.yml
  format: yaml
  label: Amazon MSK Configurations API
  slug: amazon-msk-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-configurations-api-openapi.yml
- filename: amazon-msk-kafka-versions-api-openapi.yml
  format: yaml
  label: Amazon MSK Kafka Versions API
  slug: amazon-msk-kafka-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-kafka-versions-api-openapi.yml
- filename: amazon-msk-operations-api-openapi.yml
  format: yaml
  label: Amazon MSK Operations API
  slug: amazon-msk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-operations-api-openapi.yml
- filename: amazon-msk-tags-api-openapi.yml
  format: yaml
  label: Amazon MSK Tags API
  slug: amazon-msk-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-tags-api-openapi.yml
- filename: amazon-msk-channels-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Channels API
  slug: amazon-msk-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-channels-api-openapi.yml
- filename: amazon-msk-policy-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Policy API
  slug: amazon-msk-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-policy-api-openapi.yml
- filename: amazon-msk-replication-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Replication API
  slug: amazon-msk-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-replication-api-openapi.yml
- filename: amazon-msk-topics-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Topics API
  slug: amazon-msk-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-topics-api-openapi.yml
- filename: amazon-msk-vpc-connection-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Vpc Connection API
  slug: amazon-msk-vpc-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-vpc-connection-api-openapi.yml
- filename: amazon-msk-connectors-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Connectors API
  slug: amazon-msk-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-connectors-api-openapi.yml
- filename: amazon-msk-custom-plugins-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Custom Plugins API
  slug: amazon-msk-custom-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-custom-plugins-api-openapi.yml
- filename: amazon-msk-worker-configurations-api-openapi.yml
  format: yaml
  label: Amazon MSK Msk Worker Configurations API
  slug: amazon-msk-worker-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-msk/openapi/amazon-msk-worker-configurations-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 1
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MSK Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/clusters/{ClusterArn}/reboot-broker
operation_count: 66
overview: 'Amazon MSK exposes 66 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 35 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MSK
provider_slug: amazon-msk
slug: amazon-msk-agentic-access
source_filename: amazon-msk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-msk-channels-api-openapi.yml, openapi/amazon-msk-clusters-api-openapi.yml,\n  openapi/amazon-msk-compatible-kafka-versions-api-openapi.yml, openapi/amazon-msk-configurations-api-openapi.yml,\n  openapi/amazon-msk-kafka-versions-api-openapi.yml, openapi/amazon-msk-operations-api-openapi.yml,\n  openapi/amazon-msk-policy-api-openapi.yml, openapi/amazon-msk-replication-api-openapi.yml,\n  openapi/amazon-msk-tags-api-openapi.yml, openapi/amazon-msk-topics-api-openapi.yml, openapi/amazon-msk-vpc-connection-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 66\n  by_action_class:\n    acting: 36\n    connected: 30\n  by_consequence:\n    write: 35\n    read: 30\n    safety-critical:\
  \ 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/clusters/{ClusterArn}/channels\n  method: post\n  operationId: CreateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/channels\n  method: get\n  operationId: ListChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/channels/{ChannelArn}\n  method: delete\n  operationId: DeleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/channels/{ChannelArn}\n  method: get\n  operationId: DescribeChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/channels/{ChannelArn}\n  method: put\n  operationId: UpdateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters\n  method: post\n  operationId: CreateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/clusters\n  method: get\n  operationId: ListClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}\n  method: delete\n  operationId: DeleteCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}\n  method: get\n  operationId: DescribeCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/scram-secrets\n  method: post\n  operationId: BatchAssociateScramSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/scram-secrets\n  method: patch\n  operationId: BatchDisassociateScramSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/scram-secrets\n  method: get\n  operationId: ListScramSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/clusters\n  method: post\n  operationId: CreateClusterV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/clusters\n  method: get\n  operationId: ListClustersV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/clusters/{ClusterArn}\n  method: get\n  operationId: DescribeClusterV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/configuration\n  method: put\n  operationId: UpdateClusterConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/clusters/{ClusterArn}/operations\n  method: get\n  operationId: ListClusterOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/bootstrap-brokers\n  method: get\n  operationId: GetBootstrapBrokers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/nodes\n  method: get\n  operationId: ListNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/nodes/count\n  method: put\n  operationId: UpdateBrokerCount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/nodes/storage\n  method: put\n  operationId: UpdateBrokerStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/nodes/type\n  method: put\n  operationId: UpdateBrokerType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/reboot-broker\n  method: put\n  operationId: RebootBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/clusters/{ClusterArn}/version\n  method: put\n  operationId: UpdateClusterKafkaVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/connectivity\n  method: put\n  operationId: UpdateConnectivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/monitoring\n\
  \  method: put\n  operationId: UpdateMonitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/security\n  method: patch\n  operationId: UpdateSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/storage\n  method: put\n  operationId: UpdateStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compatible-kafka-versions\n  method: get\n  operationId: GetCompatibleKafkaVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configurations\n  method: post\n  operationId: CreateConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations\n  method: get\n  operationId: ListConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configurations/{Arn}\n  method: delete\n  operationId: DeleteConfiguration\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations/{Arn}\n  method: get\n  operationId: DescribeConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configurations/{Arn}\n  method: put\n  operationId: UpdateConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/configuration\n  method: put\n  operationId: UpdateClusterConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations/{Arn}/revisions/{Revision}\n  method: get\n  operationId: DescribeConfigurationRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configurations/{Arn}/revisions\n  method: get\n  operationId: ListConfigurationRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kafka-versions\n  method: get\n  operationId: ListKafkaVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/{ClusterOperationArn}\n  method:\
  \ get\n  operationId: DescribeClusterOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/operations\n  method: get\n  operationId: ListClusterOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/clusters/{ClusterArn}/operations\n  method: get\n  operationId: ListClusterOperationsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/operations/{ClusterOperationArn}\n  method: get\n  operationId: DescribeClusterOperationV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/topics/{TopicName}/partitions\n\
  \  method: get\n  operationId: DescribeTopicPartitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/client-vpc-connections\n  method: get\n  operationId: ListClientVpcConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vpc-connections\n  method: get\n  operationId: ListVpcConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/client-vpc-connection\n  method: put\n  operationId: RejectClientVpcConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/rebalancing\n  method: put\n  operationId: UpdateRebalancing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replication/v1/replicators/{ReplicatorArn}/replication-info\n  method: put\n  operationId: UpdateReplicationInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/policy\n  method: delete\n  operationId: DeleteClusterPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/policy\n  method: get\n  operationId: GetClusterPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/policy\n  method: put\n  operationId: PutClusterPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replication/v1/replicators\n  method: post\n  operationId: CreateReplicator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replication/v1/replicators\n  method: get\n  operationId: ListReplicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /replication/v1/replicators/{ReplicatorArn}\n  method: delete\n  operationId: DeleteReplicator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replication/v1/replicators/{ReplicatorArn}\n  method: get\n  operationId: DescribeReplicator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/tags/{ResourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags/{ResourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{ResourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/topics\n\
  \  method: post\n  operationId: CreateTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/topics\n  method: get\n  operationId: ListTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/topics/{TopicName}\n  method: delete\n  operationId: DeleteTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clusters/{ClusterArn}/topics/{TopicName}\n  method: get\n \
  \ operationId: DescribeTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/{ClusterArn}/topics/{TopicName}\n  method: put\n  operationId: UpdateTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vpc-connection\n  method: post\n  operationId: CreateVpcConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vpc-connection/{Arn}\n  method: delete\n  operationId: DeleteVpcConnection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vpc-connection/{Arn}\n  method: get\n  operationId: DescribeVpcConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-msk/agentic-access/amazon-msk-agentic-access.yml
summary_line: 66 operations · 36 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Streaming
- Kafka
- Apache Kafka
- Event Streaming
- Data Pipeline
---
