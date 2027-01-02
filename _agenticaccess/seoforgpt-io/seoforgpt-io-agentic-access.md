---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 27
api_specs:
- filename: seoforgpt-io-agent-tools-api-openapi.yml
  format: yaml
  label: Glim AI Agent Tools API
  slug: seoforgpt-io-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-agent-tools-api-openapi.yml
- filename: seoforgpt-io-analyze-api-openapi.yml
  format: yaml
  label: Glim AI Analyze API
  slug: seoforgpt-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-analyze-api-openapi.yml
- filename: seoforgpt-io-content-api-openapi.yml
  format: yaml
  label: Glim AI Content API
  slug: seoforgpt-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-content-api-openapi.yml
- filename: seoforgpt-io-keys-api-openapi.yml
  format: yaml
  label: Glim AI Keys API
  slug: seoforgpt-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-keys-api-openapi.yml
- filename: seoforgpt-io-projects-api-openapi.yml
  format: yaml
  label: Glim AI Projects API
  slug: seoforgpt-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-projects-api-openapi.yml
- filename: seoforgpt-io-prompts-api-openapi.yml
  format: yaml
  label: Glim AI Prompts API
  slug: seoforgpt-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-prompts-api-openapi.yml
- filename: seoforgpt-io-readiness-api-openapi.yml
  format: yaml
  label: Glim AI Readiness API
  slug: seoforgpt-io-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-readiness-api-openapi.yml
- filename: seoforgpt-io-reports-api-openapi.yml
  format: yaml
  label: Glim AI Reports API
  slug: seoforgpt-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-reports-api-openapi.yml
- filename: seoforgpt-io-shopping-api-openapi.yml
  format: yaml
  label: Glim AI Shopping API
  slug: seoforgpt-io-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-shopping-api-openapi.yml
consequence_counts:
  read: 27
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Glim AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/partner-keys/{keyId}
operation_count: 43
overview: 'Glim AI exposes 43 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Glim AI
provider_slug: seoforgpt-io
slug: seoforgpt-io-agentic-access
source_filename: seoforgpt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/seoforgpt-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 27\n    acting: 16\n  by_consequence:\n    read: 27\n    write: 15\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/client-workspaces\n  method: get\n  operationId: listClientWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/account-status\n  method: get\n  operationId: getAccountStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/visibility-trends\n  method: get\n  operationId: getVisibilityTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/competitors/{competitor}\n  method: get\n  operationId: getCompetitorDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/client-brief\n  method: get\n  operationId: getClientBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/outreach-targets\n\
  \  method: get\n  operationId: getOutreachTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/reddit-opportunities\n  method: get\n  operationId: getRedditOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/share-links\n  method: post\n  operationId: createShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/publish-to-cms\n  method: post\n  operationId: publishToCms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/content-suggestions\n  method: post\n  operationId: suggestContentTopics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/content-calendar\n  method: get\n  operationId: readContentCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/content-calendar\n  method: post\n  operationId: getContentCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/content-library\n  method: get\n  operationId: listContentLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/content-library/{contentId}\n  method: get\n  operationId: getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/custom-prompts\n  method: post\n  operationId: addCustomPrompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/competitor-classification\n\
  \  method: post\n  operationId: setCompetitorClassification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/content-versions\n  method: post\n  operationId: saveContentVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyze/project\n  method: post\n  operationId: analyzeProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyze/custom\n  method: post\n  operationId: analyzeCustom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyze\n  method: post\n  operationId: analyzeDispatcher\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generate-content\n  method: post\n  operationId: generateContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/readiness\n  method: post\n  operationId: checkReadiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suggest-prompts\n  method: post\n  operationId: suggestPrompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/latest\n  method: get\n  operationId: getLatestReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/reports/{reportId}\n  method: get\n  operationId: getReportById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{reportId}/provider-answer\n  method: get\n  operationId: getProviderAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/{keyId}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/readiness/latest\n  method: get\n  operationId: getLatestReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/readiness/assessments/{assessmentId}\n  method: get\n  operationId: getReadinessAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/readiness/sitemap/urls\n  method: get\n  operationId:\
  \ listSitemapUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/summary\n  method: get\n  operationId: getShoppingSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/catalog\n  method: get\n  operationId: listShoppingCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/competitors\n  method: get\n  operationId: listShoppingCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/claims\n  method: get\n  operationId: listShoppingClaims\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/improvements\n  method: get\n  operationId: listShoppingImprovements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/observations\n  method: get\n  operationId: listShoppingObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/shopping/observations/{observationId}\n  method: get\n  operationId: getShoppingObservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-keys\n  method: get\n  operationId: listPartnerKeys\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-keys\n  method: post\n  operationId: issuePartnerKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner-keys/{keyId}\n  method: delete\n  operationId: revokePartnerKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/seoforgpt-io/agentic-access/seoforgpt-io-agentic-access.yml
summary_line: 43 operations · 16 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Marketing
- SEO
- Digital Agencies
- Visibility
---
