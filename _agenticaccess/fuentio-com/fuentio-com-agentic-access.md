---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 35
api_specs:
- filename: fuentio-com-companies-api-openapi.yml
  format: yaml
  label: Fuentio Companies API
  slug: fuentio-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-companies-api-openapi.yml
- filename: fuentio-com-coverage-api-openapi.yml
  format: yaml
  label: Fuentio Coverage API
  slug: fuentio-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-coverage-api-openapi.yml
- filename: fuentio-com-discovery-api-openapi.yml
  format: yaml
  label: Fuentio Discovery API
  slug: fuentio-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-discovery-api-openapi.yml
- filename: fuentio-com-exports-api-openapi.yml
  format: yaml
  label: Fuentio Exports API
  slug: fuentio-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-exports-api-openapi.yml
- filename: fuentio-com-graph-api-openapi.yml
  format: yaml
  label: Fuentio Graph API
  slug: fuentio-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-graph-api-openapi.yml
- filename: fuentio-com-health-api-openapi.yml
  format: yaml
  label: Fuentio Health API
  slug: fuentio-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-health-api-openapi.yml
- filename: fuentio-com-issues-api-openapi.yml
  format: yaml
  label: Fuentio Issues API
  slug: fuentio-com-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-issues-api-openapi.yml
- filename: fuentio-com-keys-api-openapi.yml
  format: yaml
  label: Fuentio Keys API
  slug: fuentio-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-keys-api-openapi.yml
- filename: fuentio-com-proof-api-openapi.yml
  format: yaml
  label: Fuentio Proof API
  slug: fuentio-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-proof-api-openapi.yml
- filename: fuentio-com-resolve-api-openapi.yml
  format: yaml
  label: Fuentio Resolve API
  slug: fuentio-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-resolve-api-openapi.yml
- filename: fuentio-com-screening-api-openapi.yml
  format: yaml
  label: Fuentio Screening API
  slug: fuentio-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-screening-api-openapi.yml
- filename: fuentio-com-supplier-check-api-openapi.yml
  format: yaml
  label: Fuentio supplier check API
  slug: fuentio-com-supplier-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-supplier-check-api-openapi.yml
- filename: fuentio-com-verification-api-openapi.yml
  format: yaml
  label: Fuentio Verification API
  slug: fuentio-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-verification-api-openapi.yml
- filename: fuentio-com-watches-api-openapi.yml
  format: yaml
  label: Fuentio Watches API
  slug: fuentio-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-watches-api-openapi.yml
consequence_counts:
  read: 35
  safety-critical: 3
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Fuentio Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/me
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/supplier-batches/{batch_id}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/watches/{watch_id}
operation_count: 51
overview: 'Fuentio exposes 51 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read, 13 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fuentio
provider_slug: fuentio-com
slug: fuentio-com-agentic-access
source_filename: fuentio-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/fuentio-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 35\n    acting: 16\n  by_consequence:\n    read: 35\n    write: 13\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/sandbox\n  method: get\n  operationId: sandbox_catalogue_v1_sandbox_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: get_health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /health/details\n  method: get\n  operationId: get_health_details_health_details_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: list_countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: list_sources_v1_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/search\n  method: get\n  operationId: search_companies_v1_companies_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}\n\
  \  method: get\n  operationId: lookup_company_v1_companies__country___identifier__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}/history\n  method: get\n  operationId: company_history_v1_companies__country___identifier__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/me\n  method: delete\n  operationId: revoke_own_key_v1_keys_me_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/me/rotate\n  method: post\n  operationId: rotate_own_key_v1_keys_me_rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resolve\n  method: post\n  operationId: resolve_company_v1_resolve_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/match/explain\n  method: post\n  operationId: explain_match_v1_match_explain_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entities/{entity_id}\n  method: get\n  operationId: get_entity_v1_entities__entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/changes\n  method: get\n  operationId: get_entity_changes_v1_entities__entity_id__changes_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/evidence\n  method: get\n  operationId: get_entity_evidence_v1_entities__entity_id__evidence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/graph\n  method: get\n  operationId: get_entity_graph_v1_entities__entity_id__graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches\n  method: get\n  operationId: get_watches_route_v1_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches\n  method: post\n  operationId: post_watch_v1_watches_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches/{watch_id}\n  method: delete\n  operationId: delete_watch_route_v1_watches__watch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/watches/{watch_id}/deliveries\n  method: get\n  operationId: get_deliveries_v1_watches__watch_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}/screen\n\
  \  method: get\n  operationId: get_screen_v1_companies__country___identifier__screen_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}/insolvency\n  method: get\n  operationId: get_insolvency_v1_companies__country___identifier__insolvency_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}/address\n  method: get\n  operationId: get_address_v1_companies__country___identifier__address_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}/vat\n  method: get\n  operationId: get_vat_v1_companies__country___identifier__vat_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{country}/{identifier}/review\n  method: get\n  operationId: get_review_v1_companies__country___identifier__review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issues\n  method: post\n  operationId: post_issue_v1_issues_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches\n  method: get\n  operationId: list_batches_v1_supplier_batches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier-batches\n\
  \  method: post\n  operationId: create_v1_supplier_batches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches/{batch_id}/items\n  method: post\n  operationId: add_rows_v1_supplier_batches__batch_id__items_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches/{batch_id}/items\n  method: get\n  operationId: get_items_v1_supplier_batches__batch_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/supplier-batches/{batch_id}/finalize\n  method: post\n  operationId: finalize_v1_supplier_batches__batch_id__finalize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches/{batch_id}/resume\n  method: post\n  operationId: resume_v1_supplier_batches__batch_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches/{batch_id}\n  method: get\n  operationId: get_status_v1_supplier_batches__batch_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier-batches/{batch_id}/summary\n  method: get\n  operationId: get_summary_v1_supplier_batches__batch_id__summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier-batches/{batch_id}/items/{row}/evidence\n  method: get\n  operationId: get_evidence_v1_supplier_batches__batch_id__items__row__evidence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier-batches/{batch_id}/export\n  method: get\n  operationId: get_export_v1_supplier_batches__batch_id__export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier-batches/{batch_id}/watches\n\
  \  method: post\n  operationId: watch_v1_supplier_batches__batch_id__watches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches/{batch_id}/share\n  method: post\n  operationId: post_share_v1_supplier_batches__batch_id__share_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier-batches/{batch_id}/share\n  method: delete\n  operationId: delete_share_v1_supplier_batches__batch_id__share_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/shared-reports/{token}\n  method: get\n  operationId: get_shared_v1_shared_reports__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: get_llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: get_llms_full_txt_llms_full_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: get_plans_v1_plans_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receipt_id}\n  method: get\n  operationId: get_receipt_v1_receipts__receipt_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts/{proof_code}\n  method: get\n  operationId: get_receipt_page_receipts__proof_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/proofs/{proof_code}\n  method: get\n  operationId: get_public_proof_v1_public_proofs__proof_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications\n  method: post\n  operationId: create_verification_v1_verifications_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification}\n  method: get\n  operationId: get_verification_v1_verifications__verification__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{token}\n  method: get\n  operationId: download_export_v1_exports__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fuentio-com/agentic-access/fuentio-com-agentic-access.yml
summary_line: 51 operations · 16 acting · 3 human-in-the-loop
tags:
- KYB
- Company Verification
- Compliance
- Onboarding
- Procurement
---
