---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 11
api_specs:
- filename: untangle-bio-analyze-monte-carlo-api-openapi.yml
  format: yaml
  label: untangle.bio Analyze Monte Carlo API
  slug: untangle-bio-analyze-monte-carlo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-analyze-monte-carlo-api-openapi.yml
- filename: untangle-bio-analyze-sensitivity-api-openapi.yml
  format: yaml
  label: untangle.bio Analyze Sensitivity API
  slug: untangle-bio-analyze-sensitivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-analyze-sensitivity-api-openapi.yml
- filename: untangle-bio-engine-version-api-openapi.yml
  format: yaml
  label: untangle.bio Engine Version API
  slug: untangle-bio-engine-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-engine-version-api-openapi.yml
- filename: untangle-bio-generate-processes-evolutionary-api-openapi.yml
  format: yaml
  label: untangle.bio Generate Processes Evolutionary API
  slug: untangle-bio-generate-processes-evolutionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-generate-processes-evolutionary-api-openapi.yml
- filename: untangle-bio-goal-preflight-api-openapi.yml
  format: yaml
  label: untangle.bio Goal Preflight API
  slug: untangle-bio-goal-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-goal-preflight-api-openapi.yml
- filename: untangle-bio-goal-seek-api-openapi.yml
  format: yaml
  label: untangle.bio Goal Seek API
  slug: untangle-bio-goal-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-goal-seek-api-openapi.yml
- filename: untangle-bio-mixtures-api-openapi.yml
  format: yaml
  label: untangle.bio Mixtures API
  slug: untangle-bio-mixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-mixtures-api-openapi.yml
- filename: untangle-bio-molecules-api-openapi.yml
  format: yaml
  label: untangle.bio Molecules API
  slug: untangle-bio-molecules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-molecules-api-openapi.yml
- filename: untangle-bio-optimization-objectives-api-openapi.yml
  format: yaml
  label: untangle.bio Optimization Objectives API
  slug: untangle-bio-optimization-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-optimization-objectives-api-openapi.yml
- filename: untangle-bio-optimize-flowsheet-api-openapi.yml
  format: yaml
  label: untangle.bio Optimize Flowsheet API
  slug: untangle-bio-optimize-flowsheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-optimize-flowsheet-api-openapi.yml
- filename: untangle-bio-organisms-api-openapi.yml
  format: yaml
  label: untangle.bio Organisms API
  slug: untangle-bio-organisms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-organisms-api-openapi.yml
- filename: untangle-bio-reaction-templates-api-openapi.yml
  format: yaml
  label: untangle.bio Reaction Templates API
  slug: untangle-bio-reaction-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-reaction-templates-api-openapi.yml
- filename: untangle-bio-simulate-fermentation-api-openapi.yml
  format: yaml
  label: untangle.bio Simulate Fermentation API
  slug: untangle-bio-simulate-fermentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-simulate-fermentation-api-openapi.yml
- filename: untangle-bio-simulate-separation-api-openapi.yml
  format: yaml
  label: untangle.bio Simulate Separation API
  slug: untangle-bio-simulate-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-simulate-separation-api-openapi.yml
- filename: untangle-bio-tea-api-openapi.yml
  format: yaml
  label: untangle.bio Tea API
  slug: untangle-bio-tea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-tea-api-openapi.yml
- filename: untangle-bio-unit-operations-api-openapi.yml
  format: yaml
  label: untangle.bio Unit Operations API
  slug: untangle-bio-unit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-unit-operations-api-openapi.yml
consequence_counts:
  read: 11
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: untangle.bio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'untangle.bio exposes 20 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: untangle.bio
provider_slug: untangle-bio
slug: untangle-bio-agentic-access
source_filename: untangle-bio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/untangle-bio-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 9\n    connected: 11\n  by_consequence:\n    write: 9\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/analyze-monte-carlo\n  method: post\n  operationId: analyze_monte_carlo_api_analyze_monte_carlo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analyze-sensitivity\n  method: post\n  operationId: analyze_sensitivity_api_analyze_sensitivity_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/engine-version\n  method: get\n  operationId: get_engine_version_api_engine_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/generate-processes-evolutionary\n  method: post\n  operationId: generate_processes_evolutionary_route_api_generate_processes_evolutionary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/goal-preflight\n  method: post\n\
  \  operationId: goal_preflight_api_goal_preflight_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/goal-seek\n  method: post\n  operationId: goal_seek_api_goal_seek_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mixtures\n  method: get\n  operationId: get_mixture_database_api_mixtures_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/molecules\n  method: get\n  operationId: get_molecule_database_api_molecules_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/optimization-objectives\n  method: get\n  operationId: optimization_objectives_api_optimization_objectives_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/optimize-flowsheet\n  method: post\n  operationId: optimize_flowsheet_api_optimize_flowsheet_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organisms\n  method: get\n  operationId: get_organism_library_api_organisms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reaction-templates\n  method: get\n  operationId: get_reaction_templates_api_reaction_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/simulate-fermentation\n  method: post\n  operationId: simulate_fermentation_api_simulate_fermentation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/simulate-separation\n  method: post\n  operationId: simulate_separation_endpoint_api_simulate_separation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tea/compare\n  method: post\n  operationId: compare_tea_api_tea_compare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tea/detailed\n  method: post\n  operationId: calculate_detailed_tea_api_tea_detailed_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tea/investor-metrics\n  method: post\n  operationId: calculate_investor_metrics_api_tea_investor_metrics_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/tea/profiles\n  method: get\n  operationId: tea_profiles_api_tea_profiles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tea/scale-analysis\n  method: post\n  operationId: calculate_scale_analysis_api_tea_scale_analysis_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/unit-operations\n  method: get\n  operationId: get_unit_operations_api_unit_operations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/untangle-bio/agentic-access/untangle-bio-agentic-access.yml
summary_line: 20 operations · 9 acting
tags:
- Company
---
