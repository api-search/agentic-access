---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 18
api_specs:
- filename: legalize-dev-changes-api-openapi.yml
  format: yaml
  label: Legalize Changes API
  slug: legalize-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-changes-api-openapi.yml
- filename: legalize-dev-countries-api-openapi.yml
  format: yaml
  label: Legalize Countries API
  slug: legalize-dev-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-countries-api-openapi.yml
- filename: legalize-dev-health-api-openapi.yml
  format: yaml
  label: Legalize Health API
  slug: legalize-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-health-api-openapi.yml
- filename: legalize-dev-jurisdictions-api-openapi.yml
  format: yaml
  label: Legalize Jurisdictions API
  slug: legalize-dev-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-jurisdictions-api-openapi.yml
- filename: legalize-dev-law-types-api-openapi.yml
  format: yaml
  label: Legalize Law Types API
  slug: legalize-dev-law-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-law-types-api-openapi.yml
- filename: legalize-dev-laws-api-openapi.yml
  format: yaml
  label: Legalize Laws API
  slug: legalize-dev-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-laws-api-openapi.yml
- filename: legalize-dev-stats-api-openapi.yml
  format: yaml
  label: Legalize Stats API
  slug: legalize-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-stats-api-openapi.yml
- filename: legalize-dev-webhooks-api-openapi.yml
  format: yaml
  label: Legalize Webhooks API
  slug: legalize-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalize-dev/openapi/legalize-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Legalize Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{endpoint_id}/test
operation_count: 24
overview: 'Legalize exposes 24 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Legalize
provider_slug: legalize-dev
slug: legalize-dev-agentic-access
source_filename: legalize-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/legalize-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 18\n    acting: 6\n  by_consequence:\n    read: 18\n    write: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: health_check_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries\n  method: get\n  operationId: api_countries_api_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/v1/{country}/jurisdictions\n  method: get\n  operationId: api_jurisdictions_api_v1__country__jurisdictions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws\n  method: get\n  operationId: api_list_laws_api_v1__country__laws_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}/meta\n  method: get\n  operationId: api_get_law_meta_api_v1__country__laws__law_id__meta_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}/reforms\n  method: get\n  operationId: api_get_reforms_api_v1__country__laws__law_id__reforms_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}/commits\n  method: get\n  operationId: api_get_commits_api_v1__country__laws__law_id__commits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}/at\n  method: get\n  operationId: api_law_at_date_api_v1__country__laws__law_id__at_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}/at/{sha}\n  method: get\n  operationId: api_law_at_commit_api_v1__country__laws__law_id__at__sha__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/law-types\n  method: get\n \
  \ operationId: api_law_types_api_v1__country__law_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/stats\n  method: get\n  operationId: api_stats_api_v1__country__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/changes\n  method: get\n  operationId: api_changes_api_v1__country__changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}/diff\n  method: get\n  operationId: api_diff_law_api_v1__country__laws__law_id__diff_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{country}/laws/{law_id}\n\
  \  method: get\n  operationId: api_get_law_api_v1__country__laws__law_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: list_endpoints_api_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: create_endpoint_api_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/preview\n  method: post\n  operationId: preview_endpoint_api_v1_webhooks_preview_post\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{endpoint_id}\n  method: get\n  operationId: get_endpoint_api_v1_webhooks__endpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{endpoint_id}\n  method: patch\n  operationId: update_endpoint_api_v1_webhooks__endpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{endpoint_id}\n  method: delete\n  operationId: delete_endpoint_api_v1_webhooks__endpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{endpoint_id}/deliveries\n  method: get\n  operationId: list_deliveries_api_v1_webhooks__endpoint_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{endpoint_id}/deliveries/{delivery_id}/retry\n  method: post\n  operationId: retry_failed_delivery_api_v1_webhooks__endpoint_id__deliveries__delivery_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{endpoint_id}/rotate\n  method: post\n  operationId: rotate_secret_api_v1_webhooks__endpoint_id__rotate_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{endpoint_id}/test\n  method: post\n  operationId: send_test_event_api_v1_webhooks__endpoint_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/legalize-dev/agentic-access/legalize-dev-agentic-access.yml
summary_line: 24 operations · 6 acting
tags:
- Open Legislation
- Open Source
- Data
- Transparency
- Legal Tech
---
