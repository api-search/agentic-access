---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 12
api_specs:
- filename: 1clickimpact-com-account-api-openapi.yml
  format: yaml
  label: 1ClickImpact Account API
  slug: 1clickimpact-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-account-api-openapi.yml
- filename: 1clickimpact-com-ai-energy-api-openapi.yml
  format: yaml
  label: 1ClickImpact AI Energy API
  slug: 1clickimpact-com-ai-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-ai-energy-api-openapi.yml
- filename: 1clickimpact-com-impact-actions-api-openapi.yml
  format: yaml
  label: 1ClickImpact Impact Actions API
  slug: 1clickimpact-com-impact-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-impact-actions-api-openapi.yml
- filename: 1clickimpact-com-impact-data-api-openapi.yml
  format: yaml
  label: 1ClickImpact Impact Data API
  slug: 1clickimpact-com-impact-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-impact-data-api-openapi.yml
- filename: 1clickimpact-com-projects-api-openapi.yml
  format: yaml
  label: 1ClickImpact Projects API
  slug: 1clickimpact-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-projects-api-openapi.yml
- filename: 1clickimpact-com-records-api-openapi.yml
  format: yaml
  label: 1ClickImpact Records API
  slug: 1clickimpact-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-records-api-openapi.yml
- filename: 1clickimpact-com-tracking-api-openapi.yml
  format: yaml
  label: 1ClickImpact Tracking API
  slug: 1clickimpact-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-tracking-api-openapi.yml
- filename: 1clickimpact-com-webhooks-api-openapi.yml
  format: yaml
  label: 1ClickImpact Webhooks API
  slug: 1clickimpact-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-webhooks-api-openapi.yml
- filename: 1clickimpact-com-website-carbon-api-openapi.yml
  format: yaml
  label: 1ClickImpact Website Carbon API
  slug: 1clickimpact-com-website-carbon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-website-carbon-api-openapi.yml
consequence_counts:
  read: 12
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 1ClickImpact Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: '1ClickImpact exposes 18 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1ClickImpact
provider_slug: 1clickimpact-com
slug: 1clickimpact-com-agentic-access
source_filename: 1clickimpact-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/1clickimpact-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 12\n    acting: 6\n  by_consequence:\n    read: 12\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plant_tree\n  method: post\n  operationId: plantTree\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clean_ocean\n  method: post\n  operationId: cleanOcean\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/restore_coral\n  method: post\n  operationId: restoreCoral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capture_carbon\n  method: post\n  operationId: captureCarbon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donate_money\n  method: post\n  operationId: donateMoney\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cancel_impact\n  method: post\n  operationId: cancelImpact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/impact\n  method: get\n  operationId: getAggregatedImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/impact/daily\n  method: get\n  operationId: getDailyImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records\n  method: get\n  operationId: getRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_records\n  method: get\n  operationId: getCustomerRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers\n  method: get\n  operationId: getCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/track\n  method: get\n  operationId: trackImpact\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carbon\n  method: get\n  operationId: calculateWebsiteCarbon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai_energy/calculate\n  method: post\n  operationId: calculateAiEnergy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai_energy/options\n\
  \  method: get\n  operationId: getAiEnergyOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/1clickimpact-com/agentic-access/1clickimpact-com-agentic-access.yml
summary_line: 18 operations · 6 acting
tags:
- Company
- Sustainability
- Carbon Offsetting
- Tree Planting
- Climate
- ESG
- Donations
- Impact Tracking
---
