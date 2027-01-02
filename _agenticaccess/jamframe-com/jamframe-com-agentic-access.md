---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 25
api_specs:
- filename: jamframe-com-ai-api-openapi.yml
  format: yaml
  label: JamFrame AI API
  slug: jamframe-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-ai-api-openapi.yml
- filename: jamframe-com-auth-api-openapi.yml
  format: yaml
  label: JamFrame Auth API
  slug: jamframe-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-auth-api-openapi.yml
- filename: jamframe-com-designs-api-openapi.yml
  format: yaml
  label: JamFrame Designs API
  slug: jamframe-com-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-designs-api-openapi.yml
- filename: jamframe-com-figma-import-api-openapi.yml
  format: yaml
  label: JamFrame Figma import API
  slug: jamframe-com-figma-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-figma-import-api-openapi.yml
- filename: jamframe-com-public-forms-api-openapi.yml
  format: yaml
  label: JamFrame Public forms API
  slug: jamframe-com-public-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-public-forms-api-openapi.yml
- filename: jamframe-com-public-urls-api-openapi.yml
  format: yaml
  label: JamFrame Public URLs API
  slug: jamframe-com-public-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-public-urls-api-openapi.yml
- filename: jamframe-com-render-api-openapi.yml
  format: yaml
  label: JamFrame Render API
  slug: jamframe-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-render-api-openapi.yml
- filename: jamframe-com-signed-urls-api-openapi.yml
  format: yaml
  label: JamFrame Signed URLs API
  slug: jamframe-com-signed-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-signed-urls-api-openapi.yml
- filename: jamframe-com-social-api-openapi.yml
  format: yaml
  label: JamFrame Social API
  slug: jamframe-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-social-api-openapi.yml
- filename: jamframe-com-webhooks-api-openapi.yml
  format: yaml
  label: JamFrame Webhooks API
  slug: jamframe-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-webhooks-api-openapi.yml
- filename: jamframe-com-workflows-api-openapi.yml
  format: yaml
  label: JamFrame Workflows API
  slug: jamframe-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-workflows-api-openapi.yml
consequence_counts:
  physical: 1
  read: 25
  safety-critical: 1
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: JamFrame Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /signed-urls/rotate-key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/subscriptions/{id}/test
operation_count: 47
overview: 'JamFrame exposes 47 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 20 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JamFrame
provider_slug: jamframe-com
slug: jamframe-com-agentic-access
source_filename: jamframe-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/jamframe-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    acting: 22\n    connected: 25\n  by_consequence:\n    write: 20\n    read: 25\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth\n  method: post\n  operationId: testAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render\n  method: post\n  operationId: renderTemplate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render-jobs/{id}\n  method: get\n  operationId: getRenderJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders\n  method: get\n  operationId: listRenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders/{id}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signed-urls\n  method: post\n  operationId: createSignedUrl\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signed-urls/rotate-key\n  method: post\n  operationId: rotateSignedUrlKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /designs\n  method: get\n  operationId: listDesigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designs/{id}\n  method: get\n  operationId: getDesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /designs/generate\n  method: post\n  operationId: generateDesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /designs/generate/{jobId}\n  method: get\n  operationId: getDesignGenerateJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designs/import/figma\n  method: get\n  operationId: getFigmaImportInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designs/import/figma\n  method: post\n  operationId: importFigma\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions\n  method: get\n  operationId: listWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/subscriptions\n  method: post\n  operationId: createWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/{id}\n  method: get\n  operationId: getWebhookSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /webhooks/subscriptions/{id}\n  method: delete\n  operationId: deleteWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/{id}/test\n  method: post\n  operationId: testWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/{id}/rotate-secret\n  method: post\n  operationId: rotateWebhookSubscriptionSecret\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/accounts\n  method: get\n  operationId: listSocialAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/posts\n  method: post\n  operationId: createSocialPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/posts\n  method: get\n  operationId: listSocialPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /social/posts/{id}\n  method: get\n  operationId: getSocialPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/posts/{id}/cancel\n  method: post\n  operationId: cancelSocialPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/posts/{id}/retry\n  method: post\n  operationId: retrySocialPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/analytics/overview\n  method: get\n  operationId:\
  \ getSocialAnalyticsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/analytics/daily\n  method: get\n  operationId: getSocialAnalyticsDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/analytics/insights\n  method: get\n  operationId: getSocialAnalyticsInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/status\n  method: get\n  operationId: getAiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/remove-background\n  method: post\n  operationId: removeImageBackground\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/transcribe\n  method: post\n  operationId: transcribeMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/s/{token}\n  method: get\n  operationId: openSignedUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/d/{file}\n  method: get\n  operationId: openDynamicUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/forms/{publicId}\n\
  \  method: get\n  operationId: getPublicForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/forms/{publicId}/render\n  method: post\n  operationId: renderPublicForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/forms/{publicId}/uploads\n  method: post\n  operationId: uploadToPublicForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/forms/{publicId}/files/{handle}\n  method:\
  \ get\n  operationId: getPublicFormFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: post\n  operationId: createWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{id}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}\n  method: patch\n \
  \ operationId: updateWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{id}\n  method: delete\n  operationId: deleteWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{id}/run\n  method: post\n  operationId: runWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /workflows/{id}/webhook-token\n  method: post\n  operationId: rotateWorkflowWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}/runs\n  method: get\n  operationId: listWorkflowRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}/runs/{runId}\n  method: get\n  operationId: getWorkflowRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}/runs/{runId}/cancel\n  method: post\n  operationId: cancelWorkflowRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/jamframe-com/agentic-access/jamframe-com-agentic-access.yml
summary_line: 47 operations · 22 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Automation
- Design
- Social Media
---
