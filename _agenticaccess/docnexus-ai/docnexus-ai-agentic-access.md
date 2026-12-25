---
acting_count: 0
action_class_counts:
  connected: 21
api_specs:
- filename: docnexus-ai-provider-profile-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v2 API
  slug: docnexus-ai-provider-profile-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v2-api-openapi.yml
- filename: docnexus-ai-provider-profile-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v3 API
  slug: docnexus-ai-provider-profile-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v3-api-openapi.yml
- filename: docnexus-ai-provider-search-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v2 API
  slug: docnexus-ai-provider-search-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v2-api-openapi.yml
- filename: docnexus-ai-provider-search-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v3 API
  slug: docnexus-ai-provider-search-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v3-api-openapi.yml
consequence_counts:
  read: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DocNexus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'DocNexus exposes 21 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DocNexus
provider_slug: docnexus-ai
slug: docnexus-ai-agentic-access
source_filename: docnexus-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/docnexus-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 21\n  by_consequence:\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/profile/provider/{npi_number}/common/general\n  method: get\n  operationId: Get_provider_general_information_v2_profile_provider__npi_number__common_general_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/provider/{npi_number}/overview\n  method: get\n  operationId: get_overview_v2_profile_provider__npi_number__overview_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/provider/{npi_number}/publication-data\n  method: get\n  operationId: get_publications_data_v2_profile_provider__npi_number__publication_data_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/provider/{npi_number}/publication-articles\n  method: get\n  operationId: get_publication_articles_v2_profile_provider__npi_number__publication_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/provider/{npi_number}/clinical-trials\n  method: get\n  operationId: get_clinical_trials_v2_profile_provider__npi_number__clinical_trials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/provider/{npi_number}/payments\n  method: get\n  operationId: get_payments_v2_profile_provider__npi_number__payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/provider/{npi_number}/social-media\n  method: get\n  operationId: get_social_media_v2_profile_provider__npi_number__social_media_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/search/providers/autocomplete\n  method: get\n  operationId: search_provider_autocomplete_v2_search_providers_autocomplete_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/search/providers/autocomplete-cities\n  method: get\n  operationId:\
  \ search_cities_autocomplete_v2_search_providers_autocomplete_cities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/search/providers/global\n  method: post\n  operationId: search_provider_global_v2_search_providers_global_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/search/providers/advanced\n  method: post\n  operationId: search_provider_advanced_v2_search_providers_advanced_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/common/general\n  method: get\n  operationId: get_general_v3_profile_provider__npi_number__common_general_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/overview\n  method: get\n  operationId: get_overview_v3_profile_provider__npi_number__overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/publication-data\n  method: get\n  operationId: get_publications_data_v3_profile_provider__npi_number__publication_data_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/publication-articles\n  method: get\n  operationId: get_publication_articles_v3_profile_provider__npi_number__publication_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/clinical-trials\n\
  \  method: get\n  operationId: get_clinical_trials_v3_profile_provider__npi_number__clinical_trials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/payments\n  method: get\n  operationId: get_payments_v3_profile_provider__npi_number__payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/profile/provider/{npi_number}/social-media\n  method: get\n  operationId: get_social_media_v3_profile_provider__npi_number__social_media_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/providers/autocomplete\n  method: get\n  operationId: search_provider_autocomplete_v3_search_providers_autocomplete_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/providers/global\n  method: post\n  operationId: search_provider_global_v3_search_providers_global_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search/providers/advanced\n  method: post\n  operationId: search_provider_advanced_v3_search_providers_advanced_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/docnexus-ai/agentic-access/docnexus-ai-agentic-access.yml
summary_line: 21 operations
tags:
- Company
- Healthcare
- Life Sciences
- Real-World Data
- Artificial Intelligence
- Healthcare Providers
- Claims Data
- MCP
---
