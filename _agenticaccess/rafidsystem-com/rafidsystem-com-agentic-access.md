---
acting_count: 311
action_class_counts:
  acting: 311
  connected: 52
api_specs:
- filename: rafidsystem-com-account-api-openapi.yml
  format: yaml
  label: Rafid System Account API
  slug: rafidsystem-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-account-api-openapi.yml
- filename: rafidsystem-com-agent-api-openapi.yml
  format: yaml
  label: Rafid System Agent API
  slug: rafidsystem-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-agent-api-openapi.yml
- filename: rafidsystem-com-automotive-api-openapi.yml
  format: yaml
  label: Rafid System Automotive API
  slug: rafidsystem-com-automotive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-automotive-api-openapi.yml
- filename: rafidsystem-com-distribution-api-openapi.yml
  format: yaml
  label: Rafid System Distribution API
  slug: rafidsystem-com-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-distribution-api-openapi.yml
- filename: rafidsystem-com-document-intelligence-api-openapi.yml
  format: yaml
  label: Rafid System Document Intelligence API
  slug: rafidsystem-com-document-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-document-intelligence-api-openapi.yml
- filename: rafidsystem-com-finance-api-openapi.yml
  format: yaml
  label: Rafid System Finance API
  slug: rafidsystem-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-finance-api-openapi.yml
- filename: rafidsystem-com-intelligence-api-openapi.yml
  format: yaml
  label: Rafid System Intelligence API
  slug: rafidsystem-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-intelligence-api-openapi.yml
- filename: rafidsystem-com-l402-api-openapi.yml
  format: yaml
  label: Rafid System L402 API
  slug: rafidsystem-com-l402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-l402-api-openapi.yml
- filename: rafidsystem-com-maintenance-api-openapi.yml
  format: yaml
  label: Rafid System Maintenance API
  slug: rafidsystem-com-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-maintenance-api-openapi.yml
- filename: rafidsystem-com-mpp-api-openapi.yml
  format: yaml
  label: Rafid System MPP API
  slug: rafidsystem-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-mpp-api-openapi.yml
- filename: rafidsystem-com-oman-api-openapi.yml
  format: yaml
  label: Rafid System Oman API
  slug: rafidsystem-com-oman-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-oman-api-openapi.yml
- filename: rafidsystem-com-preview-api-openapi.yml
  format: yaml
  label: Rafid System Preview API
  slug: rafidsystem-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-preview-api-openapi.yml
- filename: rafidsystem-com-procurement-api-openapi.yml
  format: yaml
  label: Rafid System Procurement API
  slug: rafidsystem-com-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-procurement-api-openapi.yml
- filename: rafidsystem-com-property-api-openapi.yml
  format: yaml
  label: Rafid System Property API
  slug: rafidsystem-com-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-property-api-openapi.yml
- filename: rafidsystem-com-risk-intelligence-api-openapi.yml
  format: yaml
  label: Rafid System Risk Intelligence API
  slug: rafidsystem-com-risk-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-risk-intelligence-api-openapi.yml
- filename: rafidsystem-com-system-api-openapi.yml
  format: yaml
  label: Rafid System System API
  slug: rafidsystem-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-system-api-openapi.yml
- filename: rafidsystem-com-voice-api-openapi.yml
  format: yaml
  label: Rafid System Voice API
  slug: rafidsystem-com-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-voice-api-openapi.yml
- filename: rafidsystem-com-x402-api-openapi.yml
  format: yaml
  label: Rafid System X402 API
  slug: rafidsystem-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rafidsystem-com/openapi/rafidsystem-com-x402-api-openapi.yml
consequence_counts:
  physical: 37
  read: 52
  safety-critical: 13
  write: 261
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 13
kind: agentic-access
layout: agentic-access
method: generated
name: Rafid System Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/l402/trading/portfolio-exposure-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/l402/travel/flight-compare
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/l402/travel/flight-search
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/mpp/sessions/{sessionId}/close
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/trading/portfolio-exposure-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/travel/flight-compare
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/travel/flight-search
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/x402/trading/portfolio-exposure-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/x402/travel/flight-compare
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/x402/travel/flight-search
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/trading/portfolio-exposure-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/travel/flight-compare
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/travel/flight-search
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/book/sales-response-builder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/book/whatsapp-business-setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/documents/facts-extract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/finance/invoice-anomaly-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/book/sales-response-builder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/book/whatsapp-business-setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/documents/facts-extract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/finance/invoice-anomaly-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/logistics/shipping-cost-estimate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/property/compare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/trading/strategy-performance-analysis
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/l402/trading/trade-log-analysis
operation_count: 363
overview: 'Rafid System exposes 363 API operations that an AI agent could call, of which 311 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 52 read, 261 write, 37 physical, and 13 safety-critical.


  13 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rafid System
provider_slug: rafidsystem-com
slug: rafidsystem-com-agentic-access
source_filename: rafidsystem-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/rafidsystem-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 363\n  by_action_class:\n    connected: 52\n    acting: 311\n  by_consequence:\n    read: 52\n    write: 261\n    physical: 37\n    safety-critical: 13\n  human_in_the_loop_required: 13\noperations:\n- path: /api/v1/distribution/ampersend\n  method: get\n  operationId: ampersend_distribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wifi/analyze\n  method: post\n  operationId: analyze_wifi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wifi/analyze\n  method: post\n  operationId: analyze_wifi_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/company-due-diligence\n  method: post\n  operationId: company_due_diligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk/company-due-diligence\n  method: post\n  operationId: company_due_diligence_legacy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/company-risk-batch\n  method: post\n  operationId: company_risk_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk/company-risk-batch\n  method: post\n  operationId: company_risk_batch_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/v1/business/vendor-finder\n  method: post\n  operationId: oman_vendor_finder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/vendor-finder\n  method: post\n  operationId: oman_vendor_finder_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/business/due-diligence\n  method: post\n  operationId: due_diligence_oman_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/due-diligence\n  method: post\n  operationId: due_diligence_oman_company_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/company-risk-report\n  method: post\n  operationId: company_risk_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk/company-risk-report\n  method: post\n  operationId: company_risk_report_legacy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/business/analyze\n  method: post\n  operationId: analyze_oman_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/analyze\n  method: post\n  operationId: analyze_oman_company_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/business-risk-score\n\
  \  method: post\n  operationId: business_risk_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk/business-risk-score\n  method: post\n  operationId: business_risk_score_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/company-reputation-check\n  method: post\n  operationId: company_reputation_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk/company-reputation-check\n  method: post\n  operationId: company_reputation_check_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/intelligence/multi-source-search\n  method: post\n  operationId: multi_source_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/multi-source-search\n  method: post\n  operationId: multi_source_search_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/business/profile\n  method: post\n  operationId: get_oman_company_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/profile\n  method: post\n  operationId: get_oman_company_profile_legacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/intelligence/research-company\n  method: post\n  operationId: research_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/research-company\n  method: post\n  operationId: research_company_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/intelligence/find-companies\n  method: post\n  operationId: find_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/find-companies\n  method: post\n  operationId: find_companies_legacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business/search\n  method: post\n  operationId: search_oman_company\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/search\n  method: post\n  operationId: search_oman_company_legacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/intelligence/analyze-company-risk\n  method: post\n  operationId: analyze_company_risk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/analyze-company-risk\n  method: post\n  operationId: analyze_company_risk_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/procurement/vendor-shortlist\n  method: post\n  operationId: procurement_vendor_shortlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/procurement/vendor-shortlist\n  method: post\n  operationId: procurement_vendor_shortlist_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/procurement/supplier-due-diligence-report\n  method: post\n  operationId:\
  \ supplier_due_diligence_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/procurement/supplier-due-diligence-report\n  method: post\n  operationId: supplier_due_diligence_report_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/procurement/oman-supplier-check\n  method: post\n  operationId: oman_supplier_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/procurement/oman-supplier-check\n  method: post\n  operationId: oman_supplier_check_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/finance/invoice-anomaly-check\n  method: post\n  operationId: invoice_anomaly_check\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/invoice-anomaly-check\n  method: post\n  operationId: invoice_anomaly_check_legacy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ocr/unlimited\n  method: post\n  operationId: unlimited_ocr_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ocr/unlimited\n  method: post\n  operationId: unlimited_ocr_image_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/facts-extract\n  method: post\n  operationId: document_facts_extract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/facts-extract\n  method: post\n  operationId: document_facts_extract_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/execute\n  method: post\n  operationId: sandbox_code_execute\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/execute\n  method: post\n  operationId: sandbox_code_execute_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/websites/audit\n  method: post\n  operationId: website_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/websites/audit\n  method: post\n  operationId: website_audit_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/websites/download\n  method: post\n  operationId: website_download\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/websites/download\n  method: post\n  operationId: website_download_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/websites/project-estimate\n  method: post\n  operationId: website_project_estimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/websites/project-estimate\n  method: post\n  operationId: website_project_estimate_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/websites/zyte-extract\n  method: post\n  operationId: zyte_web_extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/websites/zyte-extract\n  method: post\n  operationId: zyte_web_extract_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/websites/extract\n  method: post\n  operationId: web_extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/websites/extract\n  method: post\n  operationId: web_extract_legacy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/property/property-investment-report\n  method: post\n  operationId: property_investment_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/property/property-investment-report\n  method: post\n  operationId: property_investment_report_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/property/portfolio-screen\n  method: post\n  operationId: portfolio_screen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/property/portfolio-screen\n  method: post\n  operationId: portfolio_screen_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oman/property/analyze\n  method: post\n  operationId: analyze_oman_property\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oman/property/analyze\n  method: post\n  operationId: analyze_oman_property_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/property/analyze\n  method: post\n  operationId: analyze_property\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/property/analyze\n  method: post\n  operationId: analyze_property_legacy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/property/compare\n  method: post\n  operationId: compare_properties\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/property/compare\n  method: post\n  operationId: compare_properties_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maintenance/estimate\n  method: post\n  operationId: estimate_maintenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maintenance/estimate\n  method: post\n  operationId: estimate_maintenance_legacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/voice/lead-qualifier\n  method: post\n  operationId: voice_lead_qualifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voice/lead-qualifier\n  method: post\n  operationId:\
  \ voice_lead_qualifier_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/voice/appointment\n  method: post\n  operationId: appointment_call_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voice/appointment\n  method: post\n  operationId: appointment_call_agent_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/voice/ai-call\n  method: post\n  operationId: ai_call_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voice/ai-call\n  method: post\n  operationId: ai_call_agent_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/video/product-promo\n  method: post\n  operationId: product_promo_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video/product-promo\n  method: post\n  operationId: product_promo_video_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/video/news-generate\n  method: post\n  operationId: news_video_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video/news-generate\n  method: post\n  operationId: news_video_generate_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/video/social-generate\n  method: post\n  operationId: social_video_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video/social-generate\n  method: post\n  operationId: social_video_generate_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trading/strategy-performance-analysis\n\
  \  method: post\n  operationId: strategy_performance_analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trading/strategy-performance-analysis\n  method: post\n  operationId: strategy_performance_analysis_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trading/trade-log-analysis\n  method: post\n  operationId: trade_log_analysis\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trading/trade-log-analysis\n  method: post\n  operationId: trade_log_analysis_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trading/portfolio-exposure-check\n  method: post\n  operationId: portfolio_exposure_check\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/trading/portfolio-exposure-check\n  method: post\n  operationId: portfolio_exposure_check_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/trading/trade-risk-score\n  method: post\n  operationId: trade_risk_score\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trading/trade-risk-score\n\
  \  method: post\n  operationId: trade_risk_score_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/automotive/vehicle-value-estimate\n  method: post\n  operationId: vehicle_value_estimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automotive/vehicle-value-estimate\n  method: post\n  operationId: vehicle_value_estimate_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/logistics/shipping-cost-estimate\n  method: post\n  operationId: shipping_cost_estimate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logistics/shipping-cost-estimate\n  method: post\n  operationId: shipping_cost_estimate_legacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n\n\n# --- truncated at 32 KB (124 KB total) ---\n# Full source: https://artifacts.apis.io/rafidsystem-com/agentic-access/rafidsystem-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/rafidsystem-com/agentic-access/rafidsystem-com-agentic-access.yml
summary_line: 363 operations · 311 acting · 13 human-in-the-loop
tags:
- Company
- Property Management
- Facility Management
- Software-as-a-Service
- Oman
---
