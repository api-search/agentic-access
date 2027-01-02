---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 45
api_specs:
- filename: openlegaldata-io-annotation-labels-api-openapi.yml
  format: yaml
  label: Open Legal Data Annotation Labels API
  slug: openlegaldata-io-annotation-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-annotation-labels-api-openapi.yml
- filename: openlegaldata-io-case-annotations-api-openapi.yml
  format: yaml
  label: Open Legal Data Case Annotations API
  slug: openlegaldata-io-case-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-case-annotations-api-openapi.yml
- filename: openlegaldata-io-case-markers-api-openapi.yml
  format: yaml
  label: Open Legal Data Case Markers API
  slug: openlegaldata-io-case-markers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-case-markers-api-openapi.yml
- filename: openlegaldata-io-cases-api-openapi.yml
  format: yaml
  label: Open Legal Data Cases API
  slug: openlegaldata-io-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-cases-api-openapi.yml
- filename: openlegaldata-io-citations-api-openapi.yml
  format: yaml
  label: Open Legal Data Citations API
  slug: openlegaldata-io-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-citations-api-openapi.yml
- filename: openlegaldata-io-cities-api-openapi.yml
  format: yaml
  label: Open Legal Data Cities API
  slug: openlegaldata-io-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-cities-api-openapi.yml
- filename: openlegaldata-io-countries-api-openapi.yml
  format: yaml
  label: Open Legal Data Countries API
  slug: openlegaldata-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-countries-api-openapi.yml
- filename: openlegaldata-io-courts-api-openapi.yml
  format: yaml
  label: Open Legal Data Courts API
  slug: openlegaldata-io-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-courts-api-openapi.yml
- filename: openlegaldata-io-law-books-api-openapi.yml
  format: yaml
  label: Open Legal Data Law Books API
  slug: openlegaldata-io-law-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-law-books-api-openapi.yml
- filename: openlegaldata-io-laws-api-openapi.yml
  format: yaml
  label: Open Legal Data Laws API
  slug: openlegaldata-io-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-laws-api-openapi.yml
- filename: openlegaldata-io-mcp-api-openapi.yml
  format: yaml
  label: Open Legal Data MCP API
  slug: openlegaldata-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-mcp-api-openapi.yml
- filename: openlegaldata-io-me-api-openapi.yml
  format: yaml
  label: Open Legal Data Me API
  slug: openlegaldata-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-me-api-openapi.yml
- filename: openlegaldata-io-oauth-api-openapi.yml
  format: yaml
  label: Open Legal Data OAuth API
  slug: openlegaldata-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-oauth-api-openapi.yml
- filename: openlegaldata-io-references-api-openapi.yml
  format: yaml
  label: Open Legal Data References API
  slug: openlegaldata-io-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-references-api-openapi.yml
- filename: openlegaldata-io-states-api-openapi.yml
  format: yaml
  label: Open Legal Data States API
  slug: openlegaldata-io-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-states-api-openapi.yml
- filename: openlegaldata-io-token-auth-api-openapi.yml
  format: yaml
  label: Open Legal Data Token Auth API
  slug: openlegaldata-io-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-token-auth-api-openapi.yml
- filename: openlegaldata-io-users-api-openapi.yml
  format: yaml
  label: Open Legal Data Users API
  slug: openlegaldata-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-users-api-openapi.yml
- filename: openlegaldata-io-whoami-api-openapi.yml
  format: yaml
  label: Open Legal Data Whoami API
  slug: openlegaldata-io-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-whoami-api-openapi.yml
consequence_counts:
  read: 45
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Legal Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 77
overview: 'Open Legal Data exposes 77 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read and 32 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Legal Data
provider_slug: openlegaldata-io
slug: openlegaldata-io-agentic-access
source_filename: openlegaldata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/openlegaldata-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    connected: 45\n    acting: 32\n  by_consequence:\n    read: 45\n    write: 32\n  human_in_the_loop_required: 0\noperations:\n- path: /api/annotation_labels/\n  method: get\n  operationId: api_annotation_labels_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/annotation_labels/\n  method: post\n  operationId: api_annotation_labels_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/annotation_labels/{id}/\n  method: get\n  operationId: api_annotation_labels_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/annotation_labels/{id}/\n  method: put\n  operationId: api_annotation_labels_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/annotation_labels/{id}/\n  method: patch\n  operationId: api_annotation_labels_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/annotation_labels/{id}/\n  method: delete\n  operationId: api_annotation_labels_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_annotations/\n  method: get\n  operationId: api_case_annotations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/case_annotations/\n  method: post\n  operationId: api_case_annotations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_annotations/{id}/\n  method: get\n  operationId: api_case_annotations_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/case_annotations/{id}/\n  method: put\n  operationId: api_case_annotations_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_annotations/{id}/\n  method: patch\n  operationId: api_case_annotations_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_annotations/{id}/\n  method: delete\n  operationId: api_case_annotations_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_markers/\n  method: get\n  operationId: api_case_markers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/case_markers/\n  method: post\n  operationId: api_case_markers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_markers/{id}/\n  method: get\n  operationId: api_case_markers_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/case_markers/{id}/\n  method: put\n  operationId: api_case_markers_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_markers/{id}/\n  method: patch\n  operationId: api_case_markers_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/case_markers/{id}/\n  method: delete\n  operationId: api_case_markers_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/\n  method: get\n  operationId: api_cases_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/\n  method: post\n  operationId: api_cases_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/search/\n\
  \  method: get\n  operationId: api_cases_search_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/stats/\n  method: get\n  operationId: api_cases_stats_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/stats/by_country/\n  method: get\n  operationId: api_cases_stats_by_country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/stats/by_court/\n  method: get\n  operationId: api_cases_stats_by_court\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/stats/by_source/\n  method: get\n  operationId: api_cases_stats_by_source\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/stats/by_state/\n  method: get\n  operationId: api_cases_stats_by_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/\n  method: get\n  operationId: api_cases_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/\n  method: put\n  operationId: api_cases_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{id}/\n  method: patch\n  operationId:\
  \ api_cases_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{id}/\n  method: delete\n  operationId: api_cases_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{id}/citing_cases/\n  method: get\n  operationId: api_cases_citing_cases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/citing_laws/\n  method: get\n  operationId: api_cases_citing_laws\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/references/\n  method: get\n  operationId: api_cases_references\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/citations/validate/\n  method: get\n  operationId: api_citations_validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities/\n  method: get\n  operationId: api_cities_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities/{id}/\n  method: get\n  operationId: api_cities_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/countries/\n  method: get\n  operationId: api_countries_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/countries/{id}/\n  method: get\n  operationId: api_countries_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/courts/\n  method: get\n  operationId: api_courts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/courts/\n  method: post\n  operationId: api_courts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/courts/{id}/\n  method: get\n  operationId: api_courts_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/courts/{id}/\n  method: put\n  operationId: api_courts_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/courts/{id}/\n  method: patch\n  operationId: api_courts_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/courts/{id}/\n\
  \  method: delete\n  operationId: api_courts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/law_books/\n  method: get\n  operationId: api_law_books_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/law_books/\n  method: post\n  operationId: api_law_books_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/law_books/{id}/\n  method: get\n  operationId: api_law_books_read\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/law_books/{id}/\n  method: put\n  operationId: api_law_books_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/law_books/{id}/\n  method: patch\n  operationId: api_law_books_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/law_books/{id}/\n  method: delete\n  operationId: api_law_books_delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/laws/\n  method: get\n  operationId: api_laws_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/laws/\n  method: post\n  operationId: api_laws_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/laws/search/\n  method: get\n  operationId: api_laws_search_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/laws/{id}/\n  method: get\n  operationId: api_laws_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/laws/{id}/\n  method: put\n  operationId: api_laws_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/laws/{id}/\n  method: patch\n  operationId: api_laws_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/laws/{id}/\n  method: delete\n  operationId: api_laws_delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/laws/{id}/citing_cases/\n  method: get\n  operationId: api_laws_citing_cases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/laws/{id}/citing_laws/\n  method: get\n  operationId: api_laws_citing_laws\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/laws/{id}/references/\n  method: get\n  operationId: api_laws_references\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/\n  method: get\n  operationId:\
  \ api_me_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/cases/\n  method: get\n  operationId: api_me_cases_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/courts/\n  method: get\n  operationId: api_me_courts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/law_books/\n  method: get\n  operationId: api_me_law_books_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/laws/\n  method: get\n  operationId: api_me_laws_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/references/\n  method: get\n  operationId: api_references_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/references/{id}/\n  method: get\n  operationId: api_references_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/states/\n  method: get\n  operationId: api_states_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/states/{id}/\n  method: get\n  operationId: api_states_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token-auth/\n  method: post\n  operationId: api_token-auth_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/\n  method: get\n  operationId: api_users_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users/me/\n  method: get\n  operationId: api_users_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users/{id}/\n  method: get\n  operationId: api_users_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/whoami/\n  method: get\n  operationId: api_whoami_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: delete\n  operationId: mcp_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register/\n  method: post\n  operationId: oauth_register_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/openlegaldata-io/agentic-access/openlegaldata-io-agentic-access.yml
summary_line: 77 operations · 32 acting
tags:
- Company
- Legal
- Open Data
- Court Decisions
- Legislation
- Germany
- Case Law
- MCP
- Citations
---
