---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 1
api_specs:
- filename: amazon-fsx-filesystems-api-openapi.yml
  format: yaml
  label: Amazon FSx Filesystems API
  slug: amazon-fsx-filesystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-filesystems-api-openapi.yml
- filename: amazon-fsx-backup-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Backup API
  slug: amazon-fsx-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-backup-api-openapi.yml
- filename: amazon-fsx-data-repository-association-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Data Repository Association API
  slug: amazon-fsx-data-repository-association-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-data-repository-association-api-openapi.yml
- filename: amazon-fsx-data-repository-task-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Data Repository Task API
  slug: amazon-fsx-data-repository-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-data-repository-task-api-openapi.yml
- filename: amazon-fsx-file-cache-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx File Cache API
  slug: amazon-fsx-file-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-file-cache-api-openapi.yml
- filename: amazon-fsx-file-system-aliase-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx File System Aliase API
  slug: amazon-fsx-file-system-aliase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-file-system-aliase-api-openapi.yml
- filename: amazon-fsx-operations-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Operations API
  slug: amazon-fsx-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-operations-api-openapi.yml
- filename: amazon-fsx-snapshot-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Snapshot API
  slug: amazon-fsx-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-snapshot-api-openapi.yml
- filename: amazon-fsx-storage-virtual-machine-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Storage Virtual Machine API
  slug: amazon-fsx-storage-virtual-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-storage-virtual-machine-api-openapi.yml
- filename: amazon-fsx-volume-api-openapi.yml
  format: yaml
  label: Amazon FSx Fsx Volume API
  slug: amazon-fsx-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fsx/openapi/amazon-fsx-volume-api-openapi.yml
consequence_counts:
  read: 1
  write: 47
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon FSx Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 48
overview: 'Amazon FSx exposes 48 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 47 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon FSx
provider_slug: amazon-fsx
slug: amazon-fsx-agentic-access
source_filename: amazon-fsx-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-fsx-backup-api-openapi.yml, openapi/amazon-fsx-data-repository-association-api-openapi.yml,\n  openapi/amazon-fsx-data-repository-task-api-openapi.yml, openapi/amazon-fsx-file-cache-api-openapi.yml,\n  openapi/amazon-fsx-file-system-aliase-api-openapi.yml, openapi/amazon-fsx-filesystems-api-openapi.yml,\n  openapi/amazon-fsx-operations-api-openapi.yml, openapi/amazon-fsx-snapshot-api-openapi.yml,\n  openapi/amazon-fsx-storage-virtual-machine-api-openapi.yml, openapi/amazon-fsx-volume-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    acting: 47\n    connected: 1\n  by_consequence:\n    write: 47\n    read: 1\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /#CreateBackup\n  method: post\n  operationId: CreateBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteBackup\n  method: post\n  operationId: DeleteBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBackups\n  method: post\n  operationId: DescribeBackups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDataRepositoryAssociation\n  method: post\n  operationId: CreateDataRepositoryAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDataRepositoryAssociation\n  method: post\n  operationId: DeleteDataRepositoryAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDataRepositoryAssociations\n  method: post\n  operationId: DescribeDataRepositoryAssociations\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateDataRepositoryAssociation\n  method: post\n  operationId: UpdateDataRepositoryAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CancelDataRepositoryTask\n  method: post\n  operationId: CancelDataRepositoryTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDataRepositoryTask\n\
  \  method: post\n  operationId: CreateDataRepositoryTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDataRepositoryTasks\n  method: post\n  operationId: DescribeDataRepositoryTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateFileCache\n  method: post\n  operationId: CreateFileCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteFileCache\n  method: post\n  operationId: DeleteFileCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeFileCaches\n  method: post\n  operationId: DescribeFileCaches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateFileCache\n  method: post\n  operationId: UpdateFileCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateFileSystemAliases\n  method: post\n  operationId: AssociateFileSystemAliases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeFileSystemAliases\n  method: post\n  operationId: DescribeFileSystemAliases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateFileSystemAliases\n  method: post\n  operationId: DisassociateFileSystemAliases\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateFileSystem\n  method: post\n  operationId: CreateFileSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateFileSystemFromBackup\n  method: post\n  operationId: CreateFileSystemFromBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteFileSystem\n  method:\
  \ post\n  operationId: DeleteFileSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeFileSystems\n  method: post\n  operationId: DescribeFileSystems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateFileSystem\n  method: post\n  operationId: UpdateFileSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#CopyBackup\n  method: post\n  operationId: CopyBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CopySnapshotAndUpdateVolume\n  method: post\n  operationId: CopySnapshotAndUpdateVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateAndAttachS3AccessPoint\n  method: post\n  operationId: CreateAndAttachS3AccessPoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DetachAndDeleteS3AccessPoint\n  method: post\n  operationId: DetachAndDeleteS3AccessPoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ReleaseFileSystemNfsV3Locks\n  method: post\n  operationId: ReleaseFileSystemNfsV3Locks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeS3AccessPointAttachments\n  method: post\n  operationId: DescribeS3AccessPointAttachments\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSharedVpcConfiguration\n  method: post\n  operationId: DescribeSharedVpcConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateSharedVpcConfiguration\n  method: post\n  operationId: UpdateSharedVpcConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartMisconfiguredStateRecovery\n  method: post\n  operationId: StartMisconfiguredStateRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n\
  \  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSnapshot\n  method: post\n  operationId: CreateSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSnapshot\n  method: post\n  operationId: DeleteSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#DescribeSnapshots\n  method: post\n  operationId: DescribeSnapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateSnapshot\n  method: post\n  operationId: UpdateSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateStorageVirtualMachine\n  method: post\n  operationId: CreateStorageVirtualMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteStorageVirtualMachine\n  method: post\n  operationId: DeleteStorageVirtualMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeStorageVirtualMachines\n  method: post\n  operationId: DescribeStorageVirtualMachines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateStorageVirtualMachine\n  method: post\n  operationId: UpdateStorageVirtualMachine\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateVolume\n  method: post\n  operationId: CreateVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateVolumeFromBackup\n  method: post\n  operationId: CreateVolumeFromBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteVolume\n  method: post\n  operationId: DeleteVolume\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeVolumes\n  method: post\n  operationId: DescribeVolumes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RestoreVolumeFromSnapshot\n  method: post\n  operationId: RestoreVolumeFromSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateVolume\n\
  \  method: post\n  operationId: UpdateVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-fsx/agentic-access/amazon-fsx-agentic-access.yml
summary_line: 48 operations · 47 acting
tags:
- Amazon Web Services
- Filesystem
- Lustre
- NetApp
- OpenZFS
- Storage
- Windows
---
