---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 19
api_specs:
- filename: nativeads-ai-assets-api-openapi.yml
  format: yaml
  label: NativeAds AI Assets API
  slug: nativeads-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-assets-api-openapi.yml
- filename: nativeads-ai-brand-dna-versions-api-openapi.yml
  format: yaml
  label: NativeAds AI Brand DNA Versions API
  slug: nativeads-ai-brand-dna-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-brand-dna-versions-api-openapi.yml
- filename: nativeads-ai-brands-api-openapi.yml
  format: yaml
  label: NativeAds AI Brands API
  slug: nativeads-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-brands-api-openapi.yml
- filename: nativeads-ai-environment-generations-api-openapi.yml
  format: yaml
  label: NativeAds AI Environment Generations API
  slug: nativeads-ai-environment-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-environment-generations-api-openapi.yml
- filename: nativeads-ai-image-to-video-prompt-enhancements-api-openapi.yml
  format: yaml
  label: NativeAds AI Image-to-Video Prompt Enhancements API
  slug: nativeads-ai-image-to-video-prompt-enhancements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-image-to-video-prompt-enhancements-api-openapi.yml
- filename: nativeads-ai-organizations-api-openapi.yml
  format: yaml
  label: NativeAds AI Organizations API
  slug: nativeads-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-organizations-api-openapi.yml
- filename: nativeads-ai-scene-forge-prompt-enhancements-api-openapi.yml
  format: yaml
  label: NativeAds AI Scene Forge Prompt Enhancements API
  slug: nativeads-ai-scene-forge-prompt-enhancements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-scene-forge-prompt-enhancements-api-openapi.yml
- filename: nativeads-ai-scene-forges-api-openapi.yml
  format: yaml
  label: NativeAds AI Scene Forges API
  slug: nativeads-ai-scene-forges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-scene-forges-api-openapi.yml
- filename: nativeads-ai-upscale-api-openapi.yml
  format: yaml
  label: NativeAds AI Upscale API
  slug: nativeads-ai-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-upscale-api-openapi.yml
- filename: nativeads-ai-url-asset-extraction-api-openapi.yml
  format: yaml
  label: NativeAds AI URL Asset Extraction API
  slug: nativeads-ai-url-asset-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-url-asset-extraction-api-openapi.yml
- filename: nativeads-ai-videogeneration-api-openapi.yml
  format: yaml
  label: NativeAds AI Video Generation API
  slug: nativeads-ai-videogeneration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-videogeneration-api-openapi.yml
consequence_counts:
  read: 19
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NativeAds AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'NativeAds AI exposes 41 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NativeAds AI
provider_slug: nativeads-ai
slug: nativeads-ai-agentic-access
source_filename: nativeads-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nativeads-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 22\n    connected: 19\n  by_consequence:\n    write: 22\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /assets/initiate-upload\n  method: post\n  operationId: initiateUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/confirm-upload\n  method: post\n  operationId: confirmUpload\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/cancel-upload/{uploadId}\n  method: post\n  operationId: cancelUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{assetId}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/extract-from-url\n  method: post\n  operationId: extractAssetsFromUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/extract-from-url/{extractionId}\n  method: get\n  operationId: getUrlExtraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/extract-from-url/{extractionId}\n  method: delete\n  operationId: deleteUrlExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/extract-from-url/{extractionId}/commit\n  method: post\n  operationId: commitUrlExtractionCandidates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/assets\n  method: get\n  operationId: listBrandAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: post\n  operationId: createBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}\n  method:\
  \ get\n  operationId: getBrandById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}\n  method: put\n  operationId: updateBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/dna\n  method: get\n  operationId: getBrandDna\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/brand-dna/versions\n  method: get\n  operationId: listBrandDnaVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /brands/{brandId}/brand-dna/versions\n  method: post\n  operationId: createBrandDnaVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/brand-dna/active\n  method: get\n  operationId: getActiveBrandDnaVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/brand-dna/versions/{versionId}\n  method: get\n  operationId: getBrandDnaVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/brand-dna/versions/{versionId}\n  method: put\n  operationId: updateBrandDnaVersion\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/brand-dna/versions/{versionId}\n  method: delete\n  operationId: deleteBrandDnaVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/brand-dna/versions/{versionId}/activate\n  method: post\n  operationId: activateBrandDnaVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /brands/{brandId}/brand-dna/versions/{versionId}/cancel\n  method: post\n  operationId: cancelBrandDnaVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/brand-dna/versions/{versionId}/rerun\n  method: post\n  operationId: rerunBrandDnaVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/environment-generations\n  method: post\n  operationId: createEnvironmentGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environment-generations/{id}\n  method: get\n  operationId: getEnvironmentGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/scene-forges\n  method: post\n  operationId: createSceneForge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/scene-forges\n  method: get\n  operationId: listSceneForges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /scene-forges/{id}\n  method: get\n  operationId: getSceneForge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/scene-forge-prompt-enhancements\n  method: post\n  operationId: createPromptEnhancement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/scene-forge-prompt-enhancements/{id}\n  method: get\n  operationId: getPromptEnhancement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/generate-video\n  method: post\n  operationId: generateVideo\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/generated-videos-groups\n  method: get\n  operationId: listGeneratedVideosGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generated-videos-groups/{generatedVideosGroupId}\n  method: get\n  operationId: getGeneretedVideosGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/image-to-video-prompt-enhancements\n  method: post\n  operationId: createImageToVideoPromptEnhancement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/image-to-video-prompt-enhancements/{id}\n  method: get\n  operationId: getImageToVideoPromptEnhancement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/current/feature-usage\n  method: get\n  operationId: getFeatureUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/upscale-groups\n  method: post\n  operationId: createUpscaleGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brandId}/upscale-groups\n  method: get\n  operationId: listUpscaleGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upscale-groups/{groupId}\n  method: get\n  operationId: getUpscaleGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upscale-groups/{groupId}\n  method: delete\n  operationId: deleteUpscaleGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upscale-groups/outputs/{outputId}\n  method: delete\n  operationId: deleteUpscaleOutput\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nativeads-ai/agentic-access/nativeads-ai-agentic-access.yml
summary_line: 41 operations · 22 acting
tags:
- Company
- Advertising
- Artificial Intelligence
- Marketing
- Media
---
