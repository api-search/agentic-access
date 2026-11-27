---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: amazon-serverless-application-repository-applications-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Applications API
  slug: amazon-serverless-application-repository-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-applications-api-openapi.yml
- filename: amazon-serverless-application-repository-changesets-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Changesets API
  slug: amazon-serverless-application-repository-changesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-changesets-api-openapi.yml
- filename: amazon-serverless-application-repository-policies-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Policies API
  slug: amazon-serverless-application-repository-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-policies-api-openapi.yml
- filename: amazon-serverless-application-repository-versions-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Versions API
  slug: amazon-serverless-application-repository-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-versions-api-openapi.yml
- filename: amazon-serverless-application-repository-operations-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Serverless Application Repository Operations API
  slug: amazon-serverless-application-repository-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-operations-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Serverless Application Repository Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Amazon Serverless Application Repository exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Serverless Application Repository
provider_slug: amazon-serverless-application-repository
slug: amazon-serverless-application-repository-agentic-access
source_filename: amazon-serverless-application-repository-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-serverless-application-repository-applications-api-openapi.yml, openapi/amazon-serverless-application-repository-changesets-api-openapi.yml,\n  openapi/amazon-serverless-application-repository-operations-api-openapi.yml, openapi/amazon-serverless-application-repository-policies-api-openapi.yml,\n  openapi/amazon-serverless-application-repository-versions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /applications\n  method: post\n  operationId: CreateApplication\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: get\n  operationId: ListApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{ApplicationId}\n  method: delete\n  operationId: DeleteApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}\n  method: get\n  operationId: GetApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{ApplicationId}\n  method: patch\n  operationId: UpdateApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}/changesets\n  method: post\n  operationId: CreateCloudFormationChangeSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}/templates\n  method: post\n  operationId: CreateCloudFormationTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}/templates/{TemplateId}\n  method: get\n  operationId: GetCloudFormationTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{ApplicationId}/dependencies\n  method: get\n  operationId: ListApplicationDependencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{ApplicationId}/unshare\n  method: post\n  operationId: UnshareApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}/policy\n  method: get\n  operationId: GetApplicationPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{ApplicationId}/policy\n  method: put\n  operationId: PutApplicationPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}/versions/{SemanticVersion}\n  method: put\n  operationId: CreateApplicationVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{ApplicationId}/versions\n  method: get\n  operationId: ListApplicationVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-serverless-application-repository/agentic-access/amazon-serverless-application-repository-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Application Repository
- Amazon Web Services
- Lambda
- SAM
- Serverless
---
