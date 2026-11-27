---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 18
api_specs:
- filename: hackforddata-com-complaints-api-openapi.yml
  format: yaml
  label: Hackford Complaints API
  slug: hackforddata-com-complaints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-complaints-api-openapi.yml
- filename: hackforddata-com-enforcement-api-openapi.yml
  format: yaml
  label: Hackford Enforcement API
  slug: hackforddata-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-enforcement-api-openapi.yml
- filename: hackforddata-com-exports-api-openapi.yml
  format: yaml
  label: Hackford Exports API
  slug: hackforddata-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-exports-api-openapi.yml
- filename: hackforddata-com-firm-types-api-openapi.yml
  format: yaml
  label: Hackford Firm types API
  slug: hackforddata-com-firm-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-firm-types-api-openapi.yml
- filename: hackforddata-com-firms-api-openapi.yml
  format: yaml
  label: Hackford Firms API
  slug: hackforddata-com-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-firms-api-openapi.yml
- filename: hackforddata-com-people-api-openapi.yml
  format: yaml
  label: Hackford People API
  slug: hackforddata-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-people-api-openapi.yml
- filename: hackforddata-com-public-api-api-openapi.yml
  format: yaml
  label: Hackford Public API
  slug: hackforddata-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-public-api-api-openapi.yml
- filename: hackforddata-com-relationships-api-openapi.yml
  format: yaml
  label: Hackford Relationships API
  slug: hackforddata-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-relationships-api-openapi.yml
- filename: hackforddata-com-saved-searches-api-openapi.yml
  format: yaml
  label: Hackford Saved searches API
  slug: hackforddata-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-saved-searches-api-openapi.yml
- filename: hackforddata-com-watchlists-api-openapi.yml
  format: yaml
  label: Hackford Watchlists API
  slug: hackforddata-com-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-watchlists-api-openapi.yml
consequence_counts:
  read: 18
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hackford Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Hackford exposes 30 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hackford
provider_slug: hackforddata-com
slug: hackforddata-com-agentic-access
source_filename: hackforddata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hackforddata-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 18\n    acting: 12\n  by_consequence:\n    read: 18\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/firms\n  method: get\n  operationId: exports_firms_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/target-list\n  method:\
  \ post\n  operationId: exports_target_list_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firm-types/taxonomy\n  method: get\n  operationId: firm_types_taxonomy_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms\n  method: get\n  operationId: firms_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/{hackford_id}\n  method: get\n  operationId: firms_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /firms/{hackford_id}/fines\n  method: get\n  operationId: firms_fines_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/{hackford_id}/fos-decisions\n  method: get\n  operationId: firms_fos_decisions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/{hackford_id}/people\n  method: get\n  operationId: firms_people_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/{hackford_id}/permissions\n  method: get\n  operationId: firms_permissions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/{hackford_id}/relationships\n\
  \  method: get\n  operationId: firms_relationships_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/enrich\n  method: post\n  operationId: firms_enrich_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firms/resolve\n  method: get\n  operationId: firms_resolve_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/resolve\n  method: post\n  operationId: firms_resolve_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relationships\n  method: get\n  operationId: relationships_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved-searches\n  method: get\n  operationId: saved_searches_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved-searches\n  method: post\n  operationId: saved_searches_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saved-searches/{saved_search_id}\n  method: get\n \
  \ operationId: saved_searches_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved-searches/{saved_search_id}\n  method: patch\n  operationId: saved_searches_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saved-searches/{saved_search_id}\n  method: delete\n  operationId: saved_searches_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saved-searches/{saved_search_id}/results\n  method:\
  \ get\n  operationId: saved_searches_results_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved-searches/{saved_search_id}/watchlist\n  method: post\n  operationId: saved_searches_watchlist_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists\n  method: get\n  operationId: watchlists_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists\n  method: post\n  operationId: watchlists_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watchlist_id}\n  method: get\n  operationId: watchlists_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/{watchlist_id}\n  method: patch\n  operationId: watchlists_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watchlist_id}\n  method: delete\n  operationId: watchlists_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watchlist_id}/firms\n  method: post\n  operationId: watchlists_firms_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watchlist_id}/firms/{hackford_id}\n  method: delete\n  operationId: watchlists_firms_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watchlist_id}/items\n  method: get\n  operationId: watchlists_items_retrieve\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hackforddata-com/agentic-access/hackforddata-com-agentic-access.yml
summary_line: 30 operations · 12 acting
tags:
- Data
- Intelligence
- Financial Services
- Regulatory
- B2B
- Compliance
---
