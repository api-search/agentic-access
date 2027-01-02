---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: referralcode-com-categories-json-api-openapi.yml
  format: yaml
  label: ReferralCode.com Categories.json API
  slug: referralcode-com-categories-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-categories-json-api-openapi.yml
- filename: referralcode-com-deals-api-openapi.yml
  format: yaml
  label: ReferralCode.com Deals API
  slug: referralcode-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-deals-api-openapi.yml
- filename: referralcode-com-deals-json-api-openapi.yml
  format: yaml
  label: ReferralCode.com Deals.json API
  slug: referralcode-com-deals-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-deals-json-api-openapi.yml
- filename: referralcode-com-report-json-api-openapi.yml
  format: yaml
  label: ReferralCode.com Report.json API
  slug: referralcode-com-report-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-report-json-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReferralCode.com Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'ReferralCode.com exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReferralCode.com
provider_slug: referralcode-com
slug: referralcode-com-agentic-access
source_filename: referralcode-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/referralcode-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/deals.json\n  method: get\n  operationId: listDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/{slug}.json\n  method: get\n  operationId: getDeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories.json\n  method: get\n  operationId: listCategories\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/report.json\n  method: get\n  operationId: getReportStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/referralcode-com/agentic-access/referralcode-com-agentic-access.yml
summary_line: 4 operations
tags:
- Referrals
- Free
- No Auth
- Marketing
---
