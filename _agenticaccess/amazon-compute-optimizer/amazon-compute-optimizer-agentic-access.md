---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 16
api_specs:
- filename: amazon-compute-optimizer-aws-compute-optimizer-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer AWS Compute Optimizer API
  slug: amazon-compute-optimizer-aws-compute-optimizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-aws-compute-optimizer-api-openapi.yml
- filename: amazon-compute-optimizer-operations-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Operations API
  slug: amazon-compute-optimizer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-operations-api-openapi.yml
- filename: amazon-compute-optimizer-account-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Account API
  slug: amazon-compute-optimizer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-account-api-openapi.yml
- filename: amazon-compute-optimizer-automation-event-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Automation Event API
  slug: amazon-compute-optimizer-automation-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-automation-event-api-openapi.yml
- filename: amazon-compute-optimizer-automation-rule-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Automation Rule API
  slug: amazon-compute-optimizer-automation-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-automation-rule-api-openapi.yml
consequence_counts:
  read: 16
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Compute Optimizer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Amazon Compute Optimizer exposes 28 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Compute Optimizer
provider_slug: amazon-compute-optimizer
slug: amazon-compute-optimizer-agentic-access
source_filename: amazon-compute-optimizer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-compute-optimizer-aws-compute-optimizer-api-openapi.yml, openapi/amazon-compute-optimizer-operations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 12\n    connected: 16\n  by_consequence:\n    write: 12\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /#DeleteRecommendationPreferences\n  method: post\n  operationId: DeleteRecommendationPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /#GetRecommendationPreferences\n  method: post\n  operationId: GetRecommendationPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutRecommendationPreferences\n  method: post\n  operationId: PutRecommendationPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeRecommendationExportJobs\n  method: post\n  operationId: DescribeRecommendationExportJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#ExportAutoScalingGroupRecommendations\n  method: post\n  operationId: ExportAutoScalingGroupRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAutoScalingGroupRecommendations\n  method: post\n  operationId: GetAutoScalingGroupRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportEBSVolumeRecommendations\n  method: post\n  operationId: ExportEBSVolumeRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEBSVolumeRecommendations\n  method: post\n  operationId: GetEBSVolumeRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportEC2InstanceRecommendations\n  method: post\n  operationId: ExportEC2InstanceRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEC2InstanceRecommendations\n  method: post\n  operationId: GetEC2InstanceRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportECSServiceRecommendations\n  method: post\n\
  \  operationId: ExportECSServiceRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetECSServiceRecommendations\n  method: post\n  operationId: GetECSServiceRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportLambdaFunctionRecommendations\n  method: post\n  operationId: ExportLambdaFunctionRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetLambdaFunctionRecommendations\n\
  \  method: post\n  operationId: GetLambdaFunctionRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetEC2RecommendationProjectedMetrics\n  method: post\n  operationId: GetEC2RecommendationProjectedMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetECSServiceRecommendationProjectedMetrics\n  method: post\n  operationId: GetECSServiceRecommendationProjectedMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetEffectiveRecommendationPreferences\n  method: post\n  operationId: GetEffectiveRecommendationPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /#GetEnrollmentStatus\n  method: post\n  operationId: GetEnrollmentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateEnrollmentStatus\n  method: post\n  operationId: UpdateEnrollmentStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEnrollmentStatusesForOrganization\n  method: post\n  operationId: GetEnrollmentStatusesForOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetRecommendationSummaries\n  method: post\n  operationId: GetRecommendationSummaries\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportIdleRecommendations\n  method: post\n  operationId: ExportIdleRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetIdleRecommendations\n  method: post\n  operationId: GetIdleRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportLicenseRecommendations\n  method: post\n  operationId: ExportLicenseRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetLicenseRecommendations\n  method: post\n  operationId: GetLicenseRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ExportRDSDatabaseRecommendations\n  method: post\n  operationId: ExportRDSDatabaseRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRDSDatabaseRecommendations\n  method: post\n  operationId: GetRDSDatabaseRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetRDSDatabaseRecommendationProjectedMetrics\n\
  \  method: post\n  operationId: GetRDSDatabaseRecommendationProjectedMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-compute-optimizer/agentic-access/amazon-compute-optimizer-agentic-access.yml
summary_line: 28 operations · 12 acting
tags:
- Amazon Web Services
- Cost Optimization
- FinOps
- Machine Learning
- Resource Recommendations
---
