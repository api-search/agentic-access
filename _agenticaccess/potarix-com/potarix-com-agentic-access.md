---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: potarix-com-account-api-openapi.yml
  format: yaml
  label: Potarix Account API
  slug: potarix-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-account-api-openapi.yml
- filename: potarix-com-admin-api-openapi.yml
  format: yaml
  label: Potarix Admin API
  slug: potarix-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-admin-api-openapi.yml
- filename: potarix-com-billing-api-openapi.yml
  format: yaml
  label: Potarix Billing API
  slug: potarix-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-billing-api-openapi.yml
- filename: potarix-com-enrich-api-openapi.yml
  format: yaml
  label: Potarix Enrich API
  slug: potarix-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrich-api-openapi.yml
- filename: potarix-com-enrichment-api-openapi.yml
  format: yaml
  label: Potarix Enrichment API
  slug: potarix-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrichment-api-openapi.yml
- filename: potarix-com-health-api-openapi.yml
  format: yaml
  label: Potarix Health API
  slug: potarix-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-health-api-openapi.yml
- filename: potarix-com-ledger-api-openapi.yml
  format: yaml
  label: Potarix Ledger API
  slug: potarix-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-ledger-api-openapi.yml
consequence_counts:
  physical: 2
  read: 12
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Potarix Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/api-keys/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout-session
operation_count: 21
overview: 'Potarix exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 6 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Potarix
provider_slug: potarix-com
slug: potarix-com-agentic-access
source_filename: potarix-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/potarix-com-enricher.yaml, openapi/potarix-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 12\n    acting: 9\n  by_consequence:\n    read: 12\n    write: 6\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /find-website\n  method: post\n  operationId: findWebsite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find-email/person\n  method: post\n  operationId: findEmailPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find-email/decision-maker\n  method: post\n  operationId: findEmailDecisionMaker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find-email/linkedin\n  method: post\n  operationId: findEmailLinkedin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find-email/company\n  method: post\n  operationId: findEmailCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find-all\n  method: post\n  operationId: findAll\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/signup\n  method: post\n  operationId: authSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - enricher:all\n- path: /auth/api-keys\n  method: post\n  operationId: authMintApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - enricher:all\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - enricher:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/products\n  method: get\n  operationId: listBillingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - enricher:all\n- path: /billing/checkout-session\n  method: post\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - enricher:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - enricher:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/topup\n  method: post\n  operationId: topupCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - enricher:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger/today\n  method: get\n  operationId: today_ledger_today_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrich\n  method: post\n  operationId: enrich_company_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrich/simple\n  method: post\n  operationId: enrich_company_simple_enrich_simple_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /admin/api-keys\n  method: get\n  operationId: list_api_keys_endpoint_admin_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/api-keys\n  method: post\n  operationId: create_api_key_endpoint_admin_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/api-keys/revoke\n  method: post\n  operationId: revoke_api_key_endpoint_admin_api_keys_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/potarix-com/agentic-access/potarix-com-agentic-access.yml
summary_line: 21 operations · 9 acting · 1 human-in-the-loop
tags:
- Company
- Data
- Startups
- Funding
- Research
---
