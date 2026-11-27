---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 24
api_specs:
- filename: scrunch-ai-agent-traffic-api-openapi.yml
  format: yaml
  label: Scrunch AI Agent Traffic API
  slug: scrunch-ai-agent-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-agent-traffic-api-openapi.yml
- filename: scrunch-ai-ai-referrals-api-openapi.yml
  format: yaml
  label: Scrunch AI AI Referrals API
  slug: scrunch-ai-ai-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-ai-referrals-api-openapi.yml
- filename: scrunch-ai-axp-render-api-openapi.yml
  format: yaml
  label: Scrunch AI Axp Render API
  slug: scrunch-ai-axp-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-axp-render-api-openapi.yml
- filename: scrunch-ai-brands-api-openapi.yml
  format: yaml
  label: Scrunch AI Brands API
  slug: scrunch-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-brands-api-openapi.yml
- filename: scrunch-ai-orchestration-api-openapi.yml
  format: yaml
  label: Scrunch AI Orchestration API
  slug: scrunch-ai-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-orchestration-api-openapi.yml
- filename: scrunch-ai-page-audits-api-openapi.yml
  format: yaml
  label: Scrunch AI Page Audits API
  slug: scrunch-ai-page-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-page-audits-api-openapi.yml
- filename: scrunch-ai-prompts-api-openapi.yml
  format: yaml
  label: Scrunch AI Prompts API
  slug: scrunch-ai-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-prompts-api-openapi.yml
- filename: scrunch-ai-query-api-openapi.yml
  format: yaml
  label: Scrunch AI Query API
  slug: scrunch-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-query-api-openapi.yml
- filename: scrunch-ai-responses-api-openapi.yml
  format: yaml
  label: Scrunch AI Responses API
  slug: scrunch-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-responses-api-openapi.yml
- filename: scrunch-ai-sitemap-api-openapi.yml
  format: yaml
  label: Scrunch AI Sitemap API
  slug: scrunch-ai-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-sitemap-api-openapi.yml
- filename: scrunch-ai-signals-api-openapi.yml
  format: yaml
  label: Scrunch AI Signals API
  slug: scrunch-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-signals-api-openapi.yml
- filename: scrunch-ai-collections-api-openapi.yml
  format: yaml
  label: Scrunch AI Collections API
  slug: scrunch-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-collections-api-openapi.yml
- filename: scrunch-ai-scrunch-data-api-api-openapi.yml
  format: yaml
  label: Scrunch AI Scrunch Data API
  slug: scrunch-ai-scrunch-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-scrunch-data-api-api-openapi.yml
consequence_counts:
  physical: 1
  read: 24
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Scrunch AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /{brand_id}/ai-referrals/connections/{connection_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orchestration/optimize-and-deploy/{brand_id}
operation_count: 44
overview: 'Scrunch AI exposes 44 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 18 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scrunch AI
provider_slug: scrunch-ai
slug: scrunch-ai-agentic-access
source_filename: scrunch-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/scrunch-ai-agent-traffic-api-openapi.yml, openapi/scrunch-ai-ai-referrals-api-openapi.yml,\n  openapi/scrunch-ai-axp-render-api-openapi.yml, openapi/scrunch-ai-brands-api-openapi.yml,\n  openapi/scrunch-ai-collections-api-openapi.yml, openapi/scrunch-ai-orchestration-api-openapi.yml,\n  openapi/scrunch-ai-page-audits-api-openapi.yml, openapi/scrunch-ai-prompts-api-openapi.yml,\n  openapi/scrunch-ai-query-api-openapi.yml, openapi/scrunch-ai-responses-api-openapi.yml, openapi/scrunch-ai-scrunch-data-api-api-openapi.yml,\n  openapi/scrunch-ai-signals-api-openapi.yml, openapi/scrunch-ai-sitemap-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected:\
  \ 24\n    acting: 20\n  by_consequence:\n    read: 24\n    safety-critical: 1\n    write: 18\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /{brand_id}/sites/{site_id}/agent-traffic\n  method: get\n  operationId: getAgentTraffic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/ai-referrals/connections/{connection_id}\n  method: delete\n  operationId: disableAiReferralsConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{brand_id}/ai-referrals/connections\n  method: get\n  operationId: listAiReferralsConnections\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/ai-referrals/connections\n  method: post\n  operationId: registerAiReferralsConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{brand_id}/ai-referrals/connections/{connection_id}/events\n  method: post\n  operationId: pushAiReferralsEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /orchestration/render-bulk/{brand_id}/sites/{site_id}\n  method: post\n  operationId: bulkRenderOptimizedPages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}/competitors/{competitor_id}\n  method: delete\n  operationId: archiveCompetitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}/competitors/{competitor_id}\n  method: get\n  operationId: getCompetitor\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_id}/competitors/{competitor_id}\n  method: put\n  operationId: updateCompetitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}/personas/{persona_id}\n  method: delete\n  operationId: archivePersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}/personas/{persona_id}\n  method: get\n\
  \  operationId: getPersona\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_id}/personas/{persona_id}\n  method: put\n  operationId: updatePersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands\n  method: post\n  operationId: createBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - create-brand\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands\n  method: get\n\
  \  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_id}/competitors\n  method: post\n  operationId: createCompetitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}/competitors\n  method: get\n  operationId: listCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_id}/personas\n  method: post\n  operationId: createPersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}/personas\n  method: get\n  operationId: listPersonas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_id}\n  method: patch\n  operationId: patchBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{brand_id}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_id}\n  method: delete\n  operationId: archiveBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - create-brand\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{brand_id}/collections\n  method: post\n  operationId: createCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orchestration/optimize-and-deploy/{brand_id}\n  method: post\n  operationId: createOptimizeAndDeployPipeline\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orchestration/optimize-and-deploy/{brand_id}/{token}\n  method: get\n  operationId: getOptimizeAndDeployStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/page-audits\n  method: post\n  operationId: createPageAudits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /{brand_id}/page-audits\n  method: get\n  operationId: listPageAudits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/page-audits/{page_audit_id}\n  method: get\n  operationId: getPageAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/prompts/{prompt_id}\n  method: delete\n  operationId: archivePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{brand_id}/prompts/{prompt_id}\n  method: get\n  operationId: getPrompt\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/prompts\n  method: post\n  operationId: createPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{brand_id}/prompts\n  method: get\n  operationId: listPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/query\n  method: get\n  operationId: query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/responses\n  method: get\n  operationId: listResponses\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/signals/anchors\n  method: get\n  operationId: listSignalAnchors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/signals/reactions\n  method: get\n  operationId: listSignalReactions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/signals/{signal_id}\n  method: get\n  operationId: getSignal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/signals/{signal_id}/reaction\n  method: put\n  operationId: setSignalReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - query\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{brand_id}/signals/{signal_id}/reaction\n  method: delete\n  operationId: clearSignalReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - query\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{brand_id}/sitemap/export\n  method: get\n  operationId: exportSitemapPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/sitemap/pages/{page_id}/metrics\n  method: get\n  operationId: getSitemapPageMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/sitemap/pages/{page_id}\n  method: get\n  operationId: getSitemapPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{brand_id}/sitemap/pages\n\
  \  method: get\n  operationId: listSitemapPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - query\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scrunch-ai/agentic-access/scrunch-ai-agentic-access.yml
summary_line: 44 operations · 20 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Search
- Answer Engine Optimization
- Generative Engine Optimization
- Brand Visibility
- Analytics
- SEO
- Agent Experience
- MCP
---
