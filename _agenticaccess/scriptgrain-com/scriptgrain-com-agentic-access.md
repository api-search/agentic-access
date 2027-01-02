---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 16
api_specs:
- filename: scriptgrain-com-billing-api-openapi.yml
  format: yaml
  label: ScriptGrain Billing API
  slug: scriptgrain-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-billing-api-openapi.yml
- filename: scriptgrain-com-brand-voice-api-openapi.yml
  format: yaml
  label: ScriptGrain Brand voice API
  slug: scriptgrain-com-brand-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-brand-voice-api-openapi.yml
- filename: scriptgrain-com-brief-templates-api-openapi.yml
  format: yaml
  label: ScriptGrain Brief templates API
  slug: scriptgrain-com-brief-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-brief-templates-api-openapi.yml
- filename: scriptgrain-com-companies-api-openapi.yml
  format: yaml
  label: ScriptGrain Companies API
  slug: scriptgrain-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-companies-api-openapi.yml
- filename: scriptgrain-com-discovery-api-openapi.yml
  format: yaml
  label: ScriptGrain Discovery API
  slug: scriptgrain-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-discovery-api-openapi.yml
- filename: scriptgrain-com-guest-sessions-api-openapi.yml
  format: yaml
  label: ScriptGrain Guest sessions API
  slug: scriptgrain-com-guest-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-guest-sessions-api-openapi.yml
- filename: scriptgrain-com-jobs-api-openapi.yml
  format: yaml
  label: ScriptGrain Jobs API
  slug: scriptgrain-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-jobs-api-openapi.yml
- filename: scriptgrain-com-page-rewrite-api-openapi.yml
  format: yaml
  label: ScriptGrain Page rewrite API
  slug: scriptgrain-com-page-rewrite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-page-rewrite-api-openapi.yml
- filename: scriptgrain-com-profiles-api-openapi.yml
  format: yaml
  label: ScriptGrain Profiles API
  slug: scriptgrain-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-profiles-api-openapi.yml
- filename: scriptgrain-com-scoring-api-openapi.yml
  format: yaml
  label: ScriptGrain Scoring API
  slug: scriptgrain-com-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-scoring-api-openapi.yml
- filename: scriptgrain-com-voice-brain-api-openapi.yml
  format: yaml
  label: ScriptGrain Voice Brain API
  slug: scriptgrain-com-voice-brain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-voice-brain-api-openapi.yml
- filename: scriptgrain-com-voice-monitor-api-openapi.yml
  format: yaml
  label: ScriptGrain Voice monitor API
  slug: scriptgrain-com-voice-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-voice-monitor-api-openapi.yml
- filename: scriptgrain-com-writing-api-openapi.yml
  format: yaml
  label: ScriptGrain Writing API
  slug: scriptgrain-com-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-writing-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 1
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ScriptGrain Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/profiles/{id}/monitor/urls/{urlId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout-link
operation_count: 48
overview: 'ScriptGrain exposes 48 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 30 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScriptGrain
provider_slug: scriptgrain-com
slug: scriptgrain-com-agentic-access
source_filename: scriptgrain-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scriptgrain-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 16\n    acting: 32\n  by_consequence:\n    read: 16\n    write: 30\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guest\n  method: post\n  operationId: createGuestSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guest\n  method: get\n  operationId: getGuestSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles\n  method: get\n  operationId: listProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles\n  method: post\n  operationId: createProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/monitor\n  method: get\n  operationId: getVoiceMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/monitor/urls\n  method: post\n  operationId: addMonitorUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/monitor/urls/{urlId}\n  method: delete\n  operationId: removeMonitorUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n    \
  \  proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/profiles/{id}/monitor/run\n  method: post\n  operationId: runVoiceMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory\n  method: get\n  operationId: getMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/memory/sync\n  method: post\n  operationId: syncMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory/pieces\n  method: post\n  operationId: addMemoryPiece\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory/pieces/{item_id}\n  method: delete\n  operationId: forgetMemoryPiece\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory/settings\n  method: post\n  operationId: setMemorySettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory/units\n  method: post\n  operationId: addMemoryUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory/units/{unit_id}\n  method: post\n  operationId: updateMemoryUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/memory/units/{unit_id}\n  method: delete\n  operationId: deleteMemoryUnit\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/brains\n  method: get\n  operationId: listBrains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/brain\n  method: post\n  operationId: setBrain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/novelty\n  method: post\n  operationId: checkNovelty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}/next\n  method: get\n  operationId: whatNext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/rewrite-page\n  method: post\n  operationId: rewritePage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voice-match\n  method: post\n  operationId: scoreVoiceMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compare-voice\n  method: post\n  operationId: compareVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai-detect\n  method: post\n  operationId: aiDetect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outlines\n  method: post\n  operationId: createOutline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: get\n  operationId: listGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations\n  method: post\n  operationId: createGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/{id}\n  method: get\n  operationId: getGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{id}/edit\n  method: post\n  operationId:\
  \ saveEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/{id}/versions\n  method: get\n  operationId: listDraftVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{id}/versions/{version_id}/restore\n  method: post\n  operationId: restoreDraftVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/polish\n  method: post\n  operationId: polish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rewrite\n  method: post\n  operationId: rewrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/humanize\n  method: post\n  operationId: humanize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brief-templates\n  method: get\n  operationId: listBriefTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brief-templates\n  method: post\n  operationId: createBriefTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/brief-templates/{id}\n  method: delete\n  operationId: deleteBriefTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: post\n  operationId: createCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mimic\n\
  \  method: post\n  operationId: mimicBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/invoice\n  method: get\n  operationId: getLatestInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/portal-link\n  method: post\n  operationId: createPortalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout-link\n  method: post\n  operationId: createCheckoutLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scriptgrain-com/agentic-access/scriptgrain-com-agentic-access.yml
summary_line: 48 operations · 32 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Writing
- Voice
- Content Generation
- Software-as-a-Service
---
