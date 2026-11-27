---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 29
api_specs:
- filename: gcp-cloud-storage-anywherecaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Anywhere Caches API
  slug: gcp-cloud-storage-anywherecaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-anywherecaches-api-openapi.yml
- filename: gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Bucket Access Controls API
  slug: gcp-cloud-storage-bucketaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-buckets-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Buckets API
  slug: gcp-cloud-storage-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-buckets-api-openapi.yml
- filename: gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Default Object Access Controls API
  slug: gcp-cloud-storage-defaultobjectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-folders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Folders API
  slug: gcp-cloud-storage-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-folders-api-openapi.yml
- filename: gcp-cloud-storage-managedfolders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Managed Folders API
  slug: gcp-cloud-storage-managedfolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-managedfolders-api-openapi.yml
- filename: gcp-cloud-storage-notifications-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Notifications API
  slug: gcp-cloud-storage-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-notifications-api-openapi.yml
- filename: gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Object Access Controls API
  slug: gcp-cloud-storage-objectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-objects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Objects API
  slug: gcp-cloud-storage-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objects-api-openapi.yml
- filename: gcp-cloud-storage-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Operations API
  slug: gcp-cloud-storage-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-operations-api-openapi.yml
- filename: gcp-cloud-storage-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Projects API
  slug: gcp-cloud-storage-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-projects-api-openapi.yml
- filename: gcp-cloud-storage-rapidcaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Rapid Caches API
  slug: gcp-cloud-storage-rapidcaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-rapidcaches-api-openapi.yml
consequence_counts:
  read: 29
  safety-critical: 16
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 16
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Storage Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /b/{bucket}/acl
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /b/{bucket}/acl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /b/{bucket}/acl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /b/{bucket}/acl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /b/{bucket}/defaultObjectAcl
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /b/{bucket}/defaultObjectAcl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /b/{bucket}/defaultObjectAcl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /b/{bucket}/defaultObjectAcl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /b/{bucket}/o/{object}/acl
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /b/{bucket}/o/{object}/acl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /b/{bucket}/o/{object}/acl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /b/{bucket}/o/{object}/acl/{entity}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /channels/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}/resume
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storage/v1/b/{bucket}/rapidCaches/{rapidCacheId}/disable
operation_count: 78
overview: 'Google Cloud Storage exposes 78 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 33 write, and 16 safety-critical.


  16 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Storage
provider_slug: gcp-cloud-storage
slug: gcp-cloud-storage-agentic-access
source_filename: gcp-cloud-storage-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/_superseded/gcp-cloud-storage-anywherecaches-api-openapi.yml, openapi/_superseded/gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml,\n  openapi/_superseded/gcp-cloud-storage-buckets-api-openapi.yml, openapi/_superseded/gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml,\n  openapi/_superseded/gcp-cloud-storage-folders-api-openapi.yml, openapi/_superseded/gcp-cloud-storage-managedfolders-api-openapi.yml,\n  openapi/_superseded/gcp-cloud-storage-notifications-api-openapi.yml, openapi/_superseded/gcp-cloud-storage-objectaccesscontrols-api-openapi.yml,\n  openapi/_superseded/gcp-cloud-storage-objects-api-openapi.yml, openapi/_superseded/gcp-cloud-storage-operations-api-openapi.yml,\n  openapi/_superseded/gcp-cloud-storage-projects-api-openapi.yml, openapi/_superseded/gcp-cloud-storage-rapidcaches-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n\
  \  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 78\n  by_action_class:\n    acting: 49\n    connected: 29\n  by_consequence:\n    write: 33\n    read: 29\n    safety-critical: 16\n  human_in_the_loop_required: 16\noperations:\n- path: /storage/v1/b/{bucket}/anywhereCaches\n  method: post\n  operationId: storage.anywhereCaches.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/anywhereCaches\n  method:\
  \ get\n  operationId: storage.anywhereCaches.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}\n  method: patch\n  operationId: storage.anywhereCaches.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}\n  method: get\n  operationId: storage.anywhereCaches.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}/pause\n  method: post\n  operationId: storage.anywhereCaches.pause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n\
  \    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}/resume\n  method: post\n  operationId: storage.anywhereCaches.resume\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /storage/v1/b/{bucket}/anywhereCaches/{anywhereCacheId}/disable\n  method: post\n  operationId: storage.anywhereCaches.disable\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/acl\n  method: get\n  operationId: listBucketAccessControls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/acl\n  method: post\n  operationId: insertBucketAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/acl/{entity}\n  method: get\n  operationId: getBucketAccessControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/acl/{entity}\n  method: put\n  operationId: updateBucketAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/acl/{entity}\n  method: patch\n  operationId: patchBucketAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/acl/{entity}\n  method: delete\n  operationId: deleteBucketAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b\n  method: get\n  operationId: listBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b\n  method: post\n  operationId: insertBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}\n  method: get\n  operationId: getBucket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}\n  method: put\n  operationId: updateBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}\n  method: patch\n  operationId: patchBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}\n\
  \  method: delete\n  operationId: deleteBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/lockRetentionPolicy\n  method: post\n  operationId: lockBucketRetentionPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/iam\n  method: get\n  operationId: getBucketIamPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/iam\n  method: put\n  operationId: setBucketIamPolicy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/iam/testPermissions\n  method: get\n  operationId: testBucketIamPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/defaultObjectAcl\n  method: get\n  operationId: listDefaultObjectAccessControls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/defaultObjectAcl\n  method: post\n  operationId: insertDefaultObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/defaultObjectAcl/{entity}\n  method: get\n  operationId: getDefaultObjectAccessControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/defaultObjectAcl/{entity}\n  method: put\n  operationId: updateDefaultObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/defaultObjectAcl/{entity}\n  method: patch\n  operationId: patchDefaultObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/defaultObjectAcl/{entity}\n  method: delete\n  operationId: deleteDefaultObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /storage/v1/b/{bucket}/folders/{folder}\n  method: delete\n  operationId: storage.folders.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n\
  \    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/folders/{folder}\n  method: get\n  operationId: storage.folders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/folders/{folder}/deleteRecursive\n  method: post\n  operationId: storage.folders.deleteRecursive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/folders\n  method: post\n  operationId: storage.folders.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/folders\n\
  \  method: get\n  operationId: storage.folders.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/folders/{sourceFolder}/renameTo/folders/{destinationFolder}\n  method: post\n  operationId: storage.folders.rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/managedFolders/{managedFolder}\n  method: delete\n  operationId: storage.managedFolders.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/managedFolders/{managedFolder}\n  method: get\n  operationId: storage.managedFolders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/managedFolders/{managedFolder}\n  method: patch\n  operationId: storage.managedFolders.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/managedFolders/{managedFolder}/iam\n  method: get\n  operationId: storage.managedFolders.getIamPolicy\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/managedFolders/{managedFolder}/iam\n  method: put\n  operationId: storage.managedFolders.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /storage/v1/b/{bucket}/managedFolders\n  method: post\n  operationId: storage.managedFolders.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/managedFolders\n  method: get\n  operationId: storage.managedFolders.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n\
  \    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/managedFolders/{managedFolder}/iam/testPermissions\n  method: get\n  operationId: storage.managedFolders.testIamPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/notificationConfigs/{notification}\n  method: delete\n  operationId: storage.notifications.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/notificationConfigs/{notification}\n  method: get\n  operationId: storage.notifications.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/notificationConfigs\n  method: post\n  operationId: storage.notifications.insert\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/notificationConfigs\n  method: get\n  operationId: storage.notifications.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/o/{object}/acl\n  method: get\n  operationId: listObjectAccessControls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/o/{object}/acl\n  method: post\n  operationId: insertObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/o/{object}/acl/{entity}\n  method: get\n  operationId: getObjectAccessControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/o/{object}/acl/{entity}\n  method: put\n  operationId:\
  \ updateObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/o/{object}/acl/{entity}\n  method: patch\n  operationId: patchObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/o/{object}/acl/{entity}\n  method: delete\n  operationId: deleteObjectAccessControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /b/{bucket}/o\n  method: get\n  operationId: listObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/o/{object}\n  method: get\n  operationId: getObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b/{bucket}/o/{object}\n  method: put\n  operationId: updateObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/o/{object}\n  method:\
  \ patch\n  operationId: patchObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/o/{object}\n  method: delete\n  operationId: deleteObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/o/{object}/compose\n  method: post\n  operationId: composeObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /b/{bucket}/o/{object}/copyTo/b/{destinationBucket}/o/{destinationObject}\n  method: post\n  operationId: copyObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/o/{object}/rewriteTo/b/{destinationBucket}/o/{destinationObject}\n  method: post\n  operationId: rewriteObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b/{bucket}/o/watchAll\n  method: post\n  operationId: watchAllObjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/stop\n  method: post\n  operationId: stopChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /storage/v1/b/{bucket}/operations/{operationId}/cancel\n  method: post\n  operationId: storage.buckets.operations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/operations/{operationId}\n  method: get\n  operationId: storage.buckets.operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/b/{bucket}/operations/{operationId}/advanceRelocateBucket\n  method: post\n  operationId: storage.buckets.operations.advanceRelocateBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/b/{bucket}/operations\n  method: get\n  operationId: storage.buckets.operations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/projects/{projectId}/hmacKeys\n\
  \  method: post\n  operationId: storage.projects.hmacKeys.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/projects/{projectId}/hmacKeys\n  method: get\n  operationId: storage.projects.hmacKeys.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/projects/{projectId}/hmacKeys/{accessId}\n\
  \  method: delete\n  operationId: storage.projects.hmacKeys.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/v1/projects/{projectId}/hmacKeys/{accessId}\n  method: get\n  operationId: storage.projects.hmacKeys.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    - https://www.googleapis.com/auth/devstorage.full_control\n    - https://www.googleapis.com/auth/devstorage.read_only\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/v1/projects/{projectId}/hmacKeys/{accessId}\n  method: put\n  operationId: storage.projects.hmacKeys.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (35 KB total) ---\n# Full source: https://artifacts.apis.io/gcp-cloud-storage/agentic-access/gcp-cloud-storage-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/gcp-cloud-storage/agentic-access/gcp-cloud-storage-agentic-access.yml
summary_line: 78 operations · 49 acting · 16 human-in-the-loop
tags:
- Archival
- Backup
- Blob Storage
- Cloud Storage
- Data
- File Storage
- Google Cloud
- Object Storage
- Storage
---
