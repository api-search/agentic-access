---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 30
api_specs:
- filename: karmajyotisha-com-charts-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Charts API
  slug: karmajyotisha-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-charts-api-openapi.yml
- filename: karmajyotisha-com-jaimini-kp-and-special-points-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Jaimini, KP and special points API
  slug: karmajyotisha-com-jaimini-kp-and-special-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-jaimini-kp-and-special-points-api-openapi.yml
- filename: karmajyotisha-com-matching-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Matching API
  slug: karmajyotisha-com-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-matching-api-openapi.yml
- filename: karmajyotisha-com-panchang-and-muhurta-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Panchang and muhurta API
  slug: karmajyotisha-com-panchang-and-muhurta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-panchang-and-muhurta-api-openapi.yml
- filename: karmajyotisha-com-setup-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Setup API
  slug: karmajyotisha-com-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-setup-api-openapi.yml
- filename: karmajyotisha-com-strength-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Strength API
  slug: karmajyotisha-com-strength-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-strength-api-openapi.yml
- filename: karmajyotisha-com-timing-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Timing API
  slug: karmajyotisha-com-timing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-timing-api-openapi.yml
- filename: karmajyotisha-com-usage-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Usage API
  slug: karmajyotisha-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-usage-api-openapi.yml
- filename: karmajyotisha-com-yogas-and-doshas-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Yogas and doshas API
  slug: karmajyotisha-com-yogas-and-doshas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-yogas-and-doshas-api-openapi.yml
consequence_counts:
  read: 30
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Karma Jyotisha Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Karma Jyotisha exposes 33 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Karma Jyotisha
provider_slug: karmajyotisha-com
slug: karmajyotisha-com-agentic-access
source_filename: karmajyotisha-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/karmajyotisha-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 30\n    acting: 3\n  by_consequence:\n    read: 30\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/astrology-data-for-question\n  method: post\n  operationId: get_astrology_data_for_question\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/birth-chart\n  method: post\n  operationId: get_birth_chart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/birth-panchanga-and-compatibility-traits\n  method: post\n  operationId: get_birth_panchanga_and_compatibility_traits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dasha-periods\n  method: post\n  operationId: get_dasha_periods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ashtakavarga\n  method: post\n  operationId: get_ashtakavarga\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tara-chakra-star-categories\n  method: post\n  operationId: get_tara_chakra_star_categories\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ghatak-chakra-inauspicious-factors\n  method: post\n  operationId: get_ghatak_chakra_inauspicious_factors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/divisional-charts\n  method: post\n  operationId: get_divisional_charts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shadbala\n  method: post\n  operationId: get_shadbala\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/yogas\n  method: post\n  operationId: get_yogas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/doshas\n  method: post\n  operationId: get_doshas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/special-lagnas-and-upagrahas\n  method: post\n  operationId: get_special_lagnas_and_upagrahas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/arudha-image-points\n  method: post\n  operationId: get_arudha_image_points\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sahams-sensitive-points\n  method: post\n  operationId: get_sahams_sensitive_points\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sphuta-composite-points\n  method: post\n  operationId: get_sphuta_composite_points\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chara-karakas\n  method: post\n  operationId: get_chara_karakas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/annual-solar-return-chart\n  method: post\n  operationId: get_annual_solar_return_chart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alternative-dasha-systems\n  method: post\n  operationId: get_alternative_dasha_systems\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kundali-matching\n  method: post\n  operationId: get_kundali_matching\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/raja-yoga-details\n  method: post\n  operationId: get_raja_yoga_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/classical-text-predictions\n  method: post\n  operationId: get_classical_text_predictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/next-eclipses\n  method: post\n  operationId: get_next_eclipses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/pancha-pakshi\n  method: post\n  operationId: get_pancha_pakshi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/find-festival-dates\n  method: post\n  operationId: find_festival_dates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/observances-for-date\n  method: post\n  operationId: get_observances_for_date\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/observances-for-date-range\n  method: post\n  operationId: get_observances_for_date_range\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/critical-degrees-and-kp-sublords\n  method: post\n  operationId: get_critical_degrees_and_kp_sublords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/daily-panchanga\n  method: post\n  operationId: get_daily_panchanga\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transit-events\n  method: post\n  operationId: get_transit_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/muhurta-timings-for-date\n  method: post\n  operationId: get_muhurta_timings_for_date\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/birth-chart-summary\n  method: post\n  operationId: get_birth_chart_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup-timezone\n  method: post\n  operationId: lookup_timezone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/karmajyotisha-com/agentic-access/karmajyotisha-com-agentic-access.yml
summary_line: 33 operations · 3 acting
tags:
- Company
- Astrology
- Vedic Astrology
- Kundli
- Panchang
- MCP
- REST API
- OpenAPI
---
