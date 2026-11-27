---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 38
api_specs:
- filename: codebase-design-account-api-openapi.yml
  format: yaml
  label: Codebase Account API
  slug: codebase-design-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-account-api-openapi.yml
- filename: codebase-design-admin-api-openapi.yml
  format: yaml
  label: Codebase Admin API
  slug: codebase-design-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-admin-api-openapi.yml
- filename: codebase-design-api-keys-api-openapi.yml
  format: yaml
  label: Codebase API Keys API
  slug: codebase-design-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-api-keys-api-openapi.yml
- filename: codebase-design-billing-api-openapi.yml
  format: yaml
  label: Codebase Billing API
  slug: codebase-design-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-billing-api-openapi.yml
- filename: codebase-design-builds-api-openapi.yml
  format: yaml
  label: Codebase Builds API
  slug: codebase-design-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-builds-api-openapi.yml
- filename: codebase-design-community-api-openapi.yml
  format: yaml
  label: Codebase Community API
  slug: codebase-design-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-community-api-openapi.yml
- filename: codebase-design-credits-api-openapi.yml
  format: yaml
  label: Codebase Credits API
  slug: codebase-design-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-credits-api-openapi.yml
- filename: codebase-design-deploys-api-openapi.yml
  format: yaml
  label: Codebase Deploys API
  slug: codebase-design-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-deploys-api-openapi.yml
- filename: codebase-design-gallery-api-openapi.yml
  format: yaml
  label: Codebase Gallery API
  slug: codebase-design-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-gallery-api-openapi.yml
- filename: codebase-design-health-api-openapi.yml
  format: yaml
  label: Codebase Health API
  slug: codebase-design-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-health-api-openapi.yml
- filename: codebase-design-inference-api-openapi.yml
  format: yaml
  label: Codebase Inference API
  slug: codebase-design-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-inference-api-openapi.yml
- filename: codebase-design-platform-api-openapi.yml
  format: yaml
  label: Codebase Platform API
  slug: codebase-design-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-platform-api-openapi.yml
- filename: codebase-design-projects-api-openapi.yml
  format: yaml
  label: Codebase Projects API
  slug: codebase-design-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-projects-api-openapi.yml
- filename: codebase-design-prompts-api-openapi.yml
  format: yaml
  label: Codebase Prompts API
  slug: codebase-design-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-prompts-api-openapi.yml
- filename: codebase-design-sessions-api-openapi.yml
  format: yaml
  label: Codebase Sessions API
  slug: codebase-design-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebase-design/openapi/codebase-design-sessions-api-openapi.yml
consequence_counts:
  physical: 5
  read: 38
  safety-critical: 1
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Codebase Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/api-keys/{prefix}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/deploys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/deploys/{deployId}/rollback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/projects/{id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/projects/{projectId}/site
operation_count: 71
overview: 'Codebase exposes 71 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 27 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Codebase
provider_slug: codebase-design
slug: codebase-design-agentic-access
source_filename: codebase-design-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/codebase-design-account-api-openapi.yml, openapi/codebase-design-admin-api-openapi.yml,\n  openapi/codebase-design-api-keys-api-openapi.yml, openapi/codebase-design-billing-api-openapi.yml,\n  openapi/codebase-design-builds-api-openapi.yml, openapi/codebase-design-community-api-openapi.yml,\n  openapi/codebase-design-credits-api-openapi.yml, openapi/codebase-design-deploys-api-openapi.yml,\n  openapi/codebase-design-gallery-api-openapi.yml, openapi/codebase-design-health-api-openapi.yml,\n  openapi/codebase-design-inference-api-openapi.yml, openapi/codebase-design-platform-api-openapi.yml,\n  openapi/codebase-design-projects-api-openapi.yml, openapi/codebase-design-prompts-api-openapi.yml,\n  openapi/codebase-design-sessions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review\
  \ and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 38\n    acting: 33\n  by_consequence:\n    read: 38\n    write: 27\n    safety-critical: 1\n    physical: 5\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/account/activity\n  method: get\n  operationId: getApiV1AccountActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/dashboard\n  method: get\n  operationId: getApiV1AdminDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: postApiV1ApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys\n  method: get\n  operationId: getApiV1ApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys/{prefix}\n  method: patch\n  operationId: patchApiV1ApiKeysByPrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/{prefix}\n  method: delete\n  operationId: deleteApiV1ApiKeysByPrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/api-keys/{prefix}/rotate\n  method: post\n  operationId: postApiV1ApiKeysByPrefixRotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal\n  method: post\n  operationId: postApiV1BillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: postApiV1BillingCheckout\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cost-estimate\n  method: post\n  operationId: postApiV1CostEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/builds\n  method: post\n  operationId: postApiV1Builds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/builds/{sessionId}/status\n  method: get\n  operationId: getApiV1BuildsBySessionIdStatus\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/builds/{sessionId}/events\n  method: get\n  operationId: getApiV1BuildsBySessionIdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/builds/{sessionId}/cancel\n  method: post\n  operationId: postApiV1BuildsBySessionIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/builds/{sessionId}/retry\n  method: post\n  operationId: postApiV1BuildsBySessionIdRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/builds/{sessionId}/resume\n  method: post\n  operationId: postApiV1BuildsBySessionIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/builds/{sessionId}/preview\n  method: post\n  operationId: postApiV1BuildsBySessionIdPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/builds/{sessionId}/preview\n  method: delete\n  operationId: deleteApiV1BuildsBySessionIdPreview\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/community/leaderboard\n  method: get\n  operationId: getApiV1CommunityLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/builders/{id}\n  method: get\n  operationId: getApiV1CommunityBuildersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/me/votes\n  method: get\n  operationId: getApiV1CommunityMeVotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/community/projects/{id}/upvote\n  method: post\n  operationId: postApiV1CommunityProjectsByIdUpvote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/community/publish\n  method: post\n  operationId: postApiV1CommunityPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/community/unpublish\n  method: post\n  operationId: postApiV1CommunityUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/community/me/alias\n  method: patch\n  operationId: patchApiV1CommunityMeAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/credits/balance\n  method: get\n  operationId: getApiV1CreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits/usage\n  method: get\n  operationId: getApiV1CreditsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits/plans\n\
  \  method: get\n  operationId: getApiV1CreditsPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deploys\n  method: post\n  operationId: postApiV1Deploys\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deploys/{provider}/{deployId}\n  method: get\n  operationId: getApiV1DeploysByProviderByDeployId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deploys/{deployId}/rollback\n  method: post\n  operationId: postApiV1DeploysByDeployIdRollback\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/deploys\n  method: get\n  operationId: getApiV1ProjectsByProjectIdDeploys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/site\n  method: delete\n  operationId: deleteApiV1ProjectsByProjectIdSite\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/gallery\n  method: get\n  operationId: getApiV1Gallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gallery/publish\n  method: post\n  operationId: postApiV1GalleryPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gallery/unpublish\n  method: post\n  operationId: postApiV1GalleryUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gallery/{id}\n  method:\
  \ get\n  operationId: getApiV1GalleryById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getApiV1Health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inference/chat\n  method: post\n  operationId: postApiV1InferenceChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enhance-prompt\n  method: post\n  operationId: postApiV1EnhancePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models\n  method: get\n  operationId: getApiV1Models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers\n  method: get\n  operationId: getApiV1Providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n  operationId: postApiV1Search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whoami\n  method: get\n  operationId: getApiV1Whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/projects\n  method: post\n  operationId: postApiV1Projects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects\n  method: get\n  operationId: getApiV1Projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}\n  method: patch\n  operationId: patchApiV1ProjectsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}\n  method: get\n  operationId: getApiV1ProjectsById\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/export\n  method: get\n  operationId: getApiV1ProjectsByIdExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/files\n  method: get\n  operationId: getApiV1ProjectsByIdFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/files\n  method: post\n  operationId: postApiV1ProjectsByIdFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/projects/{id}/files/{filepath}\n  method: get\n  operationId: getApiV1ProjectsByIdFilesByFilepath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/files/{filepath}\n  method: put\n  operationId: putApiV1ProjectsByIdFilesByFilepath\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/files/{filepath}\n  method: delete\n  operationId: deleteApiV1ProjectsByIdFilesByFilepath\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/files/rename\n  method: patch\n  operationId: patchApiV1ProjectsByIdFilesRename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/branches\n  method: get\n  operationId: getApiV1ProjectsByIdBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/diff\n  method: get\n  operationId: getApiV1ProjectsByIdDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/checkout\n  method: post\n  operationId: postApiV1ProjectsByIdCheckout\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/log\n  method: get\n  operationId: getApiV1ProjectsByIdLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/merge\n  method: post\n  operationId: postApiV1ProjectsByIdMerge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/diagnostics\n  method: get\n\
  \  operationId: getApiV1ProjectsByIdDiagnostics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/health\n  method: get\n  operationId: getApiV1PromptsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/shared/stats\n  method: get\n  operationId: getApiV1PromptsSharedStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/shared\n  method: get\n  operationId: getApiV1PromptsShared\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/shared/sample\n  method: get\n  operationId: getApiV1PromptsSharedSample\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/me\n  method: get\n  operationId: getApiV1PromptsMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts\n  method: post\n  operationId: postApiV1Prompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions\n  method: get\n  operationId: getApiV1Sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/{sessionId}\n  method: get\n  operationId: getApiV1SessionsBySessionId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/{sessionId}/messages\n  method: get\n  operationId: getApiV1SessionsBySessionIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/{sessionId}/attach\n  method: post\n  operationId: postApiV1SessionsBySessionIdAttach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/codebase-design/agentic-access/codebase-design-agentic-access.yml
summary_line: 71 operations · 33 acting · 1 human-in-the-loop
tags:
- Company
- AI App Builder
- Code Generation
- Developer Tools
- Open-Weight Models
- CLI
- MCP
- Web3
---
