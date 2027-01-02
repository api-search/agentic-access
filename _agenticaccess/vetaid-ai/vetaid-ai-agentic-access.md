---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 25
api_specs:
- filename: vetaid-ai-articles-api-openapi.yml
  format: yaml
  label: VetAid Articles API
  slug: vetaid-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-articles-api-openapi.yml
- filename: vetaid-ai-bva-api-openapi.yml
  format: yaml
  label: VetAid Bva API
  slug: vetaid-ai-bva-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-bva-api-openapi.yml
- filename: vetaid-ai-denials-api-openapi.yml
  format: yaml
  label: VetAid Denials API
  slug: vetaid-ai-denials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-denials-api-openapi.yml
- filename: vetaid-ai-health-api-openapi.yml
  format: yaml
  label: VetAid Health API
  slug: vetaid-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-health-api-openapi.yml
- filename: vetaid-ai-knowledge-api-openapi.yml
  format: yaml
  label: VetAid Knowledge API
  slug: vetaid-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-knowledge-api-openapi.yml
- filename: vetaid-ai-knowledge-graph-api-openapi.yml
  format: yaml
  label: VetAid Knowledge Graph API
  slug: vetaid-ai-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-knowledge-graph-api-openapi.yml
- filename: vetaid-ai-m21-api-openapi.yml
  format: yaml
  label: VetAid M21 API
  slug: vetaid-ai-m21-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-m21-api-openapi.yml
- filename: vetaid-ai-qa-api-openapi.yml
  format: yaml
  label: VetAid Qa API
  slug: vetaid-ai-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-qa-api-openapi.yml
consequence_counts:
  read: 25
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VetAid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'VetAid exposes 28 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VetAid
provider_slug: vetaid-ai
slug: vetaid-ai-agentic-access
source_filename: vetaid-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vetaid-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 25\n    acting: 3\n  by_consequence:\n    read: 25\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bva/evidence/cases\n  method: get\n  operationId: bva_evidence_cases_api_api_bva_evidence_cases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/bva/find\n  method: get\n  operationId: bva_find_api_api_bva_find_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bva/find.csv\n  method: get\n  operationId: bva_find_csv_api_bva_find_csv_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bva/find/meta\n  method: get\n  operationId: bva_find_meta_api_bva_find_meta_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bva/evidence\n  method: get\n  operationId: bva_evidence_lookup_api_bva_evidence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/secondary\n  method:\
  \ post\n  operationId: lookup_secondary_api_knowledge_secondary_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/rating\n  method: post\n  operationId: lookup_rating_api_knowledge_rating_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/legal\n  method: post\n  operationId: lookup_legal_api_knowledge_legal_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/authorities\n  method: get\n  operationId: all_authorities_api_knowledge_authorities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/claim-types\n\
  \  method: get\n  operationId: all_claim_types_api_knowledge_claim_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/pact-act\n  method: get\n  operationId: pact_act_info_api_knowledge_pact_act_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/secondary-map\n  method: get\n  operationId: secondary_map_api_knowledge_secondary_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/stages\n  method: get\n  operationId: analysis_stages_api_knowledge_stages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles\n\
  \  method: get\n  operationId: list_articles_api_v1_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{slug}\n  method: get\n  operationId: get_article_api_v1_articles__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/knowledge-graph\n  method: get\n  operationId: knowledge_graph_api_v1_knowledge_graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/stats\n  method: get\n  operationId: denial_stats_api_denials_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/condition/{condition}\n \
  \ method: get\n  operationId: denial_condition_intel_api_denials_condition__condition__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/search\n  method: post\n  operationId: denial_search_api_denials_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/denials/reversed/{condition}\n  method: get\n  operationId: denial_reversed_api_denials_reversed__condition__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/reasoning/{condition}/{denial_type}\n  method: get\n  operationId: denial_reasoning_api_denials_reasoning__condition___denial_type__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/authorities/top\n  method: get\n  operationId: denial_top_authorities_api_denials_authorities_top_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/counters/{denial_type}\n  method: get\n  operationId: denial_counter_api_denials_counters__denial_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/denials/intelligence\n  method: post\n  operationId: denial_intelligence_for_conditions_api_denials_intelligence_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bva/search\n  method: post\n  operationId: bva_search_api_bva_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/m21/changes\n  method: get\n  operationId: m21_changes_api_api_m21_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/qa/search\n  method: get\n  operationId: qa_search_api_v1_qa_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vetaid-ai/agentic-access/vetaid-ai-agentic-access.yml
summary_line: 28 operations · 3 acting
tags:
- Veterans
- VA Claims
- Artificial Intelligence
---
