---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 18
api_specs:
- filename: esqcopilot-com-analytics-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Analytics API
  slug: esqcopilot-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-analytics-api-openapi.yml
- filename: esqcopilot-com-attorneys-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Attorneys API
  slug: esqcopilot-com-attorneys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-attorneys-api-openapi.yml
- filename: esqcopilot-com-availability-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Availability API
  slug: esqcopilot-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-availability-api-openapi.yml
- filename: esqcopilot-com-contact-requests-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Contact Requests API
  slug: esqcopilot-com-contact-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-contact-requests-api-openapi.yml
- filename: esqcopilot-com-events-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Events API
  slug: esqcopilot-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-events-api-openapi.yml
- filename: esqcopilot-com-feedback-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Feedback API
  slug: esqcopilot-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-feedback-api-openapi.yml
- filename: esqcopilot-com-health-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Health API
  slug: esqcopilot-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-health-api-openapi.yml
- filename: esqcopilot-com-legal-help-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Legal Help API
  slug: esqcopilot-com-legal-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-legal-help-api-openapi.yml
- filename: esqcopilot-com-listing-criteria-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Listing Criteria API
  slug: esqcopilot-com-listing-criteria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-listing-criteria-api-openapi.yml
- filename: esqcopilot-com-listing-reports-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Listing Reports API
  slug: esqcopilot-com-listing-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-listing-reports-api-openapi.yml
- filename: esqcopilot-com-matches-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Matches API
  slug: esqcopilot-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-matches-api-openapi.yml
- filename: esqcopilot-com-mcp-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine MCP API
  slug: esqcopilot-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-mcp-api-openapi.yml
- filename: esqcopilot-com-preferences-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Preferences API
  slug: esqcopilot-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-preferences-api-openapi.yml
- filename: esqcopilot-com-pricing-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Pricing API
  slug: esqcopilot-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-pricing-api-openapi.yml
- filename: esqcopilot-com-ready-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Ready API
  slug: esqcopilot-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-ready-api-openapi.yml
- filename: esqcopilot-com-referrals-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Referrals API
  slug: esqcopilot-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-referrals-api-openapi.yml
- filename: esqcopilot-com-search-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Search API
  slug: esqcopilot-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-search-api-openapi.yml
consequence_counts:
  physical: 3
  read: 18
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ESQ Matching Engine Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/contact-requests
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/listing-reports
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/referrals
operation_count: 28
overview: 'ESQ Matching Engine exposes 28 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 7 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ESQ Matching Engine
provider_slug: esqcopilot-com
slug: esqcopilot-com-agentic-access
source_filename: esqcopilot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: generated\nsource: openapi/esqcopilot-com-openapi.json, openapi/esqcopilot-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 18\n    acting: 10\n  by_consequence:\n    read: 18\n    write: 7\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/attorneys/search\n  method: post\n  operationId: search_attorneys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attorneys/search\n  method: post\n  operationId: search_attorneys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/search/filters\n  method: post\n  operationId: get_search_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attorneys/compare\n  method: post\n  operationId: compare_attorneys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pricing/estimates\n  method: post\n  operationId: estimate_legal_cost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/availability/check\n  method: post\n  operationId: check_attorney_availability\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact-requests/preview\n  method: post\n  operationId: preview_client_message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact-requests\n  method: post\n  operationId: send_client_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/listing-criteria\n  method: put\n  operationId: update_listing_criteria\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: submit_listing_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/listing-reports\n  method: post\n  operationId: report_listing_error\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/legal-help/alternatives\n  method: post\n  operationId: get_legal_help_alternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches\n  method: post\n  operationId: search_attorneys_older_path_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches/requirements\n  method: post\n  operationId: get_search_filters_older_path_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/referrals/prepare\n  method: post\n  operationId: preview_client_message_older_path_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/referrals\n  method:\
  \ post\n  operationId: send_client_message_older_path_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/preferences\n  method: put\n  operationId: update_listing_criteria_older_path_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attorneys/{attorneyId}\n  method: get\n  operationId: get_attorney_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/contact-requests/{id}\n  method: get\n  operationId: get_contact_request_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/referrals/{id}\n  method: get\n  operationId: get_contact_request_status_older_path\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: ingest_event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/north-star\n  method: get\n  operationId: analytics_north_star\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/performance\n  method: get\n  operationId: analytics_performance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/satisfaction\n  method: get\n  operationId: analytics_satisfaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/searches\n  method: get\n  operationId: analytics_searches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/esqcopilot-com/agentic-access/esqcopilot-com-agentic-access.yml
summary_line: 28 operations · 10 acting
tags:
- Company
- LegalTech
- SearchEngine
- AI
- OpenLegalIntake
---
