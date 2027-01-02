---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 24
api_specs:
- filename: uploads-sh-files-api-openapi.yml
  format: yaml
  label: uploads.sh Files API
  slug: uploads-sh-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-files-api-openapi.yml
- filename: uploads-sh-galleries-api-openapi.yml
  format: yaml
  label: uploads.sh Galleries API
  slug: uploads-sh-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-galleries-api-openapi.yml
- filename: uploads-sh-github-api-openapi.yml
  format: yaml
  label: uploads.sh GitHub API
  slug: uploads-sh-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-github-api-openapi.yml
- filename: uploads-sh-live-links-api-openapi.yml
  format: yaml
  label: uploads.sh Live links API
  slug: uploads-sh-live-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-live-links-api-openapi.yml
- filename: uploads-sh-maintenance-api-openapi.yml
  format: yaml
  label: uploads.sh Maintenance API
  slug: uploads-sh-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-maintenance-api-openapi.yml
- filename: uploads-sh-public-api-openapi.yml
  format: yaml
  label: uploads.sh Public API
  slug: uploads-sh-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-public-api-openapi.yml
- filename: uploads-sh-review-api-openapi.yml
  format: yaml
  label: uploads.sh Review API
  slug: uploads-sh-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-review-api-openapi.yml
- filename: uploads-sh-usage-api-openapi.yml
  format: yaml
  label: uploads.sh Usage API
  slug: uploads-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-usage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 24
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: uploads.sh Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/workspaces/{workspace}/galleries/{galleryId}/items/order
operation_count: 44
overview: 'uploads.sh exposes 44 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 19 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: uploads.sh
provider_slug: uploads-sh
slug: uploads-sh-agentic-access
source_filename: uploads-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/uploads-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 24\n    acting: 20\n  by_consequence:\n    read: 24\n    write: 19\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /public/feeds/{feedId}\n  method: get\n  operationId: getPublicFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/galleries/{galleryId}\n  method: get\n  operationId: getPublicGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/workspaces/{workspace}/files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/search\n  method: get\n  operationId: searchFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/facets\n  method: get\n  operationId: listFileFacets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/sign\n  method: post\n  operationId: signFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/files/by-path\n  method: get\n  operationId: listFilesByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/file-url\n  method: get\n  operationId: getFileUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/visibility\n  method: patch\n  operationId: setFileVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/files/held\n  method: get\n  operationId: listHeldFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/held/download\n  method: get\n  operationId: downloadHeldFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/approve\n  method: post\n  operationId: approveHeldFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/files/hold\n  method: post\n  operationId: holdFileAgain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/files/review\n  method: get\n  operationId: getFileReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/{key}\n  method: put\n  operationId: putFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/files/{key}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/files/{key}\n  method: patch\n  operationId: patchFileMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/files/{key}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - files:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/usage/reconcile\n  method: post\n  operationId: reconcileUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/usage/purge-expired\n  method: post\n  operationId: purgeExpiredFiles\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries\n  method: post\n  operationId: createGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries\n  method: get\n  operationId: listGalleries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/galleries/by-reference\n\
  \  method: get\n  operationId: findGalleriesByReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}\n  method: get\n  operationId: getGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}\n  method: patch\n  operationId: updateGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}\n  method: delete\n \
  \ operationId: deleteGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}/items\n  method: post\n  operationId: addGalleryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}/items/order\n  method: put\n  operationId: reorderGalleryItems\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - files:write\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}/items/{itemId}\n  method: delete\n  operationId: removeGalleryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}/external-references\n  method: get\n  operationId: listGalleryReferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}/external-references\n\
  \  method: post\n  operationId: addGalleryReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/feeds\n  method: post\n  operationId: createFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/feeds\n  method: get\n  operationId: listFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/workspaces/{workspace}/feeds/{feedId}\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/feeds/{feedId}\n  method: delete\n  operationId: deleteFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/galleries/{galleryId}/external-references/{referenceId}\n  method: delete\n  operationId: removeGalleryReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace}/pulls\n  method: get\n  operationId: listPulls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/repos\n  method: get\n  operationId: listRepos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/scope/{owner}/{repo}/files\n  method: get\n  operationId: listScopeFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - files:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace}/github/comment\n  method:\
  \ post\n  operationId: syncGithubComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/files/{workspace}/{key}\n  method: get\n  operationId: getPublicFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/galleries/{galleryId}/items/{itemId}/download\n  method: get\n  operationId: downloadPublicGalleryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/feeds/{feedId}/items/{itemId}\n  method: get\n  operationId: getPublicFeedItem\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/uploads-sh/agentic-access/uploads-sh-agentic-access.yml
summary_line: 44 operations · 20 acting
tags:
- Company
- Developer Tools
- CI
- Automation
- Screenshots
---
