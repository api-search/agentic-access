---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 28
api_specs:
- filename: patentdata-ai-billing-api-openapi.yml
  format: yaml
  label: Patent Data Billing API
  slug: patentdata-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-billing-api-openapi.yml
- filename: patentdata-ai-meta-api-openapi.yml
  format: yaml
  label: Patent Data Meta API
  slug: patentdata-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-meta-api-openapi.yml
- filename: patentdata-ai-monitors-api-openapi.yml
  format: yaml
  label: Patent Data Monitors API
  slug: patentdata-ai-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-monitors-api-openapi.yml
- filename: patentdata-ai-patent-status-api-openapi.yml
  format: yaml
  label: Patent Data patent status API
  slug: patentdata-ai-patent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-patent-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 28
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Patent Data Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/monitors/{monitor_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/checkout-link
operation_count: 35
overview: 'Patent Data exposes 35 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 5 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Patent Data
provider_slug: patentdata-ai
slug: patentdata-ai-agentic-access
source_filename: patentdata-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/patentdata-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 28\n    acting: 7\n  by_consequence:\n    read: 28\n    write: 5\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patents/{patent_number}\n  method: get\n  operationId: get_patent_v1_patents__patent_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/patents/{patent_number}/claims\n  method: get\n  operationId: get_patent_claims_v1_patents__patent_number__claims_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patents/{patent_number}/citations\n  method: get\n  operationId: get_patent_citations_v1_patents__patent_number__citations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/publications/{publication_number}/claims\n  method: get\n  operationId: get_publication_claims_v1_publications__publication_number__claims_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/publications/{publication_number}\n  method: get\n  operationId: get_publication_v1_publications__publication_number__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/status\n  method: post\n  operationId: status_batch_v1_applications_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: events_feed_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{application_number}/transactions\n  method: get\n  operationId: get_transactions_v1_applications__application_number__transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{application_number}/office-actions\n  method: get\n  operationId: get_office_actions_v1_applications__application_number__office_actions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{application_number}/assignments\n  method: get\n  operationId: get_application_assignments_v1_applications__application_number__assignments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{application_number}\n  method: get\n  operationId: get_application_v1_applications__application_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patents/{patent_number}/assignments\n\
  \  method: get\n  operationId: get_patent_assignments_v1_patents__patent_number__assignments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assignments\n  method: get\n  operationId: search_assignments_v1_assignments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patents/{patent_number}/ptab\n  method: get\n  operationId: get_patent_ptab_v1_patents__patent_number__ptab_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ptab/{trial_number}\n  method: get\n  operationId: get_ptab_proceeding_v1_ptab__trial_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/ptab\n  method: get\n  operationId: search_ptab_v1_ptab_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patents/{patent_number}/maintenance\n  method: get\n  operationId: get_patent_maintenance_v1_patents__patent_number__maintenance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/search\n  method: get\n  operationId: search_entities_v1_entities_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}\n  method: get\n  operationId: get_entity_v1_entities__entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/entities/{entity_id}/applications\n  method: get\n  operationId: get_entity_applications_v1_entities__entity_id__applications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/stats\n  method: get\n  operationId: get_entity_stats_v1_entities__entity_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/patents\n  method: get\n  operationId: get_entity_patents_v1_entities__entity_id__patents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/examiners/{examiner_name}/stats\n  method: get\n  operationId: get_examiner_stats_v1_examiners__examiner_name__stats_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/art-units/{art_unit}/stats\n  method: get\n  operationId: get_art_unit_stats_v1_art_units__art_unit__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search_patents_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/signup\n  method: post\n  operationId: agent_signup_agent_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/checkout-link\n\
  \  method: post\n  operationId: agent_checkout_link_agent_checkout_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/stripe\n  method: post\n  operationId: stripe_webhook_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: post\n  operationId: mint_key_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/me\n  method: get\n  operationId: agent_me_agent_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors\n  method: get\n  operationId: list_monitors_v1_monitors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors\n  method: post\n  operationId: create_monitor_v1_monitors_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{monitor_id}\n  method: delete\n  operationId: delete_monitor_v1_monitors__monitor_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/monitors/{monitor_id}/events\n  method: get\n  operationId: monitor_events_v1_monitors__monitor_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/patentdata-ai/agentic-access/patentdata-ai-agentic-access.yml
summary_line: 35 operations · 7 acting · 1 human-in-the-loop
tags:
- Patents
- Data
- Artificial Intelligence
- US
- Technology
---
