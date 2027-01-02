---
acting_count: 34
action_class_counts:
  acting: 34
api_specs:
- filename: recomma-ai-action-api-openapi.yml
  format: yaml
  label: Recomma Action API
  slug: recomma-ai-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-action-api-openapi.yml
- filename: recomma-ai-agent-api-openapi.yml
  format: yaml
  label: Recomma Agent API
  slug: recomma-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-agent-api-openapi.yml
- filename: recomma-ai-billing-api-openapi.yml
  format: yaml
  label: Recomma Billing API
  slug: recomma-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-billing-api-openapi.yml
- filename: recomma-ai-brand-api-openapi.yml
  format: yaml
  label: Recomma Brand API
  slug: recomma-ai-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-brand-api-openapi.yml
- filename: recomma-ai-chat-api-openapi.yml
  format: yaml
  label: Recomma Chat API
  slug: recomma-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-chat-api-openapi.yml
- filename: recomma-ai-impact-api-openapi.yml
  format: yaml
  label: Recomma Impact API
  slug: recomma-ai-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-impact-api-openapi.yml
- filename: recomma-ai-keyword-api-openapi.yml
  format: yaml
  label: Recomma Keyword API
  slug: recomma-ai-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-keyword-api-openapi.yml
- filename: recomma-ai-overview-api-openapi.yml
  format: yaml
  label: Recomma Overview API
  slug: recomma-ai-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-overview-api-openapi.yml
- filename: recomma-ai-project-api-openapi.yml
  format: yaml
  label: Recomma Project API
  slug: recomma-ai-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-project-api-openapi.yml
- filename: recomma-ai-prompt-api-openapi.yml
  format: yaml
  label: Recomma Prompt API
  slug: recomma-ai-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-prompt-api-openapi.yml
- filename: recomma-ai-referral-api-openapi.yml
  format: yaml
  label: Recomma Referral API
  slug: recomma-ai-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-referral-api-openapi.yml
- filename: recomma-ai-site-api-openapi.yml
  format: yaml
  label: Recomma Site API
  slug: recomma-ai-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-site-api-openapi.yml
- filename: recomma-ai-source-api-openapi.yml
  format: yaml
  label: Recomma Source API
  slug: recomma-ai-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-source-api-openapi.yml
- filename: recomma-ai-watch-api-openapi.yml
  format: yaml
  label: Recomma Watch API
  slug: recomma-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-watch-api-openapi.yml
consequence_counts:
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Recomma Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Recomma exposes 34 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Recomma
provider_slug: recomma-ai
slug: recomma-ai-agentic-access
source_filename: recomma-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/recomma-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    acting: 34\n  by_consequence:\n    write: 34\n  human_in_the_loop_required: 0\noperations:\n- path: /action/detail\n  method: post\n  operationId: action.detail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /action/list\n  method: post\n  operationId: action.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/brief\n  method: post\n  operationId: agent.brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/checkPage\n  method: post\n  operationId: agent.checkPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/fixPacket\n  method: post\n  operationId: agent.fixPacket\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/report\n  method: post\n  operationId: agent.report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/setup\n  method: post\n  operationId: agent.setup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/plan\n  method: post\n  operationId: billing.plan\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand/list\n  method: post\n  operationId: brand.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/export\n  method: post\n  operationId: chat.export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/get\n  method: post\n  operationId: chat.get\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/list\n  method: post\n  operationId: chat.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /impact/series\n  method: post\n  operationId: impact.series\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keyword/headline\n  method:\
  \ post\n  operationId: keyword.headline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keyword/list\n  method: post\n  operationId: keyword.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keyword/summary\n  method: post\n  operationId: keyword.summary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /overview/summary\n  method: post\n  operationId: overview.summary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /project/get\n  method: post\n  operationId: project.get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /project/list\n  method: post\n  operationId: project.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /prompt/detail\n  method: post\n  operationId: prompt.detail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompt/list\n  method: post\n  operationId: prompt.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompt/sources\n  method: post\n  operationId: prompt.sources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompt/standing\n  method: post\n  operationId: prompt.standing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referral/channels\n  method: post\n  operationId: referral.channels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referral/overview\n  method: post\n  operationId: referral.overview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referral/pages\n  method: post\n  operationId: referral.pages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /site/findings\n  method: post\n  operationId: site.findings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /site/summary\n  method: post\n  operationId: site.summary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /source/domainDetail\n  method: post\n  operationId: source.domainDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /source/list\n  method: post\n  operationId: source.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /source/movers\n  method: post\n  operationId: source.movers\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /source/urlDetail\n  method: post\n  operationId: source.urlDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watch/events\n  method: post\n  operationId: watch.events\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watch/list\n  method: post\n  operationId: watch.list\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/recomma-ai/agentic-access/recomma-ai-agentic-access.yml
summary_line: 34 operations · 34 acting
tags:
- AI Search
- Brand Visibility
- SEO
---
