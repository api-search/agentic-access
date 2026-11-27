---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 20
api_specs:
- filename: kunkafa-com-account-links-api-openapi.yml
  format: yaml
  label: Kunkafa Account Links API
  slug: kunkafa-com-account-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-account-links-api-openapi.yml
- filename: kunkafa-com-articles-json-api-openapi.yml
  format: yaml
  label: Kunkafa Articles.json API
  slug: kunkafa-com-articles-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-articles-json-api-openapi.yml
- filename: kunkafa-com-authenticated-integrations-api-openapi.yml
  format: yaml
  label: Kunkafa Authenticated integrations API
  slug: kunkafa-com-authenticated-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-authenticated-integrations-api-openapi.yml
- filename: kunkafa-com-glossary-api-openapi.yml
  format: yaml
  label: Kunkafa Glossary API
  slug: kunkafa-com-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-glossary-api-openapi.yml
- filename: kunkafa-com-markets-json-api-openapi.yml
  format: yaml
  label: Kunkafa Markets.json API
  slug: kunkafa-com-markets-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-markets-json-api-openapi.yml
- filename: kunkafa-com-plans-api-openapi.yml
  format: yaml
  label: Kunkafa Plans API
  slug: kunkafa-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-plans-api-openapi.yml
- filename: kunkafa-com-plans-json-api-openapi.yml
  format: yaml
  label: Kunkafa Plans.json API
  slug: kunkafa-com-plans-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-plans-json-api-openapi.yml
- filename: kunkafa-com-reports-api-openapi.yml
  format: yaml
  label: Kunkafa Reports API
  slug: kunkafa-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-reports-api-openapi.yml
- filename: kunkafa-com-sitemap-markets-xml-api-openapi.yml
  format: yaml
  label: Kunkafa Sitemap Markets.xml API
  slug: kunkafa-com-sitemap-markets-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-sitemap-markets-xml-api-openapi.yml
- filename: kunkafa-com-stats-json-api-openapi.yml
  format: yaml
  label: Kunkafa Stats.json API
  slug: kunkafa-com-stats-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-stats-json-api-openapi.yml
- filename: kunkafa-com-well-known-api-openapi.yml
  format: yaml
  label: Kunkafa .well Known API
  slug: kunkafa-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-well-known-api-openapi.yml
- filename: kunkafa-com-widgets-api-openapi.yml
  format: yaml
  label: Kunkafa Widgets API
  slug: kunkafa-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kunkafa-com/openapi/kunkafa-com-widgets-api-openapi.yml
consequence_counts:
  read: 20
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kunkafa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Kunkafa exposes 24 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kunkafa
provider_slug: kunkafa-com
slug: kunkafa-com-agentic-access
source_filename: kunkafa-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/kunkafa-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 20\n    acting: 4\n  by_consequence:\n    read: 20\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/stats.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plans.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/articles.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/index.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{market}/full.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widgets/snapshot.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widgets/history.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widgets/events\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sitemap-markets.xml\n  method: get\n  operationId: getWidgetMarketSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widgets/questions.json\n  method: get\n  operationId: publicWidgetQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets\n  method: get\n  operationId: getKunkafaMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - markets:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/outlooks\n  method: post\n  operationId: getKunkafaOutlooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outlooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/{slug}/performance\n  method: get\n  operationId: getKunkafaPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - performance:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/{slug}/results\n  method: get\n  operationId: getKunkafaResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - results:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getKunkafaUsage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - usage:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: kunkafaMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: discoverKunkafaMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/api/v1\n  method: get\n  operationId: discoverKunkafaApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans\n\
  \  method: get\n  operationId: integrationPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account-links\n  method: get\n  operationId: integrationAccountLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/following\n  method: post\n  operationId: followKunkafaMarket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - following:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/following/{slug}\n  method: delete\n  operationId: unfollowKunkafaMarket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - following:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/glossary\n  method: get\n  operationId: integrationGlossary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kunkafa-com/agentic-access/kunkafa-com-agentic-access.yml
summary_line: 24 operations · 4 acting
tags:
- Artificial Intelligence
- Finance
- Market Forecasts
- Cryptocurrency
- Predictive Analytics
- Company
---
