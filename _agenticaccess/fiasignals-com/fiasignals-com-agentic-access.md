---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 25
api_specs:
- filename: fiasignals-com-a2a-audit-api-openapi.yml
  format: yaml
  label: Fia & Greed A2a Audit API
  slug: fiasignals-com-a2a-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-a2a-audit-api-openapi.yml
- filename: fiasignals-com-audit-api-openapi.yml
  format: yaml
  label: Fia & Greed Audit API
  slug: fiasignals-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-audit-api-openapi.yml
- filename: fiasignals-com-due-diligence-api-openapi.yml
  format: yaml
  label: Fia & Greed Due Diligence API
  slug: fiasignals-com-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-due-diligence-api-openapi.yml
- filename: fiasignals-com-gas-api-openapi.yml
  format: yaml
  label: Fia & Greed Gas API
  slug: fiasignals-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-gas-api-openapi.yml
- filename: fiasignals-com-healthz-api-openapi.yml
  format: yaml
  label: Fia & Greed Healthz API
  slug: fiasignals-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-healthz-api-openapi.yml
- filename: fiasignals-com-intelligence-x402-api-openapi.yml
  format: yaml
  label: Fia & Greed Intelligence (x402) API
  slug: fiasignals-com-intelligence-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-intelligence-x402-api-openapi.yml
- filename: fiasignals-com-research-api-openapi.yml
  format: yaml
  label: Fia & Greed Research API
  slug: fiasignals-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-research-api-openapi.yml
- filename: fiasignals-com-revenue-api-openapi.yml
  format: yaml
  label: Fia & Greed Revenue API
  slug: fiasignals-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-revenue-api-openapi.yml
- filename: fiasignals-com-risk-check-mvp-api-openapi.yml
  format: yaml
  label: Fia & Greed Risk Check Mvp API
  slug: fiasignals-com-risk-check-mvp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-risk-check-mvp-api-openapi.yml
- filename: fiasignals-com-yield-api-openapi.yml
  format: yaml
  label: Fia & Greed Yield API
  slug: fiasignals-com-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-yield-api-openapi.yml
consequence_counts:
  read: 25
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fia & Greed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Fia & Greed exposes 32 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fia & Greed
provider_slug: fiasignals-com
slug: fiasignals-com-agentic-access
source_filename: fiasignals-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fiasignals-com-a2a-audit-api-openapi.yml, openapi/fiasignals-com-audit-api-openapi.yml,\n  openapi/fiasignals-com-due-diligence-api-openapi.yml, openapi/fiasignals-com-gas-api-openapi.yml,\n  openapi/fiasignals-com-healthz-api-openapi.yml, openapi/fiasignals-com-intelligence-x402-api-openapi.yml,\n  openapi/fiasignals-com-research-api-openapi.yml, openapi/fiasignals-com-revenue-api-openapi.yml,\n  openapi/fiasignals-com-risk-check-mvp-api-openapi.yml, openapi/fiasignals-com-yield-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 7\n    connected: 25\n  by_consequence:\n    write: 7\n    read: 25\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /v1/a2a-launch-check\n  method: post\n  operationId: launch_check_v1_a2a_launch_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/a2a-integration-audit\n  method: post\n  operationId: integration_audit_v1_a2a_integration_audit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/a2a-integration-audit/seams\n  method: get\n  operationId: integration_seams_v1_a2a_integration_audit_seams_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/audit/report\n  method: post\n  operationId: submit_audit_job_v1_audit_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audit/status/{job_id}\n  method: get\n  operationId: get_audit_status_v1_audit_status__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/report/{job_id}\n  method: get\n  operationId: get_audit_report_v1_audit_report__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/quick/{address}\n  method: get\n  operationId: quick_check_v1_audit_quick__address__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dd/report\n  method: post\n  operationId: submit_due_diligence_report_v1_dd_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dd/status/{job_id}\n  method: get\n  operationId: get_due_diligence_status_v1_dd_status__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dd/report/{job_id}\n  method: get\n  operationId: get_due_diligence_report_v1_dd_report__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/dd/quick/{symbol}\n  method: get\n  operationId: get_quick_snapshot_v1_dd_quick__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/prices\n  method: get\n  operationId: get_all_prices_v1_gas_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/prices/{chain}\n  method: get\n  operationId: get_chain_price_v1_gas_prices__chain__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/estimate\n  method: post\n  operationId: estimate_cost_v1_gas_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/gas/compare/{tx_type}\n  method: get\n  operationId: compare_costs_v1_gas_compare__tx_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/history/{chain}\n  method: get\n  operationId: history_v1_gas_history__chain__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/cheapest/{tx_type}\n  method: get\n  operationId: cheapest_chain_v1_gas_cheapest__tx_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/regime\n\
  \  method: get\n  operationId: get_regime_v1_intelligence_regime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/regime/free\n  method: get\n  operationId: get_regime_free_v1_intelligence_regime_free_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/funding\n  method: get\n  operationId: get_funding_v1_intelligence_funding_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/liquidation-zones\n  method: get\n  operationId: get_liquidation_zones_v1_intelligence_liquidation_zones_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/research/synthesise\n  method: post\n  operationId: synthesise_v1_research_synthesise_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/status/{job_id}\n  method: get\n  operationId: status_v1_research_status__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/report/{job_id}\n  method: get\n  operationId: report_v1_research_report__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/topics\n  method: get\n  operationId: topics_v1_research_topics_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /revenue\n  method: get\n  operationId: revenue_revenue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk-check/spec\n  method: get\n  operationId: get_spec_v1_risk_check_spec_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk-check/validate\n  method: post\n  operationId: validate_spec_endpoint_v1_risk_check_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk-check/stub\n  method: post\n  operationId: stub_endpoint_v1_risk_check_stub_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/yield/rates\n  method: get\n  operationId: get_rates_v1_yield_rates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yield/optimize\n  method: post\n  operationId: optimize_v1_yield_optimize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fiasignals-com/agentic-access/fiasignals-com-agentic-access.yml
summary_line: 32 operations · 7 acting
tags:
- Cryptocurrency
- Artificial Intelligence
- Signals
- Trading
- Finance
- Company
---
