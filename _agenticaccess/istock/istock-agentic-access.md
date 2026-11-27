---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 44
api_specs:
- filename: istock-countries-api-openapi.yml
  format: yaml
  label: iStock Countries API
  slug: istock-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-countries-api-openapi.yml
- filename: istock-downloads-api-openapi.yml
  format: yaml
  label: iStock Downloads API
  slug: istock-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-downloads-api-openapi.yml
- filename: istock-images-api-openapi.yml
  format: yaml
  label: iStock Images API
  slug: istock-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-images-api-openapi.yml
- filename: istock-search-api-openapi.yml
  format: yaml
  label: iStock Search API
  slug: istock-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-search-api-openapi.yml
- filename: istock-videos-api-openapi.yml
  format: yaml
  label: iStock Videos API
  slug: istock-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-videos-api-openapi.yml
- filename: istock-affiliatesearch-api-openapi.yml
  format: yaml
  label: iStock Affiliate Search API
  slug: istock-affiliatesearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-affiliatesearch-api-openapi.yml
- filename: istock-aigenerator-api-openapi.yml
  format: yaml
  label: iStock AI Generator API
  slug: istock-aigenerator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-aigenerator-api-openapi.yml
- filename: istock-artists-api-openapi.yml
  format: yaml
  label: iStock Artists API
  slug: istock-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-artists-api-openapi.yml
- filename: istock-assetchanges-api-openapi.yml
  format: yaml
  label: iStock Asset Changes API
  slug: istock-assetchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-assetchanges-api-openapi.yml
- filename: istock-assetlicensing-api-openapi.yml
  format: yaml
  label: iStock Asset Licensing API
  slug: istock-assetlicensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-assetlicensing-api-openapi.yml
- filename: istock-boards-api-openapi.yml
  format: yaml
  label: iStock Boards API
  slug: istock-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-boards-api-openapi.yml
- filename: istock-collections-api-openapi.yml
  format: yaml
  label: iStock Collections API
  slug: istock-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-collections-api-openapi.yml
- filename: istock-customers-api-openapi.yml
  format: yaml
  label: iStock Customers API
  slug: istock-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-customers-api-openapi.yml
- filename: istock-events-api-openapi.yml
  format: yaml
  label: iStock Events API
  slug: istock-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-events-api-openapi.yml
- filename: istock-imagematch-api-openapi.yml
  format: yaml
  label: iStock Image Match API
  slug: istock-imagematch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-imagematch-api-openapi.yml
- filename: istock-orders-api-openapi.yml
  format: yaml
  label: iStock Orders API
  slug: istock-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-orders-api-openapi.yml
- filename: istock-products-api-openapi.yml
  format: yaml
  label: iStock Products API
  slug: istock-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-products-api-openapi.yml
- filename: istock-purchases-api-openapi.yml
  format: yaml
  label: iStock Purchases API
  slug: istock-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-purchases-api-openapi.yml
- filename: istock-usage-api-openapi.yml
  format: yaml
  label: iStock Usage API
  slug: istock-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istock/openapi/istock-usage-api-openapi.yml
consequence_counts:
  read: 44
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: iStock Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 75
overview: 'iStock exposes 75 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read and 31 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: iStock
provider_slug: istock
slug: istock-agentic-access
source_filename: istock-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/istock-affiliatesearch-api-openapi.yml, openapi/istock-aigenerator-api-openapi.yml,\n  openapi/istock-artists-api-openapi.yml, openapi/istock-assetchanges-api-openapi.yml, openapi/istock-assetlicensing-api-openapi.yml,\n  openapi/istock-boards-api-openapi.yml, openapi/istock-collections-api-openapi.yml, openapi/istock-countries-api-openapi.yml,\n  openapi/istock-customers-api-openapi.yml, openapi/istock-downloads-api-openapi.yml, openapi/istock-events-api-openapi.yml,\n  openapi/istock-imagematch-api-openapi.yml, openapi/istock-images-api-openapi.yml, openapi/istock-orders-api-openapi.yml,\n  openapi/istock-products-api-openapi.yml, openapi/istock-purchases-api-openapi.yml, openapi/istock-search-api-openapi.yml,\n  openapi/istock-usage-api-openapi.yml, openapi/istock-videos-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting\
  \ point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n    connected: 44\n    acting: 31\n  by_consequence:\n    read: 44\n    write: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/affiliates/search/images\n  method: get\n  operationId: getV3AffiliatesSearchImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/affiliates/search/videos\n  method: get\n  operationId: getV3AffiliatesSearchVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/image-generations\n  method: post\n  operationId: postV3AiImageGenerations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/{generationRequestId}\n  method: get\n  operationId: getV3AiImageGenerationsByGenerationRequestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/image-generations/{generationRequestId}/images/{index}/variations\n  method: post\n  operationId: postV3AiImageGenerationsByGenerationRequestIdImagesByIndexVariations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/file-registrations\n  method: post\n  operationId: postV3AiFileRegistrations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/file-registrations\n  method: get\n  operationId: getV3AiFileRegistrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/file-registrations/{fileRegistrationId}\n  method: get\n  operationId: getV3AiFileRegistrationsByFileRegistrationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/file-registrations/{fileRegistrationId}\n  method: delete\n  operationId: deleteV3AiFileRegistrationsByFileRegistrationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/refine\n  method: post\n  operationId: postV3AiImageGenerationsRefine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/extend\n  method: post\n  operationId: postV3AiImageGenerationsExtend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/background-removal\n  method: post\n  operationId: postV3AiImageGenerationsBackgroundRemoval\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/background-replacement\n  method: post\n  operationId: postV3AiImageGenerationsBackgroundReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/influence-color-by-image\n  method: post\n  operationId: postV3AiImageGenerationsInfluenceColorByImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/influence-composition-by-image\n  method: post\n  operationId: postV3AiImageGenerationsInfluenceCompositionByImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/background-generations\n  method: post\n  operationId: postV3AiImageGenerationsBackgroundGenerations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/generation-history\n  method: get\n  operationId: getV3AiGenerationHistory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/generation-history/{generationRequestId}\n  method: get\n  operationId: getV3AiGenerationHistoryByGenerationRequestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/image-generations/{generationRequestId}/images/{index}/download-sizes\n  method: get\n  operationId: getV3AiImageGenerationsByGenerationRequestIdImagesByIndexDownloadSizes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/image-generations/{generationRequestId}/images/{index}/download\n  method: put\n  operationId: putV3AiImageGenerationsByGenerationRequestIdImagesByIndexDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/image-generations/{generationRequestId}/images/{index}/download\n  method: get\n  operationId: getV3AiImageGenerationsByGenerationRequestIdImagesByIndexDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ai/redownloads\n  method: post\n  operationId: postV3AiRedownloads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ai/enhance-prompt\n  method: post\n  operationId: postV3AiEnhancePrompt\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/artists/images\n  method: get\n  operationId: getV3ArtistsImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/artists/videos\n  method: get\n  operationId: getV3ArtistsVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/asset-changes/change-sets\n  method: put\n  operationId: putV3AssetChangesChangeSets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v3/asset-changes/change-sets/{change-set-id}\n  method: delete\n  operationId: deleteV3AssetChangesChangeSetsByChangeSetId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/asset-changes/channels\n  method: get\n  operationId: getV3AssetChangesChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/asset-licensing/{assetId}\n  method: post\n  operationId: postV3AssetLicensingByAssetId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards\n  method: get\n  operationId: getV3Boards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/boards\n  method: post\n  operationId: postV3Boards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}\n  method: get\n  operationId: getV3BoardsByBoardId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/boards/{board_id}\n  method: delete\n  operationId: deleteV3BoardsByBoardId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}\n  method: put\n  operationId: putV3BoardsByBoardId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/assets\n  method: put\n  operationId: putV3BoardsByBoardIdAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/assets\n  method: delete\n\
  \  operationId: deleteV3BoardsByBoardIdAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/assets/{asset_id}\n  method: put\n  operationId: putV3BoardsByBoardIdAssetsByAssetId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/assets/{asset_id}\n  method: delete\n  operationId: deleteV3BoardsByBoardIdAssetsByAssetId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/assets/{asset_id}/comments\n  method: post\n  operationId: postV3BoardsByBoardIdAssetsByAssetIdComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/assets/{asset_id}/comments/{comment_id}\n  method: delete\n  operationId: deleteV3BoardsByBoardIdAssetsByAssetIdCommentsByCommentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/comments\n\
  \  method: get\n  operationId: getV3BoardsByBoardIdComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/boards/{board_id}/comments\n  method: post\n  operationId: postV3BoardsByBoardIdComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/boards/{board_id}/comments/{comment_id}\n  method: delete\n  operationId: deleteV3BoardsByBoardIdCommentsByCommentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v3/collections\n  method: get\n  operationId: getV3Collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/countries\n  method: get\n  operationId: getV3Countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/customers/current\n  method: get\n  operationId: getV3CustomersCurrent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/downloads\n  method: get\n  operationId: getV3Downloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/downloads/images/{id}\n  method: post\n  operationId: postV3DownloadsImagesById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/downloads/videos/{id}\n  method: post\n  operationId: postV3DownloadsVideosById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/events\n  method: get\n  operationId: getV3Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/events/{id}\n  method: get\n  operationId: getV3EventsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/image-match/search\n  method: get\n  operationId: getV3ImageMatchSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/images\n  method: get\n  operationId: getV3Images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/images/{id}\n  method: get\n  operationId: getV3ImagesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/images/{id}/downloadhistory\n  method: get\n  operationId: getV3ImagesByIdDownloadhistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/images/{id}/same-series\n  method: get\n \
  \ operationId: getV3ImagesByIdSameSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/images/{id}/similar\n  method: get\n  operationId: getV3ImagesByIdSimilar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/orders/{id}\n  method: get\n  operationId: getV3OrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/products\n  method: get\n  operationId: getV3Products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/purchased-assets\n  method: get\n  operationId: getV3PurchasedAssets\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/events\n  method: get\n  operationId: getV3SearchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/images/creative\n  method: get\n  operationId: getV3SearchImagesCreative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/images/creative/by-image\n  method: get\n  operationId: getV3SearchImagesCreativeByImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/images/editorial\n  method: get\n  operationId: getV3SearchImagesEditorial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/search/videos/creative\n  method: get\n  operationId: getV3SearchVideosCreative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/videos/creative/by-image\n  method: get\n  operationId: getV3SearchVideosCreativeByImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/videos/editorial\n  method: get\n  operationId: getV3SearchVideosEditorial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/by-image/uploads/{file-name}\n  method: put\n  operationId: putV3SearchByImageUploadsByFileName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/search/images\n  method: get\n  operationId: getV3SearchImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/usage-batches/{id}\n  method: put\n  operationId: putV3UsageBatchesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/videos\n  method: get\n  operationId: getV3Videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/videos/{id}\n  method: get\n  operationId:\
  \ getV3VideosById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/videos/{id}/downloadhistory\n  method: get\n  operationId: getV3VideosByIdDownloadhistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/videos/{id}/same-series\n  method: get\n  operationId: getV3VideosByIdSameSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/videos/{id}/similar\n  method: get\n  operationId: getV3VideosByIdSimilar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/istock/agentic-access/istock-agentic-access.yml
summary_line: 75 operations · 31 acting
tags:
- Stock Media
- Image
- Video
- Illustrations
- Royalty-Free
- Getty
---
