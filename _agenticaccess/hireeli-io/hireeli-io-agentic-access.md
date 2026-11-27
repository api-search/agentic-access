---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 18
api_specs:
- filename: hireeli-io-buyer-agent-api-openapi.yml
  format: yaml
  label: Eli Buyer Agent API
  slug: hireeli-io-buyer-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-buyer-agent-api-openapi.yml
- filename: hireeli-io-legacy-api-openapi.yml
  format: yaml
  label: Eli Legacy API
  slug: hireeli-io-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-legacy-api-openapi.yml
- filename: hireeli-io-own-site-execution-api-openapi.yml
  format: yaml
  label: Eli Own-site execution API
  slug: hireeli-io-own-site-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-own-site-execution-api-openapi.yml
- filename: hireeli-io-public-api-openapi.yml
  format: yaml
  label: Eli Public API
  slug: hireeli-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-public-api-openapi.yml
- filename: hireeli-io-workspace-reads-api-openapi.yml
  format: yaml
  label: Eli Workspace reads API
  slug: hireeli-io-workspace-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-workspace-reads-api-openapi.yml
consequence_counts:
  read: 18
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Eli Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Eli exposes 30 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Eli
provider_slug: hireeli-io
slug: hireeli-io-agentic-access
source_filename: hireeli-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hireeli-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 12\n    connected: 18\n  by_consequence:\n    write: 12\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/scan\n  method: post\n  operationId: runPublicScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/buyers\n  method: get\n  operationId: listAiBuyerContexts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/buyers/{id}\n  method: get\n  operationId: readAiBuyerContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/buyer-agent/state\n  method: get\n  operationId: readBuyerAgentState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/buyer-agent/report\n  method: get\n  operationId: readAnswerToPipelineReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/buyer-agent/actions\n  method: get\n  operationId: listBuyerActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v2/buyer-agent/actions/prepare\n  method: post\n  operationId: prepareBuyerActions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/buyer-agent/context-handoff\n  method: post\n  operationId: createBuyerContextHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/buyer-agent/experiment\n  method: post\n  operationId: configureBuyerAgentExperiment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/buyer-outcomes\n  method: post\n  operationId: recordBuyerOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/company-intelligence\n  method: get\n  operationId: readCompanyIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/distribution-plan\n  method: get\n  operationId: readDistributionPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/revenue-twin\n\
  \  method: get\n  operationId: readRevenueTwin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/demand-radar\n  method: get\n  operationId: readDemandRadar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/decision-surfaces\n  method: get\n  operationId: readDecisionSurfaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/reddit-intelligence\n  method: get\n  operationId: readRedditIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/company-intelligence\n  method: post\n  operationId: updateCompanyIntelligence\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/{resource}\n  method: get\n  operationId: readWorkspaceResourceV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/crawler-events\n  method: get\n  operationId: readCrawlerAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/crawler-events\n  method: post\n  operationId: ingestCrawlerEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/onsite-changes/{id}\n  method: post\n  operationId: decideOnsiteChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/onsite-proposals\n  method: post\n  operationId: prepareHighestPriorityOnsiteProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/content-drafts/{id}\n  method: post\n  operationId: decideContentDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/corrections/{id}\n  method: post\n  operationId: decideCorrection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/layer/publish\n  method: post\n  operationId: publishAiLayer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/{resource}\n  method: get\n  operationId: readWorkspaceResourceV1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getOwnLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities.json\n  method: get\n  operationId: getOwnCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l/{slug}/llms.txt\n  method: get\n  operationId: getPublishedClientLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l/{slug}/capabilities.json\n  method: get\n  operationId: getPublishedClientCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hireeli-io/agentic-access/hireeli-io-agentic-access.yml
summary_line: 30 operations · 12 acting
tags:
- Artificial Intelligence
- Growth
- SEO
- Automation
- B2B
---
