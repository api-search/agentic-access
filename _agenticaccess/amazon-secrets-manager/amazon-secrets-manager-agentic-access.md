---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 5
api_specs:
- filename: amazon-secrets-manager-passwords-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Passwords API
  slug: amazon-secrets-manager-passwords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-passwords-api-openapi.yml
- filename: amazon-secrets-manager-rotation-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Rotation API
  slug: amazon-secrets-manager-rotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-rotation-api-openapi.yml
- filename: amazon-secrets-manager-secrets-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets API
  slug: amazon-secrets-manager-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-secrets-api-openapi.yml
- filename: amazon-secrets-manager-amazon-secrets-manager-api-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Amazon Secrets Manager API
  slug: amazon-secrets-manager-amazon-secrets-manager-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-amazon-secrets-manager-api-api-openapi.yml
- filename: amazon-secrets-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets Manager Operations API
  slug: amazon-secrets-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-operations-api-openapi.yml
- filename: amazon-secrets-manager-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets Manager Resource Policy API
  slug: amazon-secrets-manager-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-resource-policy-api-openapi.yml
- filename: amazon-secrets-manager-secret-value-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets Manager Secret Value API
  slug: amazon-secrets-manager-secret-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-secret-value-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Secrets Manager Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopReplicationToReplica
operation_count: 24
overview: 'Amazon Secrets Manager exposes 24 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 18 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Secrets Manager
provider_slug: amazon-secrets-manager
slug: amazon-secrets-manager-agentic-access
source_filename: amazon-secrets-manager-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-secrets-manager-amazon-secrets-manager-api-api-openapi.yml, openapi/amazon-secrets-manager-operations-api-openapi.yml,\n  openapi/amazon-secrets-manager-passwords-api-openapi.yml, openapi/amazon-secrets-manager-resource-policy-api-openapi.yml,\n  openapi/amazon-secrets-manager-rotation-api-openapi.yml, openapi/amazon-secrets-manager-secret-value-api-openapi.yml,\n  openapi/amazon-secrets-manager-secrets-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 19\n    connected: 5\n  by_consequence:\n    write: 18\n    read: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#TagResource\n  method: post\n\
  \  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CancelRotateSecret\n  method: post\n  operationId: CancelRotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /#ListSecretVersionIds\n  method: post\n  operationId: ListSecretVersionIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RemoveRegionsFromReplication\n  method: post\n  operationId: RemoveRegionsFromReplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopReplicationToReplica\n  method: post\n  operationId: StopReplicationToReplica\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /#UpdateSecretVersionStage\n  method: post\n  operationId: UpdateSecretVersionStage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRandomPassword\n  method: post\n  operationId: GetRandomPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteResourcePolicy\n  method: post\n  operationId: DeleteResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetResourcePolicy\n  method: post\n  operationId: GetResourcePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutResourcePolicy\n  method: post\n  operationId: PutResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ValidateResourcePolicy\n  method: post\n  operationId: ValidateResourcePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RotateSecret\n  method: post\n  operationId: RotateSecret\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchGetSecretValue\n  method: post\n  operationId: BatchGetSecretValue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetSecretValue\n  method: post\n  operationId: GetSecretValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutSecretValue\n  method: post\n  operationId: PutSecretValue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSecret\n  method: post\n  operationId: CreateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSecret\n  method: post\n  operationId: DeleteSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSecret\n  method: post\n  operationId: DescribeSecret\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSecrets\n  method: post\n  operationId: ListSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ReplicateSecretToRegions\n  method: post\n  operationId: ReplicateSecretToRegions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RestoreSecret\n  method: post\n  operationId: RestoreSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RotateSecret\n  method: post\n  operationId: RotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateSecret\n  method: post\n  operationId: UpdateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-secrets-manager/agentic-access/amazon-secrets-manager-agentic-access.yml
summary_line: 24 operations · 19 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Configuration
- Credentials
- Rotation
- Secrets
- Security
---
