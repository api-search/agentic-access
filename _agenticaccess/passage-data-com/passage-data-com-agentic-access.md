---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 12
api_specs:
- filename: passage-data-com-audit-api-openapi.yml
  format: yaml
  label: Passage Data Audit API
  slug: passage-data-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-audit-api-openapi.yml
- filename: passage-data-com-certificate-api-openapi.yml
  format: yaml
  label: Passage Data Certificate API
  slug: passage-data-com-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-certificate-api-openapi.yml
- filename: passage-data-com-check-api-openapi.yml
  format: yaml
  label: Passage Data Check API
  slug: passage-data-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-check-api-openapi.yml
- filename: passage-data-com-cite-api-openapi.yml
  format: yaml
  label: Passage Data Cite API
  slug: passage-data-com-cite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-cite-api-openapi.yml
- filename: passage-data-com-designations-api-openapi.yml
  format: yaml
  label: Passage Data Designations API
  slug: passage-data-com-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-designations-api-openapi.yml
- filename: passage-data-com-dmr-api-openapi.yml
  format: yaml
  label: Passage Data Dmr API
  slug: passage-data-com-dmr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-dmr-api-openapi.yml
- filename: passage-data-com-dwc-api-openapi.yml
  format: yaml
  label: Passage Data Dwc API
  slug: passage-data-com-dwc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-dwc-api-openapi.yml
- filename: passage-data-com-export-api-openapi.yml
  format: yaml
  label: Passage Data Export API
  slug: passage-data-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-export-api-openapi.yml
- filename: passage-data-com-exposure-api-openapi.yml
  format: yaml
  label: Passage Data Exposure API
  slug: passage-data-com-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-exposure-api-openapi.yml
- filename: passage-data-com-fetch-api-openapi.yml
  format: yaml
  label: Passage Data Fetch API
  slug: passage-data-com-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-fetch-api-openapi.yml
- filename: passage-data-com-limits-api-openapi.yml
  format: yaml
  label: Passage Data Limits API
  slug: passage-data-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-limits-api-openapi.yml
- filename: passage-data-com-permits-api-openapi.yml
  format: yaml
  label: Passage Data Permits API
  slug: passage-data-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-permits-api-openapi.yml
- filename: passage-data-com-search-api-openapi.yml
  format: yaml
  label: Passage Data Search API
  slug: passage-data-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-search-api-openapi.yml
- filename: passage-data-com-sources-api-openapi.yml
  format: yaml
  label: Passage Data Sources API
  slug: passage-data-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-sources-api-openapi.yml
- filename: passage-data-com-verify-api-openapi.yml
  format: yaml
  label: Passage Data Verify API
  slug: passage-data-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-verify-api-openapi.yml
consequence_counts:
  read: 12
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Passage Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Passage Data exposes 23 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Passage Data
provider_slug: passage-data-com
slug: passage-data-com-agentic-access
source_filename: passage-data-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/passage-data-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 12\n    acting: 11\n  by_consequence:\n    read: 12\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /limits\n  method: get\n  operationId: find_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: get\n  operationId: check_value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: post\n  operationId: check_values\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify\n  method: get\n  operationId: verify_claim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verify_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /export\n  method: get\n  operationId: export_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  operationId: list_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /certificate\n  method: post\n  operationId: read_certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dwc/map\n  method: post\n  operationId: map_to_darwin_core\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dwc/archive\n  method: post\n  operationId: build_dwc_archive\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permits\n  method: get\n  operationId: list_permits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permits/{permit}\n  method: get\n  operationId: get_permit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dmr/check\n  method: post\n  operationId: check_dmr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /dmr/fill\n  method: post\n  operationId: fill_dmr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /designations\n  method: get\n  operationId: find_designations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designations\n  method: post\n  operationId: screen_species\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exposure\n  method: post\n  operationId: screen_exposure\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cite\n  method: get\n  operationId: cite_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cite\n  method: post\n  operationId: cite_document_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /audit\n  method: get\n  operationId: audit_archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit\n  method: post\n  operationId: audit_archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fetch\n  method: get\n  operationId: fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/passage-data-com/agentic-access/passage-data-com-agentic-access.yml
summary_line: 23 operations · 11 acting
tags:
- Company
- Ecology
- Data Management
- Biodiversity
- Conservation
---
