---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: microsoft-onedrive-drives-drive-actions-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive.Actions API
  slug: microsoft-onedrive-drives-drive-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-drive-actions-api-openapi.yml
- filename: microsoft-onedrive-drives-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive API
  slug: microsoft-onedrive-drives-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-drive-api-openapi.yml
- filename: microsoft-onedrive-drives-drive-functions-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive.Functions API
  slug: microsoft-onedrive-drives-drive-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-drive-functions-api-openapi.yml
- filename: microsoft-onedrive-drives-driveitem-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive Item API
  slug: microsoft-onedrive-drives-driveitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-driveitem-api-openapi.yml
- filename: microsoft-onedrive-drives-list-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.list API
  slug: microsoft-onedrive-drives-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-list-api-openapi.yml
- filename: microsoft-onedrive-drives-user-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.user API
  slug: microsoft-onedrive-drives-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-user-api-openapi.yml
- filename: microsoft-onedrive-groups-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Groups.drive API
  slug: microsoft-onedrive-groups-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-groups-drive-api-openapi.yml
- filename: microsoft-onedrive-groups-site-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Groups.site API
  slug: microsoft-onedrive-groups-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-groups-site-api-openapi.yml
- filename: microsoft-onedrive-me-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Me.drive API
  slug: microsoft-onedrive-me-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-me-drive-api-openapi.yml
- filename: microsoft-onedrive-sites-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Sites.drive API
  slug: microsoft-onedrive-sites-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-sites-drive-api-openapi.yml
- filename: microsoft-onedrive-users-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Users.drive API
  slug: microsoft-onedrive-users-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-users-drive-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft OneDrive Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /drives/{driveId}/items/{itemId}/invite
operation_count: 18
overview: 'Microsoft OneDrive exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft OneDrive
provider_slug: microsoft-onedrive
slug: microsoft-onedrive-agentic-access
source_filename: microsoft-onedrive-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-onedrive-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 11\n    acting: 7\n  by_consequence:\n    read: 11\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me/drive\n  method: get\n  operationId: getMyDrive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/drives\n  method: get\n  operationId: listMyDrives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}\n\
  \  method: get\n  operationId: getDrive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}/root\n  method: get\n  operationId: getDriveRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}/root/children\n  method: get\n  operationId: listDriveRootChildren\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}/items/{itemId}\n  method: get\n  operationId: getDriveItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}/items/{itemId}\n  method: patch\n  operationId: updateDriveItem\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}\n  method: delete\n  operationId: deleteDriveItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}/children\n  method: get\n  operationId: listDriveItemChildren\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}/items/{itemId}/children\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}/content\n  method: get\n  operationId: downloadDriveItemContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drives/{driveId}/items/{itemId}/content\n  method: put\n  operationId: uploadDriveItemContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}/copy\n  method: post\n  operationId: copyDriveItem\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}/createLink\n  method: post\n  operationId: createSharingLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}/invite\n  method: post\n  operationId: inviteToDriveItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /drives/{driveId}/items/{itemId}/permissions\n  method: get\n  operationId: listDriveItemPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shares/{shareId}\n  method: get\n  operationId: getSharedItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/drive\n  method: get\n  operationId: getSiteDrive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/microsoft-onedrive/agentic-access/microsoft-onedrive-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Cloud Storage
- File Storage
- File
- Microsoft
- Microsoft 365
---
