---
acting_count: 106
action_class_counts:
  acting: 106
  connected: 70
api_specs:
- filename: masko-ai-analyze-api-openapi.yml
  format: yaml
  label: Masko AI Analyze API
  slug: masko-ai-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-analyze-api-openapi.yml
- filename: masko-ai-assets-api-openapi.yml
  format: yaml
  label: Masko AI Assets API
  slug: masko-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-assets-api-openapi.yml
- filename: masko-ai-authentication-api-openapi.yml
  format: yaml
  label: Masko AI Authentication API
  slug: masko-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-authentication-api-openapi.yml
- filename: masko-ai-canvases-api-openapi.yml
  format: yaml
  label: Masko AI Canvases API
  slug: masko-ai-canvases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-canvases-api-openapi.yml
- filename: masko-ai-collections-api-openapi.yml
  format: yaml
  label: Masko AI Collections API
  slug: masko-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-collections-api-openapi.yml
- filename: masko-ai-credits-api-openapi.yml
  format: yaml
  label: Masko AI Credits API
  slug: masko-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-credits-api-openapi.yml
- filename: masko-ai-feedback-api-openapi.yml
  format: yaml
  label: Masko AI Feedback API
  slug: masko-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-feedback-api-openapi.yml
- filename: masko-ai-generate-api-openapi.yml
  format: yaml
  label: Masko AI Generate API
  slug: masko-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-generate-api-openapi.yml
- filename: masko-ai-items-api-openapi.yml
  format: yaml
  label: Masko AI Items API
  slug: masko-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-items-api-openapi.yml
- filename: masko-ai-jobs-api-openapi.yml
  format: yaml
  label: Masko AI Jobs API
  slug: masko-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-jobs-api-openapi.yml
- filename: masko-ai-mascots-api-openapi.yml
  format: yaml
  label: Masko AI Mascots API
  slug: masko-ai-mascots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-mascots-api-openapi.yml
- filename: masko-ai-projects-api-openapi.yml
  format: yaml
  label: Masko AI Projects API
  slug: masko-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-projects-api-openapi.yml
- filename: masko-ai-references-api-openapi.yml
  format: yaml
  label: Masko AI References API
  slug: masko-ai-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-references-api-openapi.yml
- filename: masko-ai-settings-api-openapi.yml
  format: yaml
  label: Masko AI Settings API
  slug: masko-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-settings-api-openapi.yml
- filename: masko-ai-sounds-api-openapi.yml
  format: yaml
  label: Masko AI Sounds API
  slug: masko-ai-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-sounds-api-openapi.yml
- filename: masko-ai-styles-api-openapi.yml
  format: yaml
  label: Masko AI Styles API
  slug: masko-ai-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-styles-api-openapi.yml
- filename: masko-ai-suggestions-api-openapi.yml
  format: yaml
  label: Masko AI Suggestions API
  slug: masko-ai-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-suggestions-api-openapi.yml
- filename: masko-ai-upload-api-openapi.yml
  format: yaml
  label: Masko AI Upload API
  slug: masko-ai-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-upload-api-openapi.yml
- filename: masko-ai-voice-api-openapi.yml
  format: yaml
  label: Masko AI Voice API
  slug: masko-ai-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-voice-api-openapi.yml
- filename: masko-ai-webhooks-api-openapi.yml
  format: yaml
  label: Masko AI Webhooks API
  slug: masko-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masko-ai/openapi/masko-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 70
  safety-critical: 2
  write: 101
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Masko AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/mascots/{id}/app-keys/{keyId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credit-checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credit-payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/feedback
operation_count: 176
overview: 'Masko AI exposes 176 API operations that an AI agent could call, of which 106 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 70 read, 101 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Masko AI
provider_slug: masko-ai
slug: masko-ai-agentic-access
source_filename: masko-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/masko-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 176\n  by_action_class:\n    connected: 70\n    acting: 106\n  by_consequence:\n    read: 70\n    write: 101\n    safety-critical: 2\n    physical: 3\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/canvases/{canvasId}/bundle\n  method: get\n  operationId: getCanvasBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvases\n  method: get\n  operationId: listProjectCanvases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/canvases\n  method: post\n  operationId: createProjectCanvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/canvases/{canvasId}\n  method: get\n  operationId: getProjectCanvas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvases/{canvasId}\n  method: patch\n  operationId: updateProjectCanvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/canvases/{canvasId}\n\
  \  method: delete\n  operationId: deleteProjectCanvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/canvases/{canvasId}/status\n  method: get\n  operationId: getProjectCanvasStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvases/{canvasId}/history\n  method: get\n  operationId: getCanvasHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvases/{canvasId}/history\n  method: post\n  operationId: changeCanvasHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mascots/{id}/publication\n  method: get\n  operationId: getMascotPublication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/{id}/publication\n  method: post\n  operationId: changeMascotPublication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mascots/{id}/variants/duplicate\n  method: post\n  operationId: duplicateMascotIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/canvases/{canvasId}/releases/{releaseId}/delivery\n  method: get\n  operationId: getCanvasReleaseDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/{id}/published-library\n  method: get\n  operationId: getPublishedMascotLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/{id}/app-keys\n  method: get\n  operationId: listAppKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/{id}/app-keys\n  method: post\n  operationId: createAppKey\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mascots/{id}/app-keys/{keyId}\n  method: delete\n  operationId: revokeAppKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/canvases/{canvasId}/delivery\n  method: get\n  operationId: getCanvasDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/device\n  method: post\n  operationId: createCLIDeviceGrant\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/token\n  method: post\n  operationId: exchangeCLIToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/revoke\n  method: post\n  operationId: revokeCLISession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/session\n  method:\
  \ get\n  operationId: getAuthSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/config\n  method: get\n  operationId: getCLIAuthConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/canvases/{canvasId}/validate\n  method: get\n  operationId: legacyGetCollectionCanvasValidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/canvases/{canvasId}/validate\n  method: post\n  operationId: legacyValidateCollectionCanvas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvases/{canvasId}/generation-estimate\n  method:\
  \ get\n  operationId: estimateCanvasGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credit-checkouts\n  method: post\n  operationId: createCreditCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credit-checkouts/{id}\n  method: get\n  operationId: getCreditCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credit-payments\n  method: post\n  operationId: createCreditPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credit-payments/{id}\n  method: get\n  operationId: getCreditPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants\n  method: get\n  operationId: legacyListCollectionVariants\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/variants\n  method: post\n  operationId: legacyCreateCollectionVariant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants/{variantId}\n  method: get\n  operationId: legacyGetCollectionVariant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/variants/{variantId}/reference\n  method: post\n  operationId: legacyCreateCollectionVariantReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants/{variantId}/approve\n  method: post\n  operationId: legacyApproveCollectionVariant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/interactive\n  method: post\n  operationId: legacyCreateCollectionInteractive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logo-styles\n  method: get\n  operationId: listLogoStyles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/logos/suggestions\n  method: get\n  operationId: legacyListCollectionLogoSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{id}/svg\n  method: post\n  operationId: generateAssetSvg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}/exports\n  method: post\n  operationId: createAssetExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}/exports\n  method: get\n  operationId: listAssetExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/{id}/exports\n  method: post\n  operationId: backfillMascotExports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/export-settings\n  method: post\n  operationId: applyProjectExportSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/animations\n  method: post\n  operationId: createAnimation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/animation-presets\n  method: get\n  operationId: listAnimationPresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/from-brand-book\n  method: post\n  operationId: createMascotFromBrandBook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/mascots/{id}/props\n  method: get\n  operationId: listMascotProps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mascots/{id}/props\n  method: post\n  operationId: addMascotProp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/voice\n  method: get\n  operationId: legacyGetCollectionVoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/voice\n  method: put\n  operationId: legacyUpdateCollectionVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/voice\n  method: delete\n  operationId: legacyDeleteCollectionVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/voice/suggestions\n  method: get\n  operationId: legacyListCollectionVoiceSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/voice/adjust\n  method: post\n  operationId: legacyAdjustCollectionVoice\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/voice/samples\n  method: post\n  operationId: legacyCreateCollectionVoiceSample\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants/{variantId}/voice\n  method: get\n  operationId: legacyGetCollectionVariantVoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/variants/{variantId}/voice\n  method: put\n  operationId: legacyUpdateCollectionVariantVoice\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants/{variantId}/voice\n  method: delete\n  operationId: legacyDeleteCollectionVariantVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants/{variantId}/voice/suggestions\n  method: get\n  operationId: legacyListCollectionVariantVoiceSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/variants/{variantId}/voice/adjust\n\
  \  method: post\n  operationId: legacyAdjustCollectionVariantVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/variants/{variantId}/voice/samples\n  method: post\n  operationId: legacyCreateCollectionVariantVoiceSample\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/sounds\n  method: get\n  operationId: legacyListCollectionSounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/collections/{id}/sounds\n  method: post\n  operationId: legacyCreateCollectionSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/sounds/uploads\n  method: post\n  operationId: legacyCreateCollectionSoundUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/sounds/{soundId}\n  method: patch\n  operationId: legacyUpdateCollectionSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/sounds/{soundId}\n  method: delete\n  operationId: legacyDeleteCollectionSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections\n  method: get\n  operationId: legacyListCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections\n  method: post\n  operationId: legacyCreateCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}\n  method: get\n  operationId: legacyGetCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}\n  method: patch\n  operationId: legacyUpdateCollection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/items\n  method: get\n  operationId: legacyListCollectionItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/items/{itemId}\n  method: get\n  operationId: legacyGetCollectionItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/items/{itemId}\n  method: patch\n  operationId: legacyUpdateCollectionItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/items/{itemId}\n  method: delete\n  operationId: legacyDeleteCollectionItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/assets\n  method: get\n  operationId: legacyListCollectionAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/cdn-export\n  method: get\n  operationId: legacyGetCollectionCdnExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/publish\n\
  \  method: post\n  operationId: legacyPublishCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/publish\n  method: delete\n  operationId: legacyDeleteCollectionPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{id}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{id}\n  method: delete\n  operationId: deleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}/sticker\n  method: post\n  operationId: stickerAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}/sticker\n  method: get\n  operationId: getAssetSticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{id}/refine-mask\n  method: post\n  operationId: refineMaskAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/references\n  method: post\n  operationId: legacyCreateCollectionReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/references/{assetId}\n  method: delete\n  operationId: legacyDeleteCollectionReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/generate\n  method: post\n  operationId: legacyGenerateCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/generate-batch\n  method: post\n  operationId: legacyGenerateBatchCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/suggestions\n  method: get\n \
  \ operationId: legacyListCollectionSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/backgrounds/suggestions\n  method: get\n  operationId: legacyListCollectionBackgroundSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/settings\n  method: patch\n  operationId: legacyUpdateCollectionSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/size-variants\n  method: post\n  operationId: legacyCreateCollectionSizeVariant\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases\n  method: get\n  operationId: legacyListCollectionCanvases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/canvases\n  method: post\n  operationId: legacyCreateCollectionCanvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}\n  method: get\n  operationId: legacyGetCollectionCanvas\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}/canvases/{canvasId}\n  method: patch\n  operationId: legacyUpdateCollectionCanvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}\n  method: delete\n  operationId: legacyDeleteCollectionCanvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}/repair\n  method: post\n  operationId: legacyRepairCollectionCanvas\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}/presentation/detect-facing\n  method: post\n  operationId: legacyDetectFacingCollectionCanvasPresentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}/graph/extend\n  method: post\n  operationId: legacyExtendCollectionCanvasGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}/edges/{edgeId}\n  method: patch\n  operationId: legacyUpdateCollectionCanvasEdge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{id}/canvases/{canvasId}/edges/{edgeId}/generate\n  method: post\n  operationId: legacyGenerateCollectionCanvasEdge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (53 KB total) ---\n# Full source: https://artifacts.apis.io/masko-ai/agentic-access/masko-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/masko-ai/agentic-access/masko-ai-agentic-access.yml
summary_line: 176 operations · 106 acting · 2 human-in-the-loop
tags:
- Animated Characters
- Mobile App SDK
- Web App Integration
- REST API
- Cross‑Platform Player
- Sticker Export
---
