---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 22
api_specs:
- filename: sniff-world-breeds-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Breeds API
  slug: sniff-world-breeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-breeds-api-openapi.yml
- filename: sniff-world-companion-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Companion API
  slug: sniff-world-companion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-companion-api-openapi.yml
- filename: sniff-world-discovery-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Discovery API
  slug: sniff-world-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-discovery-api-openapi.yml
- filename: sniff-world-diseases-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Diseases API
  slug: sniff-world-diseases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-diseases-api-openapi.yml
- filename: sniff-world-genes-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Genes API
  slug: sniff-world-genes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-genes-api-openapi.yml
- filename: sniff-world-meta-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Meta API
  slug: sniff-world-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-meta-api-openapi.yml
- filename: sniff-world-variants-api-openapi.yml
  format: yaml
  label: Sniff Dog Genetics Atlas Variants API
  slug: sniff-world-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sniff-world/openapi/sniff-world-variants-api-openapi.yml
consequence_counts:
  read: 22
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sniff Dog Genetics Atlas Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Sniff Dog Genetics Atlas exposes 23 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sniff Dog Genetics Atlas
provider_slug: sniff-world
slug: sniff-world-agentic-access
source_filename: sniff-world-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sniff-world-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 22\n    acting: 1\n  by_consequence:\n    read: 22\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata\n  method: get\n  operationId: metadata_v1_metadata_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/variant/{position}\n  method: get\n  operationId: variant_lookup_v1_variant__position__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/variant/{position}/context\n  method: get\n  operationId: ask_variant_context_v1_variant__position__context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed/{breed}/variant/{position}\n  method: get\n  operationId: breed_variant_v1_breed__breed__variant__position__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gene/{gene_symbol}\n  method: get\n  operationId: gene_summary_v1_gene__gene_symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed/{breed}\n  method: get\n  operationId: breed_summary_v1_breed__breed__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breeds\n  method: get\n  operationId: breeds_v1_breeds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed/{breed}/nearest\n  method: get\n  operationId: nearest_breeds_v1_breed__breed__nearest_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed-similarity\n  method: get\n  operationId: breed_similarity_v1_breed_similarity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed/{breed}/similar\n  method: get\n  operationId: breed_similar_v1_breed__breed__similar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/semantic\n  method: get\n  operationId: semantic_search_v1_semantic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/genes\n  method: get\n  operationId: genes_v1_genes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: variant_search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diseases/search\n  method: get\n  operationId: search_diseases_v1_diseases_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disease/{disease}\n  method: get\n  operationId: disease_links_v1_disease__disease__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disease/{disease}/lookup\n  method: get\n  operationId: disease_lookup_v1_disease__disease__lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/companion/genome-context/{breed}\n  method: get\n  operationId: companion_genome_context_v1_companion_genome_context__breed__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companion/monitoring-plan/{breed}\n  method: get\n  operationId: companion_monitoring_plan_v1_companion_monitoring_plan__breed__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companion/verify-claim\n  method: post\n  operationId: companion_verify_claim_v1_companion_verify_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/companion/cohort/{dog_id}\n  method: get\n  operationId: companion_cohort_v1_companion_cohort__dog_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sniff-world/agentic-access/sniff-world-agentic-access.yml
summary_line: 23 operations · 1 acting
tags:
- Genetics
- Dogs
- Atlas
- Open Data
- Science
---
