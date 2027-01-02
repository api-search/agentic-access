---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 30
api_specs:
- filename: fastcac-com-account-api-openapi.yml
  format: yaml
  label: FastCAC Account API
  slug: fastcac-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-account-api-openapi.yml
- filename: fastcac-com-balance-api-openapi.yml
  format: yaml
  label: FastCAC Balance API
  slug: fastcac-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-balance-api-openapi.yml
- filename: fastcac-com-identities-api-openapi.yml
  format: yaml
  label: FastCAC Identities API
  slug: fastcac-com-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-identities-api-openapi.yml
- filename: fastcac-com-lookup-api-openapi.yml
  format: yaml
  label: FastCAC Lookup API
  slug: fastcac-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-lookup-api-openapi.yml
- filename: fastcac-com-monitoring-api-openapi.yml
  format: yaml
  label: FastCAC Monitoring API
  slug: fastcac-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-monitoring-api-openapi.yml
- filename: fastcac-com-names-api-openapi.yml
  format: yaml
  label: FastCAC Names API
  slug: fastcac-com-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-names-api-openapi.yml
- filename: fastcac-com-post-incorporation-api-openapi.yml
  format: yaml
  label: FastCAC Post Incorporation API
  slug: fastcac-com-post-incorporation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-post-incorporation-api-openapi.yml
- filename: fastcac-com-registrations-api-openapi.yml
  format: yaml
  label: FastCAC Registrations API
  slug: fastcac-com-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-registrations-api-openapi.yml
- filename: fastcac-com-test-helpers-api-openapi.yml
  format: yaml
  label: FastCAC Test helpers API
  slug: fastcac-com-test-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-test-helpers-api-openapi.yml
- filename: fastcac-com-verification-api-openapi.yml
  format: yaml
  label: FastCAC Verification API
  slug: fastcac-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-verification-api-openapi.yml
- filename: fastcac-com-webhook-events-api-openapi.yml
  format: yaml
  label: FastCAC Webhook events API
  slug: fastcac-com-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-webhook-events-api-openapi.yml
- filename: fastcac-com-webhooks-api-openapi.yml
  format: yaml
  label: FastCAC Webhooks API
  slug: fastcac-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 30
  safety-critical: 1
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FastCAC Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /businesses/monitors/{monitor_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /test_helpers/deposits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/endpoints/{endpoint_id}/test-events
operation_count: 56
overview: 'FastCAC exposes 56 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 23 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FastCAC
provider_slug: fastcac-com
slug: fastcac-com-agentic-access
source_filename: fastcac-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/fastcac-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    connected: 30\n    acting: 26\n  by_consequence:\n    read: 30\n    write: 23\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /ping\n  method: get\n  operationId: ping_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization\n  method: get\n  operationId: organization_organization_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /businesses/categories\n  method: get\n  operationId: categories_businesses_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/names/availability\n  method: post\n  operationId: name_availability_businesses_names_availability_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/registrations\n  method: post\n  operationId: create_businesses_registrations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /businesses/registrations\n  method: get\n  operationId: list_registrations_businesses_registrations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/registrations/{registration_id}\n  method: get\n  operationId: get_registration_businesses_registrations__registration_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/registrations/{registration_id}\n  method: patch\n  operationId: update_businesses_registrations__registration_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /businesses/registrations/{registration_id}/submissions\n  method: post\n  operationId: submit_businesses_registrations__registration_id__submissions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/registrations/{registration_id}/documents\n  method: post\n  operationId: upload_document_businesses_registrations__registration_id__documents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/registrations/{registration_id}/documents\n  method: get\n  operationId: list_documents_businesses_registrations__registration_id__documents_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/registrations/{registration_id}/queries\n  method: get\n  operationId: list_queries_businesses_registrations__registration_id__queries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/registrations/{registration_id}/certificate\n  method: get\n  operationId: certificate_businesses_registrations__registration_id__certificate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/registrations/{registration_id}/status-report\n  method: get\n  operationId: status_report_businesses_registrations__registration_id__status_report_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /test_helpers/businesses/registrations/{registration_id}\n  method: patch\n  operationId: advance_test_helpers_businesses_registrations__registration_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /identities/nin_lookups\n  method: post\n  operationId: create_nin_lookup_identities_nin_lookups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /identities/nin_lookups/{nin_lookup_id}\n  method: get\n  operationId: get_nin_lookup_identities_nin_lookups__nin_lookup_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/nin_lookups/{nin_lookup_id}\n  method: delete\n  operationId: erase_nin_lookup_identities_nin_lookups__nin_lookup_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/search\n  method: get\n  operationId: search_businesses_businesses_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/lookups\n  method: post\n  operationId: create_cac_lookup_businesses_lookups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/lookups/{cac_lookup_id}\n  method: get\n  operationId: get_cac_lookup_businesses_lookups__cac_lookup_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/lookups/{cac_lookup_id}\n  method: delete\n  operationId: erase_cac_lookup_businesses_lookups__cac_lookup_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annual-returns\n  method: get\n  operationId: get_annual_returns_annual_returns_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /annual-returns/prices\n  method: get\n  operationId: get_annual_returns_prices_annual_returns_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /annual-returns/filings\n  method: post\n  operationId: create_filing_annual_returns_filings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annual-returns/filings\n  method: get\n  operationId: list_filings_annual_returns_filings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /annual-returns/filings/{filing_id}\n  method: get\n  operationId: get_filing_annual_returns_filings__filing_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /annual-returns/filings/{filing_id}/retries\n  method: post\n  operationId: retry_filing_annual_returns_filings__filing_id__retries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annual-returns/filings/{filing_id}/cancellations\n  method: post\n  operationId: cancel_filing_annual_returns_filings__filing_id__cancellations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annual-returns/filings/{filing_id}/years/{year}/acknowledgement\n  method: get\n  operationId: get_acknowledgement_annual_returns_filings__filing_id__years__year__acknowledgement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/verifications\n  method: post\n  operationId: create_verification_businesses_verifications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/verifications/{verification_id}\n  method: get\n  operationId: get_verification_businesses_verifications__verification_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/verifications/{verification_id}\n  method: delete\n  operationId: erase_verification_businesses_verifications__verification_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/monitors\n  method: post\n  operationId: create_monitor_businesses_monitors_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/monitors\n  method: get\n\
  \  operationId: list_monitors_businesses_monitors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/monitors/{monitor_id}\n  method: get\n  operationId: get_monitor_businesses_monitors__monitor_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/monitors/{monitor_id}\n  method: delete\n  operationId: delete_monitor_businesses_monitors__monitor_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /test_helpers/businesses/monitors/{monitor_id}/changes\n  method: post\n  operationId:\
  \ change_test_monitor_test_helpers_businesses_monitors__monitor_id__changes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: balance_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance/transactions\n  method: get\n  operationId: transactions_balance_transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /test_helpers/deposits\n  method: post\n  operationId: test_deposit_test_helpers_deposits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/event-types\n  method: get\n  operationId: event_types_webhooks_event_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints\n  method: get\n  operationId: list_endpoints_webhooks_endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints\n  method: post\n  operationId: create_endpoint_webhooks_endpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/endpoints/{endpoint_id}\n  method: get\n  operationId: get_endpoint_webhooks_endpoints__endpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints/{endpoint_id}\n  method: patch\n  operationId: update_endpoint_webhooks_endpoints__endpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/endpoints/{endpoint_id}\n  method: delete\n  operationId: delete_endpoint_webhooks_endpoints__endpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/endpoints/{endpoint_id}/secret\n  method: get\n  operationId: get_secret_webhooks_endpoints__endpoint_id__secret_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints/{endpoint_id}/secrets\n  method: post\n  operationId: rotate_secret_webhooks_endpoints__endpoint_id__secrets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/endpoints/{endpoint_id}/test-events\n  method: post\n  operationId: send_test_webhooks_endpoints__endpoint_id__test_events_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/endpoints/{endpoint_id}/stats\n  method: get\n  operationId: stats_webhooks_endpoints__endpoint_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints/{endpoint_id}/attempts\n  method: get\n  operationId: attempts_webhooks_endpoints__endpoint_id__attempts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints/{endpoint_id}/redeliveries\n  method: post\n  operationId: recover_webhooks_endpoints__endpoint_id__redeliveries_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/events\n  method: get\n  operationId: list_events_webhooks_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/events/{event_id}\n  method: get\n  operationId: get_event_webhooks_events__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/events/{event_id}/deliveries\n  method: post\n  operationId: resend_webhooks_events__event_id__deliveries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fastcac-com/agentic-access/fastcac-com-agentic-access.yml
summary_line: 56 operations · 26 acting · 1 human-in-the-loop
tags:
- Company
- Business Registration
- Nigeria
- FinTech
- AI Assistant
---
