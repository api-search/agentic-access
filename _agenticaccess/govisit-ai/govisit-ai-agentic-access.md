---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 22
api_specs:
- filename: govisit-ai-activities-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Activities API
  slug: govisit-ai-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-activities-api-openapi.yml
- filename: govisit-ai-blog-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Blog API
  slug: govisit-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-blog-api-openapi.yml
- filename: govisit-ai-categories-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Categories API
  slug: govisit-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-categories-api-openapi.yml
- filename: govisit-ai-collections-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Collections API
  slug: govisit-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-collections-api-openapi.yml
- filename: govisit-ai-commerce-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Commerce API
  slug: govisit-ai-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-commerce-api-openapi.yml
- filename: govisit-ai-destinations-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Destinations API
  slug: govisit-ai-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-destinations-api-openapi.yml
- filename: govisit-ai-documentation-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Documentation API
  slug: govisit-ai-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-documentation-api-openapi.yml
- filename: govisit-ai-places-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Places API
  slug: govisit-ai-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-places-api-openapi.yml
- filename: govisit-ai-statistics-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Statistics API
  slug: govisit-ai-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-statistics-api-openapi.yml
consequence_counts:
  read: 22
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GoVisit AI (InHotel) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'GoVisit AI (InHotel) exposes 25 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GoVisit AI (InHotel)
provider_slug: govisit-ai
slug: govisit-ai-agentic-access
source_filename: govisit-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/govisit-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 22\n    acting: 3\n  by_consequence:\n    read: 22\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tools/v1/get_place_overview\n  method: post\n  operationId: v1_get_place_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/get_place_visit_facts\n  method: post\n  operationId: v1_get_place_visit_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/tools/v1/get_place_section\n  method: post\n  operationId: v1_get_place_section\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/get_destination_overview\n  method: post\n  operationId: v1_get_destination_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/get_destination_section\n  method: post\n  operationId: v1_get_destination_section\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_destination_places\n  method: post\n  operationId: v1_list_destination_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/tools/v1/get_category_overview\n  method: post\n  operationId: v1_get_category_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/get_category_section\n  method: post\n  operationId: v1_get_category_section\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_category_places\n  method: post\n  operationId: v1_list_category_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/get_collection_overview\n  method: post\n  operationId: v1_get_collection_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/tools/v1/get_collection_section\n  method: post\n  operationId: v1_get_collection_section\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_collection_places\n  method: post\n  operationId: v1_list_collection_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/search_blog_posts\n  method: post\n  operationId: v1_search_blog_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/search_documentation\n  method: post\n  operationId: v1_search_documentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/tools/v1/search_places\n  method: post\n  operationId: v1_search_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/search_destinations\n  method: post\n  operationId: v1_search_destinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_related_places\n  method: post\n  operationId: v1_list_related_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_destination_highlights\n  method: post\n  operationId: v1_list_destination_highlights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_destination_categories\n\
  \  method: post\n  operationId: v1_list_destination_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/list_destination_activities\n  method: post\n  operationId: v1_list_destination_activities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/get_blog_post\n  method: post\n  operationId: v1_get_blog_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/get_documentation_page\n  method: post\n  operationId: v1_get_documentation_page\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/get_page_faq\n  method: post\n  operationId: v1_get_page_faq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/get_statistics\n  method: post\n  operationId: v1_get_statistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/search_availability\n  method: post\n  operationId: v1_search_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/govisit-ai/agentic-access/govisit-ai-agentic-access.yml
summary_line: 25 operations · 3 acting
tags:
- Hospitality
- Travel
- AI Discovery
- MCP
- Agent Skills
- Places
---
