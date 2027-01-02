---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 1
api_specs:
- filename: pryvx-call-forwarding-check-api-openapi.yml
  format: yaml
  label: Pryvx Call Forwarding Check API
  slug: pryvx-call-forwarding-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-call-forwarding-check-api-openapi.yml
- filename: pryvx-combined-check-api-openapi.yml
  format: yaml
  label: Pryvx Combined Check API
  slug: pryvx-combined-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-combined-check-api-openapi.yml
- filename: pryvx-device-swap-check-api-openapi.yml
  format: yaml
  label: Pryvx Device Swap Check API
  slug: pryvx-device-swap-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-device-swap-check-api-openapi.yml
- filename: pryvx-fraud-contributions-api-openapi.yml
  format: yaml
  label: Pryvx Fraud Contributions API
  slug: pryvx-fraud-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-fraud-contributions-api-openapi.yml
- filename: pryvx-fraud-risk-score-api-openapi.yml
  format: yaml
  label: Pryvx Fraud Risk Score API
  slug: pryvx-fraud-risk-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-fraud-risk-score-api-openapi.yml
- filename: pryvx-high-risk-region-check-api-openapi.yml
  format: yaml
  label: Pryvx High Risk Region Check API
  slug: pryvx-high-risk-region-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-high-risk-region-check-api-openapi.yml
- filename: pryvx-kyc-tenure-check-api-openapi.yml
  format: yaml
  label: Pryvx Kyc Tenure Check API
  slug: pryvx-kyc-tenure-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-kyc-tenure-check-api-openapi.yml
- filename: pryvx-location-verify-api-openapi.yml
  format: yaml
  label: Pryvx Location Verify API
  slug: pryvx-location-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-location-verify-api-openapi.yml
- filename: pryvx-number-on-social-bulk-check-api-openapi.yml
  format: yaml
  label: Pryvx Number On Social Bulk Check API
  slug: pryvx-number-on-social-bulk-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-number-on-social-bulk-check-api-openapi.yml
- filename: pryvx-number-on-social-check-api-openapi.yml
  format: yaml
  label: Pryvx Number On Social Check API
  slug: pryvx-number-on-social-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-number-on-social-check-api-openapi.yml
- filename: pryvx-silentid-exchange-api-openapi.yml
  format: yaml
  label: Pryvx Silentid Exchange API
  slug: pryvx-silentid-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-silentid-exchange-api-openapi.yml
- filename: pryvx-silentid-start-api-openapi.yml
  format: yaml
  label: Pryvx Silentid Start API
  slug: pryvx-silentid-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-silentid-start-api-openapi.yml
- filename: pryvx-silentid-status-api-openapi.yml
  format: yaml
  label: Pryvx Silentid Status API
  slug: pryvx-silentid-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-silentid-status-api-openapi.yml
- filename: pryvx-sim-swap-bulk-check-api-openapi.yml
  format: yaml
  label: Pryvx Sim Swap Bulk Check API
  slug: pryvx-sim-swap-bulk-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-sim-swap-bulk-check-api-openapi.yml
- filename: pryvx-sim-swap-check-api-openapi.yml
  format: yaml
  label: Pryvx Sim Swap Check API
  slug: pryvx-sim-swap-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-sim-swap-check-api-openapi.yml
- filename: pryvx-sim-swap-retrieve-date-api-openapi.yml
  format: yaml
  label: Pryvx Sim Swap Retrieve Date API
  slug: pryvx-sim-swap-retrieve-date-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pryvx/openapi/pryvx-sim-swap-retrieve-date-api-openapi.yml
consequence_counts:
  read: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pryvx Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Pryvx exposes 16 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pryvx
provider_slug: pryvx
slug: pryvx-agentic-access
source_filename: pryvx-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/pryvx-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 15\n    connected: 1\n  by_consequence:\n    write: 15\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sim-swap-check\n  method: post\n  operationId: sim_swap_check_v1_sim_swap_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sim-swap-retrieve-date\n  method: post\n  operationId: sim_swap_retrieve_date_v1_sim_swap_retrieve_date_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/location-verify\n  method: post\n  operationId: location_verify_v1_location_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/number-on-social-check\n  method: post\n  operationId: number_on_social_check_v1_number_on_social_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/device-swap-check\n  method: post\n  operationId: device_swap_check_v1_device_swap_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/high-risk-region-check\n  method: post\n  operationId: high_risk_region_check_v1_high_risk_region_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kyc-tenure-check\n  method: post\n  operationId: kyc_tenure_check_v1_kyc_tenure_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/call-forwarding-check\n  method: post\n  operationId: call_forwarding_check_v1_call_forwarding_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/combined-check\n  method: post\n  operationId: combined_check_v1_combined_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sim-swap-bulk-check\n\
  \  method: post\n  operationId: sim_swap_bulk_v1_sim_swap_bulk_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/number-on-social-bulk-check\n  method: post\n  operationId: number_on_social_bulk_v1_number_on_social_bulk_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/silentid-start\n  method: post\n  operationId: silentid_start_v1_silentid_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/silentid-exchange\n  method: post\n  operationId: silentid_exchange_v1_silentid_exchange_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/silentid-status/{session_id}\n  method: get\n  operationId: silentid_status_v1_silentid_status__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fraud-contributions\n  method: post\n  operationId: fraud_contributions_v1_fraud_contributions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fraud-risk-score\n  method: post\n  operationId: fraud_risk_score_v1_fraud_risk_score_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pryvx/agentic-access/pryvx-agentic-access.yml
summary_line: 16 operations · 15 acting
tags:
- Company
- Artificial Intelligence
- Privacy
- Data Collaboration
- Federated Learning
---
