---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 11
api_specs:
- filename: lightroom-album-assets-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Album Assets API
  slug: lightroom-album-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-album-assets-api-openapi.yml
- filename: lightroom-albums-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Albums API
  slug: lightroom-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-albums-api-openapi.yml
- filename: lightroom-assets-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Assets API
  slug: lightroom-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-assets-api-openapi.yml
- filename: lightroom-auto-straighten-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Auto Straighten API
  slug: lightroom-auto-straighten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-auto-straighten-api-openapi.yml
- filename: lightroom-auto-tone-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Auto Tone API
  slug: lightroom-auto-tone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-auto-tone-api-openapi.yml
- filename: lightroom-catalog-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Catalog API
  slug: lightroom-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-catalog-api-openapi.yml
- filename: lightroom-edit-image-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Edit Image API
  slug: lightroom-edit-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-edit-image-api-openapi.yml
- filename: lightroom-health-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Health API
  slug: lightroom-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-health-api-openapi.yml
- filename: lightroom-presets-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Presets API
  slug: lightroom-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-presets-api-openapi.yml
- filename: lightroom-renditions-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Renditions API
  slug: lightroom-renditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-renditions-api-openapi.yml
consequence_counts:
  read: 11
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adobe Lightroom Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Adobe Lightroom exposes 23 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adobe Lightroom
provider_slug: lightroom
slug: lightroom-agentic-access
source_filename: lightroom-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lightroom-album-assets-api-openapi.yml, openapi/lightroom-albums-api-openapi.yml,\n  openapi/lightroom-assets-api-openapi.yml, openapi/lightroom-auto-straighten-api-openapi.yml,\n  openapi/lightroom-auto-tone-api-openapi.yml, openapi/lightroom-catalog-api-openapi.yml, openapi/lightroom-edit-image-api-openapi.yml,\n  openapi/lightroom-health-api-openapi.yml, openapi/lightroom-presets-api-openapi.yml, openapi/lightroom-renditions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 11\n    acting: 12\n  by_consequence:\n    read: 11\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /catalogs/{catalog_id}/albums/{album_id}/assets\n\
  \  method: get\n  operationId: listAlbumAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}/assets\n  method: put\n  operationId: addAssetsToAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}/assets/{asset_id}\n  method: delete\n  operationId: removeAssetFromAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums\n  method: get\n  operationId: listAlbums\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}\n  method: get\n  operationId: getAlbum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}\n  method: put\n  operationId: createOrUpdateAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n\
  \    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}\n  method: delete\n  operationId: deleteAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}/assets\n  method: get\n  operationId: listAlbumAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/albums/{album_id}/assets\n  method: put\n  operationId: addAssetsToAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/assets\n  method: get\n  operationId: listCatalogAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/assets/{asset_id}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/assets/{asset_id}\n  method: put\n  operationId: createRevisionForAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/assets/{asset_id}/master\n  method: put\n  operationId: uploadMasterAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/assets/{asset_id}/xmp/develop\n  method: get\n  operationId: getAssetDevelopXmp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}/assets/{asset_id}/xmp/develop\n  method: put\n  operationId: putAssetDevelopXmp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - lr_partner_apis\n- path: /lrService/autoStraighten\n  method: post\n  operationId: autoStraighten\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - firefly_api\n- path: /lrService/autoTone\n  method: post\n  operationId: autoTone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - firefly_api\n- path: /catalog\n  method:\
  \ get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /catalogs/{catalog_id}\n  method: get\n  operationId: getCatalogById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /lrService/edit\n  method: post\n  operationId: editImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - firefly_api\n- path: /health\n  method: get\n  operationId: getHealthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n- path: /lrService/presets\n  method: post\n  operationId: applyPresets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - firefly_api\n- path: /catalogs/{catalog_id}/assets/{asset_id}/renditions/{rendition_type}\n  method: get\n  operationId: getAssetRendition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - lr_partner_apis\n"
source_yaml_url: https://artifacts.apis.io/lightroom/agentic-access/lightroom-agentic-access.yml
summary_line: 23 operations · 12 acting
tags:
- Cloud Storage
- Image Editing
- Metadata
- Photo Management
- Photography
---
