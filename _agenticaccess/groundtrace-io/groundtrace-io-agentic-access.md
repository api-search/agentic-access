---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 31
api_specs:
- filename: groundtrace-io-companies-api-openapi.yml
  format: yaml
  label: Groundtrace Companies API
  slug: groundtrace-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-companies-api-openapi.yml
- filename: groundtrace-io-coverage-api-openapi.yml
  format: yaml
  label: Groundtrace Coverage API
  slug: groundtrace-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-coverage-api-openapi.yml
- filename: groundtrace-io-evidence-api-openapi.yml
  format: yaml
  label: Groundtrace Evidence API
  slug: groundtrace-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-evidence-api-openapi.yml
- filename: groundtrace-io-keys-api-openapi.yml
  format: yaml
  label: Groundtrace Keys API
  slug: groundtrace-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-keys-api-openapi.yml
- filename: groundtrace-io-ops-api-openapi.yml
  format: yaml
  label: Groundtrace Ops API
  slug: groundtrace-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-ops-api-openapi.yml
- filename: groundtrace-io-projects-api-openapi.yml
  format: yaml
  label: Groundtrace Projects API
  slug: groundtrace-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-projects-api-openapi.yml
- filename: groundtrace-io-public-api-openapi.yml
  format: yaml
  label: Groundtrace Public API
  slug: groundtrace-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-public-api-openapi.yml
- filename: groundtrace-io-usage-api-openapi.yml
  format: yaml
  label: Groundtrace Usage API
  slug: groundtrace-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-usage-api-openapi.yml
- filename: groundtrace-io-watch-api-openapi.yml
  format: yaml
  label: Groundtrace Watch API
  slug: groundtrace-io-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-watch-api-openapi.yml
- filename: groundtrace-io-website-api-openapi.yml
  format: yaml
  label: Groundtrace Website API
  slug: groundtrace-io-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-website-api-openapi.yml
consequence_counts:
  physical: 1
  read: 31
  safety-critical: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Groundtrace Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /tracked/{project_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /reveals
operation_count: 44
overview: 'Groundtrace exposes 44 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 10 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Groundtrace
provider_slug: groundtrace-io
slug: groundtrace-io-agentic-access
source_filename: groundtrace-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/groundtrace-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 31\n    acting: 13\n  by_consequence:\n    read: 31\n    write: 10\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /project/search\n  method: post\n  operationId: search_project_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /project/enrich\n  method: post\n  operationId: enrich_project_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/identify\n  method: post\n  operationId: identify_org_identify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evidence\n  method: get\n  operationId: evidence_evidence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  operationId: coverage_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId:\
  \ usage_summary_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: account_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reveals\n  method: post\n  operationId: reveal_reveals_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports\n  method: post\n  operationId: export_exports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists\n  method: get\n  operationId: watchlists_watchlists_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists\n  method: post\n  operationId: watchlist_create_watchlists_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watch_id}\n  method: get\n  operationId: watchlist_get_watchlists__watch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/{watch_id}\n\
  \  method: patch\n  operationId: watchlist_update_watchlists__watch_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watch_id}\n  method: delete\n  operationId: watchlist_delete_watchlists__watch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/{watch_id}/seen\n  method: post\n  operationId: watchlist_seen_watchlists__watch_id__seen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts\n  method: get\n  operationId: alert_settings_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: put\n  operationId: alert_settings_update_alerts_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracked\n  method: get\n  operationId: tracked_tracked_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracked/{project_id}\n  method: put\n  operationId: track_tracked__project_id__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracked/{project_id}\n  method: delete\n  operationId: untrack_tracked__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /keys\n  method: get\n  operationId: keys_list_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: keys_create_keys_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/{key_id}\n  method: delete\n  operationId: keys_revoke_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /verticals/{vertical}\n  method: get\n  operationId: vertical_guide_verticals__vertical__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/markets\n  method: get\n  operationId: site_markets_website_markets_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/projects/{project_id}\n  method: get\n  operationId: site_project_by_id_website_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/manifest\n  method: get\n  operationId: site_manifest_website__vertical__manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/projects\n  method: get\n  operationId: site_projects_website__vertical__projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/projects/{project_id}\n  method: get\n  operationId: site_project_website__vertical__projects__project_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/index\n  method: get\n  operationId: site_index_website__vertical__index_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/companies\n  method: get\n  operationId: site_companies_website__vertical__companies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/leads\n  method: get\n  operationId: leads_website__vertical__leads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/changes\n  method: get\n  operationId: site_changes_website__vertical__changes_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /website/{vertical}/backtest\n  method: get\n  operationId: backtest_website__vertical__backtest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/atlas\n  method: get\n  operationId: public_atlas_public_atlas_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/projects\n  method: get\n  operationId: public_projects_public_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/search\n  method: get\n  operationId: public_search_public_search_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/project\n  method: get\n  operationId: public_project_public_project_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/developers\n  method: get\n  operationId: public_developers_public_developers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/grids\n  method: get\n  operationId: public_grids_public_grids_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/builders\n  method: get\n  operationId: public_builders_public_builders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /public/counties\n  method: get\n  operationId: public_counties_public_counties_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/news\n  method: get\n  operationId: public_news_public_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/groundtrace-io/agentic-access/groundtrace-io-agentic-access.yml
summary_line: 44 operations · 13 acting · 2 human-in-the-loop
tags:
- Company
- Construction
- Construction Leads
- Energy
- Data Center
- Infrastructure
- Public Records
- MCP
---
