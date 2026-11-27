---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 8
api_specs:
- filename: amazon-cloudhsm-hapg-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Hapg API
  slug: amazon-cloudhsm-hapg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-hapg-api-openapi.yml
- filename: amazon-cloudhsm-hsm-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Hsm API
  slug: amazon-cloudhsm-hsm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-hsm-api-openapi.yml
- filename: amazon-cloudhsm-luna-client-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Luna Client API
  slug: amazon-cloudhsm-luna-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-luna-client-api-openapi.yml
- filename: amazon-cloudhsm-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Operations API
  slug: amazon-cloudhsm-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-operations-api-openapi.yml
- filename: amazon-cloudhsm-tag-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Tag API
  slug: amazon-cloudhsm-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-tag-api-openapi.yml
- filename: amazon-cloudhsm-backup-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Backup API
  slug: amazon-cloudhsm-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-backup-api-openapi.yml
- filename: amazon-cloudhsm-cluster-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Cluster API
  slug: amazon-cloudhsm-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-cluster-api-openapi.yml
- filename: amazon-cloudhsm-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Resource Policy API
  slug: amazon-cloudhsm-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-resource-policy-api-openapi.yml
consequence_counts:
  read: 8
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon CloudHSM Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'Amazon CloudHSM exposes 36 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 28 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon CloudHSM
provider_slug: amazon-cloudhsm
slug: amazon-cloudhsm-agentic-access
source_filename: amazon-cloudhsm-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/amazon-cloudhsm-backup-api-openapi.yml, openapi/amazon-cloudhsm-cluster-api-openapi.yml,\n  openapi/amazon-cloudhsm-hapg-api-openapi.yml, openapi/amazon-cloudhsm-hsm-api-openapi.yml,\n  openapi/amazon-cloudhsm-luna-client-api-openapi.yml, openapi/amazon-cloudhsm-operations-api-openapi.yml,\n  openapi/amazon-cloudhsm-resource-policy-api-openapi.yml, openapi/amazon-cloudhsm-tag-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 28\n    connected: 8\n  by_consequence:\n    write: 28\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /#DeleteBackup\n  method: post\n  operationId: DeleteBackup\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBackups\n  method: post\n  operationId: DescribeBackups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RestoreBackup\n  method: post\n  operationId: RestoreBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateCluster\n  method: post\n  operationId: CreateCluster\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCluster\n  method: post\n  operationId: DeleteCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeClusters\n  method: post\n  operationId: DescribeClusters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ModifyCluster\n\
  \  method: post\n  operationId: ModifyCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateHapg\n  method: post\n  operationId: CreateHapg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteHapg\n  method: post\n  operationId: DeleteHapg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#DescribeHapg\n  method: post\n  operationId: DescribeHapg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListHapgs\n  method: post\n  operationId: ListHapgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyHapg\n  method: post\n  operationId: ModifyHapg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateHsm\n  method: post\n  operationId: CreateHsm\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteHsm\n  method: post\n  operationId: DeleteHsm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeHsm\n  method: post\n  operationId: DescribeHsm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListHsms\n  method: post\n  operationId: ListHsms\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyHsm\n  method: post\n  operationId: ModifyHsm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateLunaClient\n  method: post\n  operationId: CreateLunaClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteLunaClient\n  method: post\n  operationId: DeleteLunaClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeLunaClient\n  method: post\n  operationId: DescribeLunaClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListLunaClients\n  method: post\n  operationId: ListLunaClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyLunaClient\n  method: post\n  operationId: ModifyLunaClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CopyBackupToRegion\n  method: post\n  operationId: CopyBackupToRegion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#InitializeCluster\n  method: post\n  operationId: InitializeCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetConfig\n  method: post\n  operationId: GetConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /#ListAvailableZones\n  method: post\n  operationId: ListAvailableZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ModifyBackupAttributes\n  method: post\n  operationId: ModifyBackupAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId:\
  \ UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteResourcePolicy\n  method: post\n  operationId: DeleteResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetResourcePolicy\n  method: post\n  operationId: GetResourcePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutResourcePolicy\n  method: post\n  operationId: PutResourcePolicy\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AddTagsToResource\n  method: post\n  operationId: AddTagsToResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RemoveTagsFromResource\n  method: post\n  operationId: RemoveTagsFromResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTags\n  method: post\n  operationId: ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudhsm/agentic-access/amazon-cloudhsm-agentic-access.yml
summary_line: 36 operations · 28 acting
tags:
- Amazon Web Services
- CloudHSM
- Security
- Cryptography
- HSM
- Compliance
---
