---
acting_count: 51
action_class_counts:
  acting: 51
  connected: 23
api_specs:
- filename: stacktr-ee-agent-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Agent feedback API
  slug: stacktr-ee-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-agent-feedback-api-openapi.yml
- filename: stacktr-ee-api-keys-api-openapi.yml
  format: yaml
  label: Stacktree API keys API
  slug: stacktr-ee-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-api-keys-api-openapi.yml
- filename: stacktr-ee-client-spaces-api-openapi.yml
  format: yaml
  label: Stacktree Client spaces API
  slug: stacktr-ee-client-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-client-spaces-api-openapi.yml
- filename: stacktr-ee-custom-domains-api-openapi.yml
  format: yaml
  label: Stacktree Custom domains API
  slug: stacktr-ee-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-custom-domains-api-openapi.yml
- filename: stacktr-ee-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Feedback API
  slug: stacktr-ee-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-feedback-api-openapi.yml
- filename: stacktr-ee-mcp-api-openapi.yml
  format: yaml
  label: Stacktree MCP API
  slug: stacktr-ee-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-mcp-api-openapi.yml
- filename: stacktr-ee-oauth-api-openapi.yml
  format: yaml
  label: Stacktree OAuth API
  slug: stacktr-ee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-oauth-api-openapi.yml
- filename: stacktr-ee-provision-api-openapi.yml
  format: yaml
  label: Stacktree Provision API
  slug: stacktr-ee-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-provision-api-openapi.yml
- filename: stacktr-ee-share-tokens-api-openapi.yml
  format: yaml
  label: Stacktree Share tokens API
  slug: stacktr-ee-share-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-share-tokens-api-openapi.yml
- filename: stacktr-ee-sign-off-api-openapi.yml
  format: yaml
  label: Stacktree Sign Off API
  slug: stacktr-ee-sign-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sign-off-api-openapi.yml
- filename: stacktr-ee-sites-api-openapi.yml
  format: yaml
  label: Stacktree Sites API
  slug: stacktr-ee-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sites-api-openapi.yml
- filename: stacktr-ee-webhooks-api-openapi.yml
  format: yaml
  label: Stacktree Webhooks API
  slug: stacktr-ee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-webhooks-api-openapi.yml
consequence_counts:
  physical: 8
  read: 23
  safety-critical: 5
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Stacktree Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /share-tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /spaces/{idOrSlug}/portal
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /spaces/{idOrSlug}/portal/customize
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /spaces/{idOrSlug}/portal/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pay/sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /publish
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /unlock
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /uploads
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /uploads/{id}/parts/{n}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wallet-auth/challenge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{id}/test
operation_count: 74
overview: 'Stacktree exposes 74 API operations that an AI agent could call, of which 51 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 38 write, 8 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stacktree
provider_slug: stacktr-ee
slug: stacktr-ee-agentic-access
source_filename: stacktr-ee-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/stacktr-ee-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 74\n  by_action_class:\n    acting: 51\n    connected: 23\n  by_consequence:\n    physical: 8\n    read: 23\n    write: 38\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /provision\n  method: post\n  operationId: postProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n\
  \    - sites:write\n- path: /publish\n  method: post\n  operationId: postPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /unlock\n  method: get\n  operationId: getUnlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /unlock\n  method: post\n  operationId: postUnlock\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay/sessions\n  method: post\n  operationId: postPaySessions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay/sessions/{code}/poll\n  method: get\n  operationId: getPaySessionsByCodePoll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /wallet-auth/challenge\n  method: post\n  operationId: postWalletAuthChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /uploads\n  method: post\n  operationId: postUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}\n  method: get\n  operationId: getUploadsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /uploads/{id}\n\
  \  method: delete\n  operationId: deleteUploadsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /uploads/{id}/parts/{n}\n  method: put\n  operationId: putUploadsByIdPartsByN\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /uploads/{id}/complete\n  method: post\n  operationId: postUploadsByIdComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites\n  method: get\n  operationId: getSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites\n  method: post\n  operationId: postSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}\n  method: get\n  operationId: getSitesByIdOrSlug\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}\n  method: put\n  operationId: putSitesByIdOrSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}\n  method: patch\n  operationId: patchSitesByIdOrSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}\n  method: delete\n  operationId: deleteSitesByIdOrSlug\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}/activity\n  method: get\n  operationId: getSitesByIdOrSlugActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  operationId: postWebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /sites/{idOrSlug}/keep\n  method: post\n  operationId: postSitesByIdOrSlugKeep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/restore\n  method: post\n  operationId: postSitesByIdOrSlugRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}/content\n  method: get\n  operationId: getSitesByIdOrSlugContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/versions\n  method: get\n  operationId: getSitesByIdOrSlugVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{idOrSlug}/versions/{versionId}/restore\n  method: post\n  operationId: postSitesByIdOrSlugVersionsByVersionIdRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/revision-match\n  method: post\n  operationId: postSitesRevisionMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - sites:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}/passcode\n  method: get\n  operationId: getSitesByIdOrSlugPasscode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{idOrSlug}/cover\n  method: put\n  operationId: putSitesByIdOrSlugCover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}/cover\n  method: delete\n  operationId: deleteSitesByIdOrSlugCover\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}/claim\n  method: post\n  operationId: postSitesByIdOrSlugClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{idOrSlug}/beautify\n  method: post\n  operationId: postSitesByIdOrSlugBeautify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /design-guide\n  method: get\n  operationId: getDesignGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces\n  method: get\n  operationId: getSpaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces\n  method: post\n  operationId: postSpaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}\n\
  \  method: get\n  operationId: getSpacesByIdOrSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}\n  method: patch\n  operationId: patchSpacesByIdOrSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}\n  method: delete\n  operationId: deleteSpacesByIdOrSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}/portal\n  method: post\n  operationId: postSpacesByIdOrSlugPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}/portal\n  method: delete\n  operationId: deleteSpacesByIdOrSlugPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}/portal/customize\n  method:\
  \ post\n  operationId: postSpacesByIdOrSlugPortalCustomize\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /spaces/{idOrSlug}/portal/reset\n  method: post\n  operationId: postSpacesByIdOrSlugPortalReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/share-tokens\n  method: get\n  operationId: getSitesByIdOrSlugShareTokens\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/share-tokens\n  method: post\n  operationId: postSitesByIdOrSlugShareTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /share-tokens/{tokenId}\n  method: delete\n  operationId: deleteShareTokensByTokenId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/recipients\n  method: get\n  operationId: getSitesByIdOrSlugRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/feedback\n  method: get\n  operationId: getSitesByIdOrSlugFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/feedback/apply\n  method: post\n  operationId: postSitesByIdOrSlugFeedbackApply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /feedback/{id}/resolve\n  method: post\n  operationId: postFeedbackByIdResolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /feedback/{id}\n  method: delete\n  operationId: deleteFeedbackById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /sites/{idOrSlug}/approved-copy\n  method: get\n  operationId: getSitesByIdOrSlugApprovedCopy\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{idOrSlug}/approved-copy/check\n  method: post\n  operationId: postSitesByIdOrSlugApprovedCopyCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-domains\n  method: get\n  operationId: getCustomDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /custom-domains\n  method: post\n  operationId: postCustomDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /parent-domains\n  method: get\n  operationId: getParentDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /parent-domains\n  method: post\n  operationId: postParentDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /parent-domains/{domain}/verify\n  method: post\n  operationId: postParentDomainsByDomainVerify\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /parent-domains/{domain}\n  method: delete\n  operationId: deleteParentDomainsByDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /custom-domains/{hostname}\n  method: patch\n  operationId: patchCustomDomainsByHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /custom-domains/{hostname}\n  method: delete\n  operationId: deleteCustomDomainsByHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /custom-domains/{hostname}/verify\n  method: post\n  operationId: postCustomDomainsByHostnameVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n\
  \    - sites:write\n- path: /api-keys\n  method: get\n  operationId: getApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /api-keys\n  method: post\n  operationId: postApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /api-keys/{id}\n  method: delete\n  operationId: deleteApiKeysById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getWellKnownOauthAuthorizationServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getWellKnownOauthProtectedResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - sites:read\n    - sites:write\n- path: /oauth/register\n  method: post\n  operationId: postOauthRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /mcp\n  method: post\n  operationId: postMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sites:read\n    - sites:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: getMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sites:read\n    - sites:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-feedback\n  method: post\n  operationId: postAgentFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /api-keys/device-code\n  method: post\n  operationId: postApiKeysDeviceCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n- path: /api-keys/device-code/poll\n  method: post\n  operationId: postApiKeysDeviceCodePoll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - sites:read\n    - sites:write\n"
source_yaml_url: https://artifacts.apis.io/stacktr-ee/agentic-access/stacktr-ee-agentic-access.yml
summary_line: 74 operations · 51 acting · 5 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Publishing
- HTML
- Automation
- Cloud
---
