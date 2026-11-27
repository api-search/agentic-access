---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 11
api_specs:
- filename: amazon-efs-mount-targets-api-openapi.yml
  format: yaml
  label: Amazon EFS Mount Targets API
  slug: amazon-efs-mount-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-mount-targets-api-openapi.yml
- filename: amazon-efs-filesystems-api-openapi.yml
  format: yaml
  label: Amazon EFS Filesystems API
  slug: amazon-efs-filesystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-filesystems-api-openapi.yml
- filename: amazon-efs-access-points-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Access Points API
  slug: amazon-efs-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-access-points-api-openapi.yml
- filename: amazon-efs-operations-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Operations API
  slug: amazon-efs-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-operations-api-openapi.yml
- filename: amazon-efs-policy-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Policy API
  slug: amazon-efs-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-policy-api-openapi.yml
- filename: amazon-efs-resource-tags-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Resource Tags API
  slug: amazon-efs-resource-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-resource-tags-api-openapi.yml
consequence_counts:
  read: 11
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon EFS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Amazon EFS exposes 31 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon EFS
provider_slug: amazon-efs
slug: amazon-efs-agentic-access
source_filename: amazon-efs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-efs-access-points-api-openapi.yml, openapi/amazon-efs-filesystems-api-openapi.yml,\n  openapi/amazon-efs-mount-targets-api-openapi.yml, openapi/amazon-efs-operations-api-openapi.yml,\n  openapi/amazon-efs-policy-api-openapi.yml, openapi/amazon-efs-resource-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 20\n    connected: 11\n  by_consequence:\n    write: 20\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /2015-02-01/access-points\n  method: post\n  operationId: CreateAccessPoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/access-points\n  method: get\n  operationId: DescribeAccessPoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/access-points/{AccessPointId}\n  method: delete\n  operationId: DeleteAccessPoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems\n  method: post\n  operationId: CreateFileSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems\n  method: get\n  operationId: DescribeFileSystems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/file-systems/{FileSystemId}\n  method: delete\n  operationId: DeleteFileSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{FileSystemId}\n  method: put\n  operationId: UpdateFileSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/replication-configurations\n  method: get\n  operationId: DescribeReplicationConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/mount-targets\n  method: post\n  operationId: CreateMountTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/mount-targets\n  method: get\n  operationId: DescribeMountTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/mount-targets/{MountTargetId}\n\
  \  method: delete\n  operationId: DeleteMountTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{SourceFileSystemId}/replication-configuration\n  method: post\n  operationId: CreateReplicationConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{SourceFileSystemId}/replication-configuration\n  method: delete\n  operationId: DeleteReplicationConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/create-tags/{FileSystemId}\n  method: post\n  operationId: CreateTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/delete-tags/{FileSystemId}\n  method: post\n  operationId: DeleteTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/account-preferences\n  method: get\n  operationId: DescribeAccountPreferences\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/account-preferences\n  method: put\n  operationId: PutAccountPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{FileSystemId}/backup-policy\n  method: get\n  operationId: DescribeBackupPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/file-systems/{FileSystemId}/backup-policy\n  method: put\n  operationId: PutBackupPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{FileSystemId}/lifecycle-configuration\n  method: get\n  operationId: DescribeLifecycleConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/file-systems/{FileSystemId}/lifecycle-configuration\n  method: put\n  operationId: PutLifecycleConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/mount-targets/{MountTargetId}/security-groups\n  method: get\n  operationId: DescribeMountTargetSecurityGroups\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/mount-targets/{MountTargetId}/security-groups\n  method: put\n  operationId: ModifyMountTargetSecurityGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/tags/{FileSystemId}\n  method: get\n  operationId: DescribeTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/file-systems/{FileSystemId}/protection\n  method: put\n  operationId: UpdateFileSystemProtection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{FileSystemId}/policy\n  method: delete\n  operationId: DeleteFileSystemPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/file-systems/{FileSystemId}/policy\n  method: get\n  operationId: DescribeFileSystemPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/file-systems/{FileSystemId}/policy\n  method: put\n  operationId: PutFileSystemPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/resource-tags/{ResourceId}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-02-01/resource-tags/{ResourceId}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-02-01/resource-tags/{ResourceId}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-efs/agentic-access/amazon-efs-agentic-access.yml
summary_line: 31 operations · 20 acting
tags:
- Amazon Web Services
- EFS
- Elastic File System
- File Storage
- NFS
- Serverless
- Storage
---
