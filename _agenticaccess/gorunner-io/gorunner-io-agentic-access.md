---
acting_count: 125
action_class_counts:
  acting: 125
  connected: 95
api_specs:
- filename: gorunner-io-connections-api-openapi.yml
  format: yaml
  label: GoRunner Connections API
  slug: gorunner-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-connections-api-openapi.yml
- filename: gorunner-io-editor-internals-api-openapi.yml
  format: yaml
  label: GoRunner Editor Internals API
  slug: gorunner-io-editor-internals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-editor-internals-api-openapi.yml
- filename: gorunner-io-embed-accounts-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: accounts API'
  slug: gorunner-io-embed-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-accounts-api-openapi.yml
- filename: gorunner-io-embed-ai-apps-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: AI apps API'
  slug: gorunner-io-embed-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-ai-apps-api-openapi.yml
- filename: gorunner-io-embed-people-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: people API'
  slug: gorunner-io-embed-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-people-api-openapi.yml
- filename: gorunner-io-embed-product-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: product API'
  slug: gorunner-io-embed-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-product-api-openapi.yml
- filename: gorunner-io-embed-sign-in-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: sign-in API'
  slug: gorunner-io-embed-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-sign-in-api-openapi.yml
- filename: gorunner-io-folders-api-openapi.yml
  format: yaml
  label: GoRunner Folders API
  slug: gorunner-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-folders-api-openapi.yml
- filename: gorunner-io-lifecycle-api-openapi.yml
  format: yaml
  label: GoRunner Lifecycle API
  slug: gorunner-io-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-lifecycle-api-openapi.yml
- filename: gorunner-io-pieces-api-openapi.yml
  format: yaml
  label: GoRunner Pieces API
  slug: gorunner-io-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-pieces-api-openapi.yml
- filename: gorunner-io-runs-api-openapi.yml
  format: yaml
  label: GoRunner Runs API
  slug: gorunner-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-runs-api-openapi.yml
- filename: gorunner-io-service-api-openapi.yml
  format: yaml
  label: GoRunner Service API
  slug: gorunner-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-service-api-openapi.yml
- filename: gorunner-io-templates-api-openapi.yml
  format: yaml
  label: GoRunner Templates API
  slug: gorunner-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-templates-api-openapi.yml
- filename: gorunner-io-workflows-api-openapi.yml
  format: yaml
  label: GoRunner Workflows API
  slug: gorunner-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-workflows-api-openapi.yml
consequence_counts:
  physical: 2
  read: 95
  safety-critical: 16
  write: 107
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 16
kind: agentic-access
layout: agentic-access
method: generated
name: GoRunner Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/connections/oauth2/attempts/{attemptId}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/embed/v1/accounts/{accountId}/ai-apps/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/embed/v1/accounts/{accountId}/ai-apps/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/accounts/{accountId}/ai-apps/{grantId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/accounts/{accountId}/ai-apps/{grantId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/accounts/{accountId}/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/accounts/{accountId}/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/accounts/{accountId}/websites/{origin}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/accounts/{accountId}/websites/{origin}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/embed/v1/accounts/{accountId}/workflows/{workflowId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/embed/v1/accounts/{accountId}/workflows/{workflowId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/embed/v1/ai-apps/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/embed/v1/ai-apps/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/websites/{origin}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/embed/v1/websites/{origin}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/workflows/{id}/webhook/rotate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/embed/v1/login-codes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/embed/v1/login-codes
operation_count: 220
overview: 'GoRunner exposes 220 API operations that an AI agent could call, of which 125 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 95 read, 107 write, 2 physical, and 16 safety-critical.


  16 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GoRunner
provider_slug: gorunner-io
slug: gorunner-io-agentic-access
source_filename: gorunner-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gorunner-io-openapi.yml, openapi/gorunner-io-partner-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 220\n  by_action_class:\n    connected: 95\n    acting: 125\n  by_consequence:\n    read: 95\n    write: 107\n    safety-critical: 16\n    physical: 2\n  human_in_the_loop_required: 16\noperations:\n- path: /api/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/waiting\n  method: get\n  operationId: listWaitingRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/{id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/{id}\n  method: delete\n  operationId: deleteRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/{id}/stream\n  method: get\n  operationId: streamRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/{id}/cancel\n  method: post\n  operationId: cancelRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/{id}/decision\n  method: post\n  operationId: decideRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/delete\n  method: post\n  operationId: deleteRunsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces\n  method: get\n  operationId: listPieces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces/catalog-status\n  method: get\n  operationId: getCatalogStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces/{id}\n  method: get\n  operationId: getPiece\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces/{id}/actions/{actionId}\n  method: get\n  operationId: getPieceAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces/{id}/triggers/{triggerId}\n\
  \  method: get\n  operationId: getPieceTrigger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces/{id}/actions/{actionId}/properties/{propertyName}\n  method: post\n  operationId: resolveDynamicProperties\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pieces/{id}/actions/{actionId}/options/{propertyName}\n  method: post\n  operationId: resolveDynamicOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /api/pieces/{id}/triggers/{triggerId}/sample\n  method: post\n  operationId: getTriggerSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pieces/schedule/next-runs\n  method: post\n  operationId: previewScheduleNextRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/publish\n  method: post\n  operationId: publishWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/publish-review\n  method: get\n  operationId: getPublishReview\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/unpublish\n  method: post\n  operationId: unpublishWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/webhook/rotate\n  method: post\n  operationId: rotateWorkflowWebhookToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/workflows/{id}/run\n  method: post\n  operationId: runWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/{token}\n  method: post\n  operationId: deliverWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/runs\n  method: get\n  operationId: listWorkflowRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/runs/waiting\n  method: get\n  operationId: countWaitingRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/runs/cancel-waiting\n  method: post\n  operationId: cancelWaitingRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/test-step\n  method: post\n  operationId: testWorkflowStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/variables\n  method: get\n  operationId: getWorkflowVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/workflows/{id}/variables\n  method: put\n  operationId: replaceWorkflowVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/versions\n  method: get\n  operationId: listWorkflowVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/versions/{versionId}\n  method: get\n  operationId: getWorkflowVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/versions/{versionId}/restore\n  method: post\n  operationId: restoreWorkflowVersion\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/listen\n  method: post\n  operationId: armWorkflowListener\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/listen-stream\n  method: get\n  operationId: streamWorkflowListener\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/test-context\n  method: get\n  operationId: getWorkflowTestContext\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/step-sources\n  method: get\n  operationId: listWorkflowStepDataSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/step-sources/{runId}\n  method: get\n  operationId: getWorkflowStepDataFromRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/presence\n  method: post\n  operationId: beatWorkflowPresence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/presence\n\
  \  method: delete\n  operationId: leaveWorkflowPresence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows\n  method: post\n  operationId: createWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/tags\n  method: get\n  operationId: listWorkflowTags\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/validate\n  method: post\n  operationId: validateWorkflowDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/code-steps/upgrade\n  method: post\n  operationId: upgradeCodeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/import\n  method: post\n  operationId: importWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/import/preview\n  method: post\n  operationId: previewWorkflowImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/bulk\n  method: post\n  operationId: bulkUpdateWorkflows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/workflows/{id}\n  method: put\n  operationId: updateWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}\n  method: delete\n  operationId: deleteWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/export\n  method: get\n  operationId: exportWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/trigger-subscription\n  method:\
  \ get\n  operationId: getWorkflowTriggerSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/trigger-health\n  method: get\n  operationId: getWorkflowTriggerHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/{id}/tags\n  method: put\n  operationId: replaceWorkflowTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/folder\n  method: put\n  operationId: moveWorkflowToFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workflows/{id}/duplicate\n  method: post\n  operationId: duplicateWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connections\n  method: post\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/usage\n  method: get\n  operationId: getConnectionUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connections/test\n  method: post\n  operationId: testConnectionDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/oauth2/start\n  method: post\n  operationId: startConnectionOAuth2Draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/oauth2/attempts/{attemptId}\n  method: get\n  operationId: getConnectionOAuth2AttemptAny\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connections/oauth2/attempts/{attemptId}/cancel\n  method: post\n  operationId: cancelConnectionOAuth2Attempt\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/connections/oauth2/attempts/{attemptId}/go\n  method: post\n  operationId: launchConnectionOAuth2Here\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/{id}\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connections/{id}\n  method: put\n  operationId: updateConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/{id}\n  method: delete\n  operationId: deleteConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/{id}/settings\n  method: get\n  operationId: getConnectionSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connections/{id}/test\n  method: post\n  operationId: testConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/{id}/replace\n  method: post\n  operationId: replaceConnectionReferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/{id}/oauth2/start\n  method: post\n  operationId: startConnectionOAuth2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connections/{id}/oauth2/attempts/{attemptId}\n  method: get\n  operationId: getConnectionOAuth2Attempt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/folders\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/folders/{id}\n  method: put\n  operationId: updateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/folders/{id}\n  method: delete\n  operationId: deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates\n  method: get\n  operationId:\
  \ listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/count\n  method: get\n  operationId: countTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates/save-preview\n  method: post\n  operationId: previewTemplateSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/{id}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates/{id}\n  method: put\n  operationId: updateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/{id}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/templates/{id}/definition\n  method: put\n  operationId: replaceTemplateSteps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/{id}/use\n  method: post\n  operationId: useTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/{id}/use/preview\n  method: post\n  operationId: previewTemplateUse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/summary\n\
  \  method: get\n  operationId: getStatsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/week\n  method: get\n  operationId: getStatsWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/overview\n  method: get\n  operationId: getStatsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/timeseries\n  method: get\n  operationId: getStatsTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/v1/bootstrap\n  method: get\n  operationId: embedBootstrap\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/v1/sessions\n  method: post\n  operationId: embedStartSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/sessions/current\n  method: delete\n  operationId: embedEndSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/sessions/current/turn-off\n  method: post\n  operationId: embedNarrowSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/sessions/current/renew\n  method: post\n  operationId: embedRenewSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/login-codes\n  method: post\n  operationId: embedIssueLoginCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/accounts\n\
  \  method: get\n  operationId: embedListAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/v1/accounts/{accountId}\n  method: put\n  operationId: embedPutAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/accounts/{accountId}\n  method: get\n  operationId: embedGetAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/v1/accounts/{accountId}\n  method: delete\n  operationId: embedDeleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/accounts/{accountId}/suspend\n  method: post\n  operationId: embedSuspendAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/accounts/{accountId}/resume\n  method: post\n  operationId: embedResumeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/accounts/{accountId}/restore\n  method: post\n\
  \  operationId: embedRestoreAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/oauth-requests/{requestId}\n  method: get\n  operationId: embedGetOAuthRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/v1/oauth-requests/{requestId}/complete\n  method: post\n  operationId: embedCompleteOAuthRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/oauth-requests/{requestId}/deny\n\
  \  method: post\n  operationId: embedDenyOAuthRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/embed/v1/accounts/{accountId}/ai-apps\n  method: get\n  operationId: embedListAIApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/v1/accounts/{accountId}/ai-apps/{grantId}\n  method: delete\n  operationId: embedRevokeAIApp\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  \n\n# --- truncated at 32 KB (66 KB total) ---\n# Full source: https://artifacts.apis.io/gorunner-io/agentic-access/gorunner-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/gorunner-io/agentic-access/gorunner-io-agentic-access.yml
summary_line: 220 operations · 125 acting · 16 human-in-the-loop
tags:
- Company
- Workflow Automation
- AI Agents
- MCP
- Integrations
- Low Code
- Self-Hosted
- Developer Tools
---
