---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 44
api_specs:
- filename: specproof-ai-admin-api-openapi.yml
  format: yaml
  label: SpecProof Admin API
  slug: specproof-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-admin-api-openapi.yml
- filename: specproof-ai-api-keys-api-openapi.yml
  format: yaml
  label: SpecProof Api Keys API
  slug: specproof-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-api-keys-api-openapi.yml
- filename: specproof-ai-auth-api-openapi.yml
  format: yaml
  label: SpecProof Auth API
  slug: specproof-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-auth-api-openapi.yml
- filename: specproof-ai-billing-api-openapi.yml
  format: yaml
  label: SpecProof Billing API
  slug: specproof-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-billing-api-openapi.yml
- filename: specproof-ai-charting-api-openapi.yml
  format: yaml
  label: SpecProof Charting API
  slug: specproof-ai-charting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-charting-api-openapi.yml
- filename: specproof-ai-generation-api-openapi.yml
  format: yaml
  label: SpecProof Generation API
  slug: specproof-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-generation-api-openapi.yml
- filename: specproof-ai-health-api-openapi.yml
  format: yaml
  label: SpecProof Health API
  slug: specproof-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-health-api-openapi.yml
- filename: specproof-ai-impact-api-openapi.yml
  format: yaml
  label: SpecProof Impact API
  slug: specproof-ai-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-impact-api-openapi.yml
- filename: specproof-ai-internal-api-openapi.yml
  format: yaml
  label: SpecProof Internal API
  slug: specproof-ai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-internal-api-openapi.yml
- filename: specproof-ai-mcp-api-openapi.yml
  format: yaml
  label: SpecProof MCP API
  slug: specproof-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-mcp-api-openapi.yml
- filename: specproof-ai-orgs-api-openapi.yml
  format: yaml
  label: SpecProof Orgs API
  slug: specproof-ai-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-orgs-api-openapi.yml
- filename: specproof-ai-requirements-api-openapi.yml
  format: yaml
  label: SpecProof Requirements API
  slug: specproof-ai-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-requirements-api-openapi.yml
- filename: specproof-ai-support-api-openapi.yml
  format: yaml
  label: SpecProof Support API
  slug: specproof-ai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-support-api-openapi.yml
- filename: specproof-ai-team-api-openapi.yml
  format: yaml
  label: SpecProof Team API
  slug: specproof-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-team-api-openapi.yml
- filename: specproof-ai-usage-api-openapi.yml
  format: yaml
  label: SpecProof Usage API
  slug: specproof-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-usage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 44
  safety-critical: 3
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: SpecProof Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/api-keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/crawler/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api-keys/{key_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 84
overview: 'SpecProof exposes 84 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 36 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SpecProof
provider_slug: specproof-ai
slug: specproof-ai-agentic-access
source_filename: specproof-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/specproof-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 84\n  by_action_class:\n    acting: 40\n    connected: 44\n  by_consequence:\n    write: 36\n    read: 44\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /admin/login\n  method: post\n  operationId: admin_login_admin_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/stats\n  method: get\n  operationId: admin_stats_admin_stats_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users\n  method: get\n  operationId: admin_users_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/orgs\n  method: get\n  operationId: admin_orgs_admin_orgs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/usage\n  method: get\n  operationId: admin_usage_admin_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/orgs/{org_id}\n  method: put\n  operationId: admin_update_org_admin_orgs__org_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}\n  method: delete\n  operationId: admin_delete_user_admin_users__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/api-keys\n  method: get\n  operationId: admin_api_keys_admin_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/api-keys/{key_id}/revoke\n  method: post\n  operationId: admin_revoke_key_admin_api_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/invoices\n  method: get\n  operationId: admin_invoices_admin_invoices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mcp/health\n  method: get\n  operationId: admin_mcp_health_admin_mcp_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mcp/reload\n  method: post\n  operationId: admin_mcp_reload_admin_mcp_reload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/documents\n  method: get\n  operationId: admin_documents_admin_documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/documents/stats\n  method: get\n  operationId: admin_documents_stats_admin_documents_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/documents/{doc_id}\n  method: get\n  operationId: admin_document_detail_admin_documents__doc_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/documents/{doc_id}\n  method: delete\n  operationId: admin_delete_document_admin_documents__doc_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/documents/batch-delete\n  method: post\n  operationId: admin_batch_delete_documents_admin_documents_batch_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/documents/versions/{spec_base}\n  method: get\n  operationId: admin_document_versions_admin_documents_versions__spec_base__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/documents/multi-version\n  method:\
  \ get\n  operationId: admin_multi_version_docs_admin_documents_multi_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/crawler/schedule\n  method: get\n  operationId: admin_crawler_schedule_get_admin_crawler_schedule_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/crawler/schedule\n  method: put\n  operationId: admin_crawler_schedule_put_admin_crawler_schedule_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/crawler/run\n  method: post\n  operationId: admin_crawler_run_admin_crawler_run_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/crawler/stop\n  method: post\n  operationId: admin_crawler_stop_admin_crawler_stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/crawler/mpeg-credentials\n  method: get\n  operationId: admin_crawler_mpeg_credentials_get_admin_crawler_mpeg_credentials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/crawler/mpeg-credentials\n\
  \  method: put\n  operationId: admin_crawler_mpeg_credentials_put_admin_crawler_mpeg_credentials_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/crawler/status\n  method: get\n  operationId: admin_crawler_status_admin_crawler_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/threads\n  method: get\n  operationId: admin_list_support_threads_admin_support_threads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/threads/{user_id}\n  method: get\n  operationId: admin_get_support_thread_admin_support_threads__user_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/threads/{user_id}/reply\n  method: post\n  operationId: admin_reply_support_thread_admin_support_threads__user_id__reply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/documents/upload\n  method: post\n  operationId: admin_documents_upload_admin_documents_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requirements/specs\n  method:\
  \ get\n  operationId: list_specs_with_requirements_requirements_specs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requirements\n  method: get\n  operationId: list_requirements_requirements_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requirements/coverage\n  method: get\n  operationId: coverage_summary_requirements_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requirements/links\n  method: get\n  operationId: list_links_requirements_links_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requirements/links\n  method: post\n  operationId:\
  \ create_link_requirements_links_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requirements/links/{link_id}\n  method: delete\n  operationId: delete_link_requirements_links__link_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requirements/refine\n  method: post\n  operationId: refine_requirement_requirements_refine_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/tests\n  method: post\n  operationId: generate_tests_generate_tests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/jobs/{job_id}\n  method: get\n  operationId: get_job_generate_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate/jobs\n  method: get\n  operationId: list_jobs_generate_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts\n  method: get\n  operationId: list_artifacts_artifacts_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{artifact_id}\n  method: get\n  operationId: get_artifact_artifacts__artifact_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{artifact_id}\n  method: delete\n  operationId: delete_artifact_artifacts__artifact_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{artifact_id}/review\n  method: post\n  operationId: review_artifact_artifacts__artifact_id__review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specs/versions\n  method: get\n  operationId: list_versions_specs_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specs/diff\n  method: get\n  operationId: diff_spec_versions_specs_diff_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specs/timeline\n  method: get\n  operationId: spec_timeline_specs_timeline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specs/impact\n  method: get\n  operationId: spec_impact_specs_impact_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/stale-scan\n  method: post\n  operationId: stale_scan_artifacts_stale_scan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specs/rfc/{rfc}/lineage\n  method: get\n  operationId: rfc_lineage_specs_rfc__rfc__lineage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{artifact_id}/regenerate\n  method: post\n  operationId: regenerate_artifact_artifacts__artifact_id__regenerate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/suite\n  method: post\n  operationId: build_cross_spec_suite_generate_suite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charting/patents\n  method: post\n  operationId: ingest_patent_charting_patents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charting/patents/fetch\n  method: post\n  operationId: fetch_patent_endpoint_charting_patents_fetch_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charting/patents/{patent_id}/claims/{claim_no}/decompose\n  method: post\n  operationId: decompose_charting_patents__patent_id__claims__claim_no__decompose_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charting/patents/{patent_id}/claims/{claim_no}/generate\n  method: post\n  operationId: generate_charting_patents__patent_id__claims__claim_no__generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /charting/patents/{patent_id}\n  method: get\n  operationId: list_patent_charting_patents__patent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charting/patents/{patent_id}/claims/{claim_no}\n  method: get\n  operationId: get_chart_charting_patents__patent_id__claims__claim_no__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charting/mappings/{mapping_id}\n  method: patch\n  operationId: review_charting_mappings__mapping_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /charting/patents/{patent_id}/claims/{claim_no}/export\n  method: get\n  operationId: export_charting_patents__patent_id__claims__claim_no__export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/register\n  method: post\n  operationId: register_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: login_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: me_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs\n  method: get\n  operationId: list_orgs_orgs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/web-token\n  method: get\n  operationId: get_mcp_web_token_mcp_web_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team\n  method: get\n  operationId: list_team_team_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/invites\n  method: post\n  operationId: create_invite_team_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/invites/{token}/accept\n  method: post\n  operationId: accept_invite_team_invites__token__accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys\n  method: get\n  operationId: list_keys_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: create_key_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{key_id}/revoke\n  method: post\n  operationId: revoke_key_api_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /usage/ingest\n  method: post\n  operationId: ingest_usage_usage_ingest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage/summary\n  method: get\n  operationId: usage_summary_usage_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/summary\n  method: get\n  operationId: billing_summary_billing_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/checkout\n  method: post\n  operationId: create_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/change-plan\n  method: post\n  operationId: change_plan_billing_change_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: create_billing_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/cancel\n  method: post\n  operationId: cancel_subscription_billing_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/webhook\n  method: post\n  operationId: stripe_webhook_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/validate-key\n  method: post\n  operationId: validate_api_key_internal_validate_key_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/messages\n  method: get\n  operationId: list_support_messages_support_messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/messages\n  method: post\n  operationId: create_support_message_support_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/quota/check\n  method: post\n  operationId: check_quota_internal_quota_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/specproof-ai/agentic-access/specproof-ai-agentic-access.yml
summary_line: 84 operations · 40 acting · 3 human-in-the-loop
tags:
- Company
- Patents
- Standards
- Claim Chart
- Verification
---
