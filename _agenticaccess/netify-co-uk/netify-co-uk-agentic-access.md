---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 48
api_specs:
- filename: netify-co-uk-bt-cybersecurity-buying-guide-api-openapi.yml
  format: yaml
  label: Netify Group Limited Bt Cybersecurity Buying Guide API
  slug: netify-co-uk-bt-cybersecurity-buying-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-bt-cybersecurity-buying-guide-api-openapi.yml
- filename: netify-co-uk-comparison-api-openapi.yml
  format: yaml
  label: Netify Group Limited Comparison API
  slug: netify-co-uk-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-comparison-api-openapi.yml
- filename: netify-co-uk-marketplace-api-openapi.yml
  format: yaml
  label: Netify Group Limited Marketplace API
  slug: netify-co-uk-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-marketplace-api-openapi.yml
- filename: netify-co-uk-resell-api-openapi.yml
  format: yaml
  label: Netify Group Limited Resell API
  slug: netify-co-uk-resell-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-resell-api-openapi.yml
- filename: netify-co-uk-sase-api-openapi.yml
  format: yaml
  label: Netify Group Limited Sase API
  slug: netify-co-uk-sase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-sase-api-openapi.yml
- filename: netify-co-uk-tools-api-openapi.yml
  format: yaml
  label: Netify Group Limited Tools API
  slug: netify-co-uk-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-tools-api-openapi.yml
- filename: netify-co-uk-open-api-api-openapi.yml
  format: yaml
  label: Netify Group Limited Open API
  slug: netify-co-uk-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netify-co-uk/openapi/netify-co-uk-open-api-api-openapi.yml
consequence_counts:
  physical: 20
  read: 48
  safety-critical: 2
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Netify Group Limited Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/openapi/check_eligibility/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/openapi/evaluate_provider_requirements/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/accept_btnet_quote/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/advise_one_phone_replacement/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/advise_threat_protect_fit/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/answer_bt_cybersecurity_question/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/assess_bt_business_wifi_reseller_opportunity/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/assess_reseller_customer_opportunity/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/build_voip_fit_brief/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/check_bt_partner_eligibility/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/check_wholesale_serviceability/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/compare_managed_sase_packages/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/compare_sase_reseller_programmes/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/prepare_council_sdwan_refresh/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/request_bt_design_and_quote/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/request_bt_reseller_rate_card/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/request_rate_card/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/request_reseller_opportunity_review/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/request_threat_protect_consult/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/run_mpls_procurement/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/save_voip_fit_brief/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/openapi/submit_bt_partner_application/
operation_count: 96
overview: 'Netify Group Limited exposes 96 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 26 write, 20 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Netify Group Limited
provider_slug: netify-co-uk
slug: netify-co-uk-agentic-access
source_filename: netify-co-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/netify-co-uk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 96\n  by_action_class:\n    connected: 48\n    acting: 48\n  by_consequence:\n    read: 48\n    write: 26\n    physical: 20\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /bt-cybersecurity-buying-guide/data.json\n  method: get\n  operationId: get_bt_cybersecurity_buying_guide_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/data.json\n  method: get\n  operationId: get_marketplace_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/comparison.csv\n  method: get\n  operationId: get_marketplace_comparison_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sase/shortlist/data.json\n  method: get\n  operationId: get_sase_shortlist_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sase/shortlist/data.csv\n  method: get\n  operationId: get_sase_shortlist_data_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resell/sd-wan-reseller/data.json\n  method: get\n  operationId: get_resell_sd_wan_reseller_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resell/voip-reseller/data.json\n  method: get\n  operationId: get_resell_voip_reseller_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comparison/voip-reseller-programmes/data.json\n  method: get\n  operationId: get_comparison_voip_reseller_programmes_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/bt-cloud-voice-pricing-calculator/data.json\n  method: get\n  operationId: get_tools_bt_cloud_voice_pricing_calculator_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/bt-cloud-voice-pricing-calculator/prices.csv\n  method: get\n  operationId: get_tools_bt_cloud_voice_pricing_calculator_prices_csv\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_broadband_reseller_research/\n  method: post\n  operationId: get_broadband_reseller_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/compare_broadband_reseller_programmes/\n  method: post\n  operationId: compare_broadband_reseller_programmes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/compare_uk_broadband_reseller_models/\n  method: post\n  operationId: compare_uk_broadband_reseller_models\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/qualify_uk_broadband_reseller_route/\n  method: post\n  operationId: qualify_uk_broadband_reseller_route\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/request_bt_reseller_rate_card/\n  method: post\n  operationId: request_bt_reseller_rate_card\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/submit_bt_partner_application/\n  method: post\n  operationId: submit_bt_partner_application\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_broadband_reseller_routes/\n  method: post\n  operationId: get_broadband_reseller_routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_internet_reseller_guide/\n  method: post\n  operationId: get_internet_reseller_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_teams_reseller_research/\n  method: post\n  operationId: get_teams_reseller_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/prepare_teams_reseller_brief/\n  method: post\n  operationId: prepare_teams_reseller_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/compare_managed_sase_packages/\n  method: post\n  operationId: compare_managed_sase_packages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_managed_sase_research/\n  method: post\n  operationId: get_managed_sase_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/search_managed_sase_evidence/\n  method: post\n  operationId: search_managed_sase_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_council_refresh_research/\n  method: post\n  operationId: get_council_refresh_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/prepare_council_sdwan_refresh/\n  method: post\n  operationId: prepare_council_sdwan_refresh\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_sase_reseller_research/\n  method: post\n  operationId: get_sase_reseller_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/compare_sase_reseller_programmes/\n  method: post\n  operationId: compare_sase_reseller_programmes\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/openapi/assess_sase_reseller_route/\n  method: post\n  operationId: assess_sase_reseller_route\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/compare_bt_cybersecurity/\n  method: post\n  operationId: compare_bt_cybersecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/answer_bt_cybersecurity_question/\n  method: post\n  operationId: answer_bt_cybersecurity_question\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_bt_cybersecurity_research/\n  method: post\n  operationId: get_bt_cybersecurity_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/run_mpls_procurement/\n  method: post\n  operationId: run_mpls_procurement\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/match_mpls_providers/\n  method:\
  \ post\n  operationId: match_mpls_providers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_mpls_filter_options/\n  method: post\n  operationId: get_mpls_filter_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_mpls_research/\n  method: post\n  operationId: get_mpls_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/prepare_mpls_proposal_brief/\n  method: post\n  operationId: prepare_mpls_proposal_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_programme_facts/\n  method: post\n  operationId: get_programme_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/list_products/\n  method: post\n  operationId: list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/assess_bt_business_wifi_reseller_opportunity/\n  method: post\n  operationId: assess_bt_business_wifi_reseller_opportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/estimate_commission/\n  method: post\n  operationId: estimate_commission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/check_eligibility/\n  method: post\n  operationId: check_eligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/openapi/check_bt_partner_eligibility/\n  method: post\n  operationId: check_bt_partner_eligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/check_reseller_compliance_preparation/\n  method: post\n  operationId: check_reseller_compliance_preparation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_reseller_due_diligence_plan/\n  method: post\n  operationId: get_reseller_due_diligence_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_reseller_assessment_examples/\n  method: post\n  operationId: get_reseller_assessment_examples\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_reseller_opportunity_examples/\n  method: post\n  operationId: get_reseller_opportunity_examples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_reseller_knowledge/\n  method: post\n  operationId: get_reseller_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/assess_reseller_customer_opportunity/\n  method: post\n  operationId: assess_reseller_customer_opportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/request_reseller_opportunity_review/\n  method: post\n  operationId: request_reseller_opportunity_review\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_btnet_facts/\n  method: post\n  operationId: get_btnet_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/list_btnet_products/\n  method: post\n  operationId: list_btnet_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/estimate_btnet_commission/\n  method: post\n  operationId: estimate_btnet_commission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/list_vendors/\n  method: post\n  operationId: list_vendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_vendor/\n  method: post\n  operationId: get_vendor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/score_vendor_fit/\n  method: post\n  operationId: score_vendor_fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/request_rate_card/\n  method: post\n  operationId: request_rate_card\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/estimate_btnet_cost/\n  method: post\n  operationId: estimate_btnet_cost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/request_btnet_best_price/\n  method: post\n  operationId: request_btnet_best_price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_btnet_quote_status/\n  method: post\n  operationId: get_btnet_quote_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/ask_btnet_quote_question/\n  method: post\n  operationId: ask_btnet_quote_question\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/accept_btnet_quote/\n  method: post\n  operationId: accept_btnet_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/advise_threat_protect_fit/\n  method: post\n  operationId: advise_threat_protect_fit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/request_threat_protect_consult/\n  method: post\n  operationId: request_threat_protect_consult\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/apply_to_resell/\n  method: post\n  operationId: apply_to_resell\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/list_cloud_voice_options/\n  method: post\n  operationId: list_cloud_voice_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/calculate_cloud_voice_quote/\n  method: post\n  operationId: calculate_cloud_voice_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/create_cloud_voice_lead/\n\
  \  method: post\n  operationId: create_cloud_voice_lead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_sase_pricing_comparison_framework/\n  method: post\n  operationId: get_sase_pricing_comparison_framework\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_multinational_sase_requirements/\n  method: post\n  operationId: get_multinational_sase_requirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/list_one_phone_features/\n  method: post\n  operationId: list_one_phone_features\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/advise_one_phone_replacement/\n  method: post\n  operationId: advise_one_phone_replacement\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/build_voip_fit_brief/\n  method: post\n  operationId: build_voip_fit_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/openapi/save_voip_fit_brief/\n  method: post\n  operationId: save_voip_fit_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/find_voip_reseller/\n  method: post\n  operationId: find_voip_reseller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/compare_voip_programmes/\n  method: post\n  operationId: compare_voip_programmes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/openapi/compare_reseller_programmes/\n  method: post\n  operationId: compare_reseller_programmes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/assess_broadband_reseller_fit/\n  method: post\n  operationId: assess_broadband_reseller_fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/compare_sdwan_reseller_routes/\n  method: post\n  operationId: compare_sdwan_reseller_routes\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/compare_voip_reseller_routes/\n  method: post\n  operationId: compare_voip_reseller_routes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/describe_bt_requirement/\n  method: post\n  operationId: describe_bt_requirement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_workspace_state/\n\
  \  method: post\n  operationId: get_workspace_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/assess_bt_sdwan_sase_suitability/\n  method: post\n  operationId: assess_bt_sdwan_sase_suitability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/search_bt_sdwan_sase_evidence/\n  method: post\n  operationId: search_bt_sdwan_sase_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/get_bt_sdwan_sase_dataset/\n  method: post\n  operationId: get_bt_sdwan_sase_dataset\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/build_bt_sdwan_sase_buying_brief/\n  method: post\n  operationId: build_bt_sdwan_sase_buying_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/assess_bt_managed_platform_fit/\n  method: post\n  operationId: assess_bt_managed_platform_fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/compare_bt_fortinet_meraki/\n  method: post\n  operationId: compare_bt_fortinet_meraki\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_bt_platform_evidence/\n  method: post\n  operationId: get_bt_platform_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/build_bt_solution_brief/\n  method: post\n  operationId: build_bt_solution_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/list_bt_validation_questions/\n  method: post\n  operationId: list_bt_validation_questions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/request_bt_design_and_quote/\n  method: post\n  operationId: request_bt_design_and_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_provider_record/\n  method: post\n  operationId: get_provider_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/evaluate_provider_requirements/\n  method: post\n  operationId: evaluate_provider_requirements\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/openapi/create_provider_due_diligence/\n  method: post\n  operationId: create_provider_due_diligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/openapi/get_wholesale_route_evidence/\n  method: post\n  operationId: get_wholesale_route_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi/check_wholesale_serviceability/\n  method: post\n  operationId: check_wholesale_serviceability\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/netify-co-uk/agentic-access/netify-co-uk-agentic-access.yml
summary_line: 96 operations · 48 acting · 2 human-in-the-loop
tags:
- Company
- SD-WAN
- SASE
- Marketplace
- BT Partner
- Connectivity
---
