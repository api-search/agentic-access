---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 16
api_specs:
- filename: amazon-emr-clusters-api-openapi.yml
  format: yaml
  label: Amazon EMR Clusters API
  slug: amazon-emr-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-clusters-api-openapi.yml
- filename: amazon-emr-auto-termination-policy-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Auto Termination Policy API
  slug: amazon-emr-auto-termination-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-auto-termination-policy-api-openapi.yml
- filename: amazon-emr-instance-fleet-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Instance Fleet API
  slug: amazon-emr-instance-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-instance-fleet-api-openapi.yml
- filename: amazon-emr-instance-group-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Instance Group API
  slug: amazon-emr-instance-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-instance-group-api-openapi.yml
- filename: amazon-emr-managed-scaling-policy-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Managed Scaling Policy API
  slug: amazon-emr-managed-scaling-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-managed-scaling-policy-api-openapi.yml
- filename: amazon-emr-notebook-execution-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Notebook Execution API
  slug: amazon-emr-notebook-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-notebook-execution-api-openapi.yml
- filename: amazon-emr-operations-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Operations API
  slug: amazon-emr-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-operations-api-openapi.yml
- filename: amazon-emr-security-configuration-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Security Configuration API
  slug: amazon-emr-security-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-security-configuration-api-openapi.yml
- filename: amazon-emr-session-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Session API
  slug: amazon-emr-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-session-api-openapi.yml
- filename: amazon-emr-step-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Step API
  slug: amazon-emr-step-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-step-api-openapi.yml
- filename: amazon-emr-studio-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Studio API
  slug: amazon-emr-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-studio-api-openapi.yml
- filename: amazon-emr-studio-session-mapping-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Studio Session Mapping API
  slug: amazon-emr-studio-session-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-studio-session-mapping-api-openapi.yml
- filename: amazon-emr-applications-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Applications API
  slug: amazon-emr-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-applications-api-openapi.yml
- filename: amazon-emr-endpoints-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Endpoints API
  slug: amazon-emr-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-endpoints-api-openapi.yml
- filename: amazon-emr-jobruns-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Jobruns API
  slug: amazon-emr-jobruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-jobruns-api-openapi.yml
- filename: amazon-emr-tags-api-openapi.yml
  format: yaml
  label: Amazon EMR Emr Tags API
  slug: amazon-emr-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-tags-api-openapi.yml
- filename: amazon-emr-job-templates-api-openapi.yml
  format: yaml
  label: Amazon EMR Job Templates API
  slug: amazon-emr-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-job-templates-api-openapi.yml
- filename: amazon-emr-virtual-clusters-api-openapi.yml
  format: yaml
  label: Amazon EMR Virtual Clusters API
  slug: amazon-emr-virtual-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-emr/openapi/amazon-emr-virtual-clusters-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 3
  write: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon EMR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopNotebookExecution
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#TerminateJobFlows
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#TerminateSession
operation_count: 65
overview: 'Amazon EMR exposes 65 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 46 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon EMR
provider_slug: amazon-emr
slug: amazon-emr-agentic-access
source_filename: amazon-emr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-emr-auto-termination-policy-api-openapi.yml, openapi/amazon-emr-clusters-api-openapi.yml,\n  openapi/amazon-emr-instance-fleet-api-openapi.yml, openapi/amazon-emr-instance-group-api-openapi.yml,\n  openapi/amazon-emr-managed-scaling-policy-api-openapi.yml, openapi/amazon-emr-notebook-execution-api-openapi.yml,\n  openapi/amazon-emr-operations-api-openapi.yml, openapi/amazon-emr-security-configuration-api-openapi.yml,\n  openapi/amazon-emr-session-api-openapi.yml, openapi/amazon-emr-step-api-openapi.yml, openapi/amazon-emr-studio-api-openapi.yml,\n  openapi/amazon-emr-studio-session-mapping-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n\
  \    connected: 16\n    acting: 49\n  by_consequence:\n    read: 16\n    write: 46\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /#GetAutoTerminationPolicy\n  method: post\n  operationId: GetAutoTerminationPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutAutoTerminationPolicy\n  method: post\n  operationId: PutAutoTerminationPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RemoveAutoTerminationPolicy\n  method: post\n  operationId: RemoveAutoTerminationPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeCluster\n  method: post\n  operationId: DescribeCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListClusters\n  method: post\n  operationId: ListClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyCluster\n  method: post\n  operationId: ModifyCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /#AddInstanceFleet\n  method: post\n  operationId: AddInstanceFleet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListInstanceFleets\n  method: post\n  operationId: ListInstanceFleets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyInstanceFleet\n  method: post\n  operationId: ModifyInstanceFleet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /#AddInstanceGroups\n  method: post\n  operationId: AddInstanceGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListInstanceGroups\n  method: post\n  operationId: ListInstanceGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyInstanceGroups\n  method: post\n  operationId: ModifyInstanceGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetManagedScalingPolicy\n  method: post\n  operationId:\
  \ GetManagedScalingPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutManagedScalingPolicy\n  method: post\n  operationId: PutManagedScalingPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RemoveManagedScalingPolicy\n  method: post\n  operationId: RemoveManagedScalingPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeNotebookExecution\n  method: post\n  operationId: DescribeNotebookExecution\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListNotebookExecutions\n  method: post\n  operationId: ListNotebookExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartNotebookExecution\n  method: post\n  operationId: StartNotebookExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopNotebookExecution\n  method: post\n  operationId: StopNotebookExecution\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#GetOnClusterAppUIPresignedURL\n  method: post\n  operationId: GetOnClusterAppUIPresignedURL\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TerminateJobFlows\n  method: post\n  operationId: TerminateJobFlows\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#TerminateSession\n  method: post\n  operationId: TerminateSession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#AddJobFlowSteps\n  method: post\n  operationId: AddJobFlowSteps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AddTags\n  method: post\n  operationId: AddTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RemoveTags\n\
  \  method: post\n  operationId: RemoveTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreatePersistentAppUI\n  method: post\n  operationId: CreatePersistentAppUI\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePersistentAppUI\n  method: post\n  operationId: DescribePersistentAppUI\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeJobFlows\n  method: post\n  operationId: DescribeJobFlows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RunJobFlow\n  method: post\n  operationId: RunJobFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeReleaseLabel\n  method: post\n  operationId: DescribeReleaseLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListReleaseLabels\n  method: post\n  operationId: ListReleaseLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetBlockPublicAccessConfiguration\n  method: post\n  operationId: GetBlockPublicAccessConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutBlockPublicAccessConfiguration\n  method: post\n  operationId: PutBlockPublicAccessConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetClusterSessionCredentials\n\
  \  method: post\n  operationId: GetClusterSessionCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetPersistentAppUIPresignedURL\n  method: post\n  operationId: GetPersistentAppUIPresignedURL\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetSessionEndpoint\n  method: post\n  operationId: GetSessionEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListBootstrapActions\n  method: post\n  operationId:\
  \ ListBootstrapActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListInstances\n  method: post\n  operationId: ListInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListSupportedInstanceTypes\n  method: post\n  operationId: ListSupportedInstanceTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutAutoScalingPolicy\n  method: post\n  operationId: PutAutoScalingPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /#RemoveAutoScalingPolicy\n  method: post\n  operationId: RemoveAutoScalingPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SetKeepJobFlowAliveWhenNoSteps\n  method: post\n  operationId: SetKeepJobFlowAliveWhenNoSteps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SetTerminationProtection\n  method: post\n  operationId: SetTerminationProtection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SetUnhealthyNodeReplacement\n  method: post\n  operationId: SetUnhealthyNodeReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SetVisibleToAllUsers\n  method: post\n  operationId: SetVisibleToAllUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSecurityConfiguration\n  method: post\n  operationId: CreateSecurityConfiguration\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSecurityConfiguration\n  method: post\n  operationId: DeleteSecurityConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSecurityConfiguration\n  method: post\n  operationId: DescribeSecurityConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSecurityConfigurations\n\
  \  method: post\n  operationId: ListSecurityConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetSession\n  method: post\n  operationId: GetSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSessions\n  method: post\n  operationId: ListSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartSession\n  method: post\n  operationId: StartSession\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CancelSteps\n  method: post\n  operationId: CancelSteps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeStep\n  method: post\n  operationId: DescribeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSteps\n  method: post\n  operationId: ListSteps\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateStudio\n  method: post\n  operationId: CreateStudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteStudio\n  method: post\n  operationId: DeleteStudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeStudio\n  method: post\n  operationId: DescribeStudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListStudios\n  method: post\n  operationId: ListStudios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateStudio\n  method: post\n  operationId: UpdateStudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateStudioSessionMapping\n  method: post\n  operationId: CreateStudioSessionMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteStudioSessionMapping\n  method: post\n  operationId: DeleteStudioSessionMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetStudioSessionMapping\n  method: post\n  operationId: GetStudioSessionMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListStudioSessionMappings\n  method: post\n  operationId: ListStudioSessionMappings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateStudioSessionMapping\n  method: post\n  operationId: UpdateStudioSessionMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-emr/agentic-access/amazon-emr-agentic-access.yml
summary_line: 65 operations · 49 acting · 3 human-in-the-loop
tags:
- Amazon Web Services
- Analytics
- Apache Spark
- Big Data
- Data Processing
- Hadoop
---
