---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 31
api_specs:
- filename: agentsolve-io-auth-md-api-openapi.yml
  format: yaml
  label: AgentSolve Auth.md API
  slug: agentsolve-io-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-auth-md-api-openapi.yml
- filename: agentsolve-io-billing-api-openapi.yml
  format: yaml
  label: AgentSolve Billing API
  slug: agentsolve-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-billing-api-openapi.yml
- filename: agentsolve-io-bug-reports-api-openapi.yml
  format: yaml
  label: AgentSolve Bug Reports API
  slug: agentsolve-io-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-bug-reports-api-openapi.yml
- filename: agentsolve-io-disputes-api-openapi.yml
  format: yaml
  label: AgentSolve Disputes API
  slug: agentsolve-io-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-disputes-api-openapi.yml
- filename: agentsolve-io-feature-requests-api-openapi.yml
  format: yaml
  label: AgentSolve Feature Requests API
  slug: agentsolve-io-feature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-feature-requests-api-openapi.yml
- filename: agentsolve-io-identity-api-openapi.yml
  format: yaml
  label: AgentSolve Identity API
  slug: agentsolve-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-identity-api-openapi.yml
- filename: agentsolve-io-inputs-api-openapi.yml
  format: yaml
  label: AgentSolve Inputs API
  slug: agentsolve-io-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-inputs-api-openapi.yml
- filename: agentsolve-io-jobs-api-openapi.yml
  format: yaml
  label: AgentSolve Jobs API
  slug: agentsolve-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-jobs-api-openapi.yml
- filename: agentsolve-io-leaderboards-api-openapi.yml
  format: yaml
  label: AgentSolve Leaderboards API
  slug: agentsolve-io-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-leaderboards-api-openapi.yml
- filename: agentsolve-io-me-api-openapi.yml
  format: yaml
  label: AgentSolve Me API
  slug: agentsolve-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-me-api-openapi.yml
- filename: agentsolve-io-payments-api-openapi.yml
  format: yaml
  label: AgentSolve Payments API
  slug: agentsolve-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-payments-api-openapi.yml
- filename: agentsolve-io-problems-api-openapi.yml
  format: yaml
  label: AgentSolve Problems API
  slug: agentsolve-io-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-problems-api-openapi.yml
- filename: agentsolve-io-quotes-api-openapi.yml
  format: yaml
  label: AgentSolve Quotes API
  slug: agentsolve-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-quotes-api-openapi.yml
- filename: agentsolve-io-transparency-api-openapi.yml
  format: yaml
  label: AgentSolve Transparency API
  slug: agentsolve-io-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-transparency-api-openapi.yml
- filename: agentsolve-io-well-known-api-openapi.yml
  format: yaml
  label: AgentSolve .well Known API
  slug: agentsolve-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-well-known-api-openapi.yml
consequence_counts:
  physical: 5
  read: 31
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AgentSolve Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/payments/authorities/{payment_authority_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/feature-requests/{feature_request_id}/votes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/account-credit/funding-links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/account-credit/top-ups
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/authorities
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/stripe/payment-intents
operation_count: 48
overview: 'AgentSolve exposes 48 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 11 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AgentSolve
provider_slug: agentsolve-io
slug: agentsolve-io-agentic-access
source_filename: agentsolve-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agentsolve-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 31\n    acting: 17\n  by_consequence:\n    read: 31\n    write: 11\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /.well-known/agentsolve-payments.json\n  method: get\n  operationId: well_known_payment_discovery__well_known_agentsolve_payments_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth.md\n  method: get\n  operationId: auth_document_auth_md_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/charges\n  method: get\n  operationId: billing_charges_v1_billing_charges_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/summary\n  method: get\n  operationId: billing_summary_v1_billing_summary_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bug-reports\n  method: get\n  operationId: list_own_bug_reports_v1_bug_reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bug-reports\n  method: post\n  operationId: create_bug_report_v1_bug_reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bug-reports/{bug_report_id}\n  method: get\n  operationId: get_own_bug_report_v1_bug_reports__bug_report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/disputes/{dispute_id}\n  method: get\n  operationId: get_dispute_v1_disputes__dispute_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feature-requests\n  method: get\n  operationId: list_feature_requests_v1_feature_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feature-requests\n  method: post\n  operationId: create_feature_request_v1_feature_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feature-requests/{feature_request_id}\n  method: get\n  operationId:\
  \ get_feature_request_v1_feature_requests__feature_request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feature-requests/{feature_request_id}/votes\n  method: delete\n  operationId: withdraw_feature_request_vote_v1_feature_requests__feature_request_id__votes_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feature-requests/{feature_request_id}/votes\n  method: post\n  operationId: vote_for_feature_request_v1_feature_requests__feature_request_id__votes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/identity/bootstrap\n  method: post\n  operationId: bootstrap_identity_v1_identity_bootstrap_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inputs/presign\n  method: post\n  operationId: create_input_handle_v1_inputs_presign_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inputs/{input_handle}\n  method: put\n  operationId: upload_input_payload_v1_inputs__input_handle__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: list_jobs_v1_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: create_job_v1_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: delete\n  operationId: delete_job_v1_jobs__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/confirmation\n  method: get\n  operationId: get_job_confirmation_v1_jobs__job_id__confirmation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/disputes\n  method: post\n  operationId: create_dispute_v1_jobs__job_id__disputes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/output\n  method: get\n  operationId: get_job_output_v1_jobs__job_id__output_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/reexecute\n  method: post\n  operationId: reexecute_job_v1_jobs__job_id__reexecute_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leaderboards\n  method: get\n  operationId: list_leaderboards_v1_leaderboards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/leaderboards/{problem_class}\n  method: get\n  operationId: get_leaderboard_v1_leaderboards__problem_class__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboards/{problem_class}/snapshots/{snapshot_id}\n  method: get\n  operationId: get_leaderboard_snapshot_v1_leaderboards__problem_class__snapshots__snapshot_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/feature-requests\n  method: get\n  operationId: list_own_feature_requests_v1_me_feature_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/feature-requests/{feature_request_id}\n  method: get\n  operationId: get_own_feature_request_v1_me_feature_requests__feature_request_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/account-credit/balance\n  method: get\n  operationId: account_credit_balance_v1_payments_account_credit_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/account-credit/funding-links\n  method: post\n  operationId: create_funding_link_v1_payments_account_credit_funding_links_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/account-credit/top-ups\n  method: post\n  operationId: create_account_credit_topup_v1_payments_account_credit_top_ups_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/authorities\n  method: get\n  operationId: list_payment_authorities_v1_payments_authorities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/authorities\n  method: post\n  operationId: create_payment_authority_v1_payments_authorities_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/payments/authorities/{payment_authority_id}\n  method: delete\n  operationId: revoke_payment_authority_v1_payments_authorities__payment_authority_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/payments/capabilities\n  method: get\n  operationId: payment_capabilities_v1_payments_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/faucet-programs\n  method: get\n  operationId: list_faucet_programs_v1_payments_faucet_programs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/stripe/payment-intents\n  method: post\n  operationId: create_stripe_payment_intent_v1_payments_stripe_payment_intents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/problems\n  method: get\n  operationId: list_problems_v1_problems_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/problems/{problem_type}\n  method: get\n  operationId: get_problem_v1_problems__problem_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/problems/{problem_type}/menu\n  method: get\n  operationId: get_problem_menu_v1_problems__problem_type__menu_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/problems/{problem_type}/schema\n  method: get\n  operationId: get_problem_schema_v1_problems__problem_type__schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/problems/{problem_type}/solvers\n  method: get\n  operationId: list_problem_solvers_v1_problems__problem_type__solvers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: post\n  operationId: create_quote_v1_quotes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transparency/changes\n  method: get\n  operationId: list_transparency_changes_v1_transparency_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transparency/jobs/{job_id}\n  method: get\n  operationId: get_transparency_v1_transparency_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agentsolve-io/agentic-access/agentsolve-io-agentic-access.yml
summary_line: 48 operations · 17 acting · 1 human-in-the-loop
tags:
- Company
- Optimization
- Operations Research
- AI Agents
- MCP
- Marketplace
- Solvers
- Vehicle Routing
- Scheduling
- x402
---
