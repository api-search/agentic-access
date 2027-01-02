---
acting_count: 194
action_class_counts:
  acting: 194
  connected: 130
api_specs:
- filename: claimkit-admin-api-openapi.yml
  format: yaml
  label: ClaimKit Admin API
  slug: claimkit-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-admin-api-openapi.yml
- filename: claimkit-asana-api-openapi.yml
  format: yaml
  label: ClaimKit Asana API
  slug: claimkit-asana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-asana-api-openapi.yml
- filename: claimkit-au-rd-apportionment-api-openapi.yml
  format: yaml
  label: ClaimKit Au Rd Apportionment API
  slug: claimkit-au-rd-apportionment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-au-rd-apportionment-api-openapi.yml
- filename: claimkit-au-rd-tracking-api-openapi.yml
  format: yaml
  label: ClaimKit Au Rd Tracking API
  slug: claimkit-au-rd-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-au-rd-tracking-api-openapi.yml
- filename: claimkit-auth-api-openapi.yml
  format: yaml
  label: ClaimKit Auth API
  slug: claimkit-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-auth-api-openapi.yml
- filename: claimkit-bitbucket-api-openapi.yml
  format: yaml
  label: ClaimKit Bitbucket API
  slug: claimkit-bitbucket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-bitbucket-api-openapi.yml
- filename: claimkit-claim-types-api-openapi.yml
  format: yaml
  label: ClaimKit Claim Types API
  slug: claimkit-claim-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-claim-types-api-openapi.yml
- filename: claimkit-claimkit-api-api-openapi.yml
  format: yaml
  label: ClaimKit ClaimKit API
  slug: claimkit-claimkit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-claimkit-api-api-openapi.yml
- filename: claimkit-claims-api-openapi.yml
  format: yaml
  label: ClaimKit Claims API
  slug: claimkit-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-claims-api-openapi.yml
- filename: claimkit-companies-api-openapi.yml
  format: yaml
  label: ClaimKit Companies API
  slug: claimkit-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-companies-api-openapi.yml
- filename: claimkit-expenditures-api-openapi.yml
  format: yaml
  label: ClaimKit Expenditures API
  slug: claimkit-expenditures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-expenditures-api-openapi.yml
- filename: claimkit-files-api-openapi.yml
  format: yaml
  label: ClaimKit Files API
  slug: claimkit-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-files-api-openapi.yml
- filename: claimkit-health-api-openapi.yml
  format: yaml
  label: ClaimKit Health API
  slug: claimkit-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-health-api-openapi.yml
- filename: claimkit-leads-api-openapi.yml
  format: yaml
  label: ClaimKit Leads API
  slug: claimkit-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-leads-api-openapi.yml
- filename: claimkit-notifications-api-openapi.yml
  format: yaml
  label: ClaimKit Notifications API
  slug: claimkit-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-notifications-api-openapi.yml
- filename: claimkit-rd-schedule-api-openapi.yml
  format: yaml
  label: ClaimKit Rd Schedule API
  slug: claimkit-rd-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-rd-schedule-api-openapi.yml
- filename: claimkit-webhooks-api-openapi.yml
  format: yaml
  label: ClaimKit Webhooks API
  slug: claimkit-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-webhooks-api-openapi.yml
- filename: claimkit-workspaces-api-openapi.yml
  format: yaml
  label: ClaimKit Workspaces API
  slug: claimkit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-workspaces-api-openapi.yml
consequence_counts:
  read: 130
  safety-critical: 5
  write: 189
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: ClaimKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/claims/{claim_id}/reset-to-review
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/claims/{claim_id}/reset-to-sources
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/stop-impersonation
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/password-reset-email
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /claims/{claim_id}/consultants/invitations/{invitation_id}
operation_count: 324
overview: 'ClaimKit exposes 324 API operations that an AI agent could call, of which 194 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 130 read, 189 write, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClaimKit
provider_slug: claimkit
slug: claimkit-agentic-access
source_filename: claimkit-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/claimkit-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 324\n  by_action_class:\n    connected: 130\n    acting: 194\n  by_consequence:\n    read: 130\n    write: 189\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /auth/invitations/{token}\n  method: get\n  operationId: preview_invitation_auth_invitations__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/signup/precheck\n  method: post\n  operationId: signup_precheck_auth_signup_precheck_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verification-email\n  method: post\n  operationId: request_verification_email_auth_verification_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/password-reset-email\n  method: post\n  operationId: request_password_reset_email_auth_password_reset_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: login_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: logout_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: get_current_user_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/me\n  method: patch\n\
  \  operationId: update_current_user_auth_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users\n  method: get\n  operationId: list_users_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/impersonate/{user_id}\n  method: post\n  operationId: start_impersonation_admin_impersonate__user_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/stop-impersonation\n  method: post\n\
  \  operationId: stop_impersonation_admin_stop_impersonation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/workspaces/{workspace_id}/settings\n  method: patch\n  operationId: update_workspace_settings_admin_workspaces__workspace_id__settings_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims\n  method: get\n  operationId: list_admin_claims_admin_claims_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/sources\n  method: get\n  operationId: list_claim_sources_admin_claims__claim_id__sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/sources/{source_id}/browse\n  method: get\n  operationId: browse_claim_source_admin_claims__claim_id__sources__source_id__browse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/sources/{source_id}/notion-pages/{page_id}/content\n  method: get\n  operationId: get_notion_page_content_admin_claims__claim_id__sources__source_id__notion_pages__page_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /admin/claims/{claim_id}/sources/{source_id}/confluence-pages/{page_id}/content\n  method: get\n  operationId: get_confluence_page_content_admin_claims__claim_id__sources__source_id__confluence_pages__page_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/sources/{source_id}/xero-payruns/{pay_run_id}/payslips\n  method: get\n  operationId: get_xero_pay_run_payslips_admin_claims__claim_id__sources__source_id__xero_payruns__pay_run_id__payslips_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/sources/{source_id}/xero/export\n  method: post\n  operationId: start_xero_export_job_admin_claims__claim_id__sources__source_id__xero_export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/xero-export-jobs/{job_id}\n  method: get\n  operationId: get_xero_export_job_status_admin_xero_export_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/xero-export-jobs/{job_id}/download\n  method: get\n  operationId: download_xero_export_job_admin_xero_export_jobs__job_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/reset-to-sources\n  method: post\n  operationId: reset_claim_to_sources_admin_claims__claim_id__reset_to_sources_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/claims/{claim_id}/is-consultant-claim\n  method: put\n  operationId: set_is_consultant_claim_admin_claims__claim_id__is_consultant_claim_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/branch-commits\n  method: put\n  operationId: set_branch_commits_admin_claims__claim_id__branch_commits_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/faster-discovery\n  method: put\n  operationId: set_faster_discovery_admin_claims__claim_id__faster_discovery_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/nango-providers\n  method: get\n  operationId: get_nango_providers_admin_claims__claim_id__nango_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/nango-providers\n  method: put\n  operationId: set_nango_providers_admin_claims__claim_id__nango_providers_put\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/xero-scopes\n  method: get\n  operationId: get_xero_scopes_admin_claims__claim_id__xero_scopes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/xero-scopes\n  method: put\n  operationId: set_xero_scopes_admin_claims__claim_id__xero_scopes_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/offset-settings\n  method: put\n  operationId:\
  \ set_offset_settings_admin_claims__claim_id__offset_settings_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/period\n  method: put\n  operationId: set_claim_period_admin_claims__claim_id__period_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/regenerate\n  method: post\n  operationId: regenerate_claim_discovery_admin_claims__claim_id__regenerate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/regenerate-review\n  method: get\n  operationId: get_claim_review_regeneration_admin_claims__claim_id__regenerate_review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/regenerate-review\n  method: post\n  operationId: regenerate_claim_review_admin_claims__claim_id__regenerate_review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-structure\n  method: get\n  operationId: get_claim_review_structure_admin_claims__claim_id__review_structure_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/regenerate-review/cancel\n  method: post\n  operationId: cancel_claim_review_regeneration_admin_claims__claim_id__regenerate_review_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agent-executions/{execution_id}\n  method: get\n  operationId: get_agent_execution_status_admin_agent_executions__execution_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/run-costs\n  method: get\n  operationId: get_claim_run_costs_admin_claims__claim_id__run_costs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/run-costs\n  method: get\n  operationId: get_recent_run_costs_admin_run_costs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/reset-to-review\n  method: post\n  operationId: reset_claim_to_review_admin_claims__claim_id__reset_to_review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/claims/{claim_id}/answers/{answer_id}/internal-notes\n  method: get\n  operationId: list_internal_notes_admin_claims__claim_id__answers__answer_id__internal_notes_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/answers/{answer_id}/internal-notes\n  method: post\n  operationId: create_internal_note_admin_claims__claim_id__answers__answer_id__internal_notes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/internal-notes/{note_id}\n  method: patch\n  operationId: update_internal_note_admin_claims__claim_id__internal_notes__note_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/internal-notes/{note_id}\n  method: delete\n  operationId: delete_internal_note_admin_claims__claim_id__internal_notes__note_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-versions\n  method: post\n  operationId: create_review_version_admin_claims__claim_id__review_versions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-versions\n  method: get\n  operationId:\
  \ list_review_versions_admin_claims__claim_id__review_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/review-versions/{version_id}/restore\n  method: post\n  operationId: restore_review_version_admin_claims__claim_id__review_versions__version_id__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-versions/diff\n  method: get\n  operationId: diff_review_versions_admin_claims__claim_id__review_versions_diff_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/files/download-all\n\
  \  method: get\n  operationId: download_all_claim_files_admin_claims__claim_id__files_download_all_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claims/{claim_id}/review-export-json\n  method: post\n  operationId: export_review_json_admin_claims__claim_id__review_export_json_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-versions/{version_id}/export-json\n  method: post\n  operationId: export_review_version_json_admin_claims__claim_id__review_versions__version_id__export_json_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-import/preview\n  method: post\n  operationId: preview_review_import_admin_claims__claim_id__review_import_preview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{claim_id}/review-import/apply\n  method: post\n  operationId: apply_review_import_admin_claims__claim_id__review_import_apply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /admin/active-users\n  method: get\n  operationId: get_active_users_admin_active_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/allowed-emails\n  method: get\n  operationId: list_allowed_emails_admin_allowed_emails_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/allowed-emails\n  method: post\n  operationId: add_allowed_email_admin_allowed_emails_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/allowed-emails/{email_id}\n  method: delete\n  operationId: delete_allowed_email_admin_allowed_emails__email_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}\n  method: delete\n  operationId: delete_user_admin_users__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/jobs\n  method: get\n  operationId: list_running_jobs_admin_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim-types\n  method: get\n  operationId: list_claim_types_claim_types_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/sources\n  method: get\n  operationId: list_sources_claims__claim_id__sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/sources/readiness\n  method: get\n  operationId: get_source_readiness_claims__claim_id__sources_readiness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/source-browser\n  method: get\n  operationId: list_source_browser_sources_claims__claim_id__source_browser_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/source-browser/{source_id}/browse\n\
  \  method: get\n  operationId: browse_source_browser_source_claims__claim_id__source_browser__source_id__browse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/source-browser/{source_id}/notion-pages/{page_id}/content\n  method: get\n  operationId: get_source_browser_notion_page_content_claims__claim_id__source_browser__source_id__notion_pages__page_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/source-browser/{source_id}/confluence-pages/{page_id}/content\n  method: get\n  operationId: get_source_browser_confluence_page_content_claims__claim_id__source_browser__source_id__confluence_pages__page_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/source-browser/{source_id}/xero-payruns/{pay_run_id}/payslips\n  method: get\n  operationId: get_source_browser_xero_pay_run_payslips_claims__claim_id__source_browser__source_id__xero_payruns__pay_run_id__payslips_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/sources/{source_type}/connect\n  method: post\n  operationId: connect_source_claims__claim_id__sources__source_type__connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/sources/gitlab/self-managed\n  method: post\n  operationId: connect_self_managed_gitlab_source_claims__claim_id__sources_gitlab_self_managed_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/sources/{source_type}\n  method: delete\n  operationId: disconnect_source_claims__claim_id__sources__source_type__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/sources/{source_type}/available\n  method: get\n  operationId: list_available_items_claims__claim_id__sources__source_type__available_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /claims/{claim_id}/sources/{source_type}/scope\n  method: put\n  operationId: update_scope_claims__claim_id__sources__source_type__scope_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/sources/notion/items/{item_id}\n  method: patch\n  operationId: update_notion_item_category_claims__claim_id__sources_notion_items__item_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/sources/google-drive/items/{item_id}\n  method: patch\n  operationId: update_google_drive_item_category_claims__claim_id__sources_google_drive_items__item_id__patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/sources/google-drive/items/{item_id}\n  method: delete\n  operationId: delete_google_drive_item_claims__claim_id__sources_google_drive_items__item_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims\n  method: post\n  operationId: create_claim_claims_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims\n  method: get\n  operationId: list_claims_claims_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}\n  method: get\n  operationId: get_claim_claims__claim_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}\n  method: patch\n  operationId: update_claim_claims__claim_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}\n  method: delete\n  operationId: delete_claim_claims__claim_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/period\n  method: get\n  operationId: get_claim_period_settings_claims__claim_id__period_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/period\n  method: put\n  operationId: set_claim_period_settings_claims__claim_id__period_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/status\n  method: patch\n  operationId:\
  \ update_claim_status_claims__claim_id__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/submit\n  method: post\n  operationId: submit_claim_claims__claim_id__submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/questions\n  method: get\n  operationId: get_claim_questions_claims__claim_id__questions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/answers\n\
  \  method: put\n  operationId: save_answers_claims__claim_id__answers_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/answers/{answer_id}/evidence\n  method: get\n  operationId: get_answer_evidence_claims__claim_id__answers__answer_id__evidence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/groups/{group_code}/instances\n  method: post\n  operationId: add_group_instance_claims__claim_id__groups__group_code__instances_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/groups/{group_code}/instances/{instance_id}\n  method: delete\n  operationId: delete_group_instance_claims__claim_id__groups__group_code__instances__instance_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/generate\n  method: post\n  operationId: trigger_generation_claims__claim_id__generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/generate/status\n\
  \  method: get\n  operationId: get_generation_status_claims__claim_id__generate_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/collaborators\n  method: get\n  operationId: list_collaborators_claims__claim_id__collaborators_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (114 KB total) ---\n# Full source: https://artifacts.apis.io/claimkit/agentic-access/claimkit-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/claimkit/agentic-access/claimkit-agentic-access.yml
summary_line: 324 operations · 194 acting · 5 human-in-the-loop
tags:
- R&D Tax Credits
- Tech Company Finance
- Y Combinator
---
