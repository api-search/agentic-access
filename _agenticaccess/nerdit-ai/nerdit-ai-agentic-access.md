---
acting_count: 89
action_class_counts:
  acting: 89
  connected: 83
api_specs:
- filename: nerdit-ai-account-api-openapi.yml
  format: yaml
  label: Nerdit Account API
  slug: nerdit-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-account-api-openapi.yml
- filename: nerdit-ai-audit-api-openapi.yml
  format: yaml
  label: Nerdit Audit API
  slug: nerdit-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-audit-api-openapi.yml
- filename: nerdit-ai-auth-api-openapi.yml
  format: yaml
  label: Nerdit Auth API
  slug: nerdit-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-auth-api-openapi.yml
- filename: nerdit-ai-billing-api-openapi.yml
  format: yaml
  label: Nerdit Billing API
  slug: nerdit-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-billing-api-openapi.yml
- filename: nerdit-ai-email-api-openapi.yml
  format: yaml
  label: Nerdit Email API
  slug: nerdit-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-email-api-openapi.yml
- filename: nerdit-ai-github-api-openapi.yml
  format: yaml
  label: Nerdit GitHub API
  slug: nerdit-ai-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-github-api-openapi.yml
- filename: nerdit-ai-health-api-openapi.yml
  format: yaml
  label: Nerdit Health API
  slug: nerdit-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-health-api-openapi.yml
- filename: nerdit-ai-link-api-openapi.yml
  format: yaml
  label: Nerdit Link API
  slug: nerdit-ai-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-link-api-openapi.yml
- filename: nerdit-ai-nodes-api-openapi.yml
  format: yaml
  label: Nerdit Nodes API
  slug: nerdit-ai-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-nodes-api-openapi.yml
- filename: nerdit-ai-oauth-api-openapi.yml
  format: yaml
  label: Nerdit OAuth API
  slug: nerdit-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-oauth-api-openapi.yml
- filename: nerdit-ai-projects-api-openapi.yml
  format: yaml
  label: Nerdit Projects API
  slug: nerdit-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-projects-api-openapi.yml
- filename: nerdit-ai-replace-api-openapi.yml
  format: yaml
  label: Nerdit Replace API
  slug: nerdit-ai-replace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-replace-api-openapi.yml
- filename: nerdit-ai-security-api-openapi.yml
  format: yaml
  label: Nerdit Security API
  slug: nerdit-ai-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-security-api-openapi.yml
consequence_counts:
  physical: 5
  read: 83
  safety-critical: 12
  write: 72
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 12
kind: agentic-access
layout: agentic-access
method: generated
name: Nerdit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/nodes/link-codes/{link_code_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/nodes/{node_id}/ai-gateway/keys/{service}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/nodes/{node_id}/hosted-disabled
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/nodes/{node_id}/services/{service_name}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/nodes/{node_id}/shares/{service_name}/access-rules/{rule_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/organisations/current/invitations/{invitation_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/preauth-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/security/account-mcp-grants/{grant_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/security/families/{family_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/security/grants/{consent_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/security/proxy-sessions/{session_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/security/revoke-all
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/github/nodes/{node_id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/github/nodes/{node_id}/deploy/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/managed/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/nodes/{node_id}/app-templates/{template_id}/deploy
operation_count: 172
overview: 'Nerdit exposes 172 API operations that an AI agent could call, of which 89 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 83 read, 72 write, 5 physical, and 12 safety-critical.


  12 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nerdit
provider_slug: nerdit-ai
slug: nerdit-ai-agentic-access
source_filename: nerdit-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nerdit-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 172\n  by_action_class:\n    connected: 83\n    acting: 89\n  by_consequence:\n    read: 83\n    write: 72\n    safety-critical: 12\n    physical: 5\n  human_in_the_loop_required: 12\noperations:\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ready\n  method: get\n  operationId: ready_api_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/auth\n  method: get\n  operationId: auth_boundary_api_auth_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/link\n  method: get\n  operationId: link_boundary_api_link_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/login\n  method: get\n  operationId: login_api_auth_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/provider-config\n  method: get\n  operationId: provider_config_api_auth_provider_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/social\n  method: get\n  operationId:\
  \ social_login_api_auth_social_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/social/callback\n  method: get\n  operationId: social_callback_api_auth_social_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/callback\n  method: get\n  operationId: callback_api_auth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/session\n  method: get\n  operationId: current_session_api_auth_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/session/organisation\n  method: post\n  operationId: switch_organisation_api_auth_session_organisation_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: logout_api_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout-all\n  method: post\n  operationId: logout_all_api_auth_logout_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/link/metadata\n  method: get\n  operationId: metadata_api_link_metadata_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/link/claim\n  method: post\n  operationId: claim_api_link_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/link/device\n  method: post\n  operationId: request_device_link_api_link_device_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/link/device/poll\n\
  \  method: post\n  operationId: poll_device_link_api_link_device_poll_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/authorize/context\n  method: get\n  operationId: authorize_context_api_oauth_authorize_context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/authorize/decision\n  method: post\n  operationId: authorize_decision_api_oauth_authorize_decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/oauth/connector\n  method: get\n  operationId: connector_api_oauth_connector_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/link/preauth\n  method: post\n  operationId: enroll_api_link_preauth_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preauth-keys\n  method: get\n  operationId: list_keys_api_preauth_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preauth-keys\n  method: post\n  operationId: mint_api_preauth_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preauth-keys/{key_id}\n  method: delete\n  operationId: revoke_api_preauth_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/managed/purchase\n  method: get\n  operationId: purchase_api_managed_purchase_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/managed/purchase\n  method: post\n  operationId: ask_api_managed_purchase_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/managed/allocation\n  method: get\n  operationId: show_api_managed_allocation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/managed/allocation\n  method: post\n  operationId: allocate_api_managed_allocation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/managed/allocation\n  method: delete\n  operationId: delete_api_managed_allocation_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/managed/allocation/wake\n  method: post\n  operationId: wake_api_managed_allocation_wake_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/managed/allocation/update\n  method: get\n  operationId: update_status_api_managed_allocation_update_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/managed/allocation/update\n  method: post\n  operationId: update_box_api_managed_allocation_update_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/managed/allocation/backups\n  method: get\n  operationId: backups_api_managed_allocation_backups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replace/teaser\n  method: post\n  operationId: teaser_api_replace_teaser_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/replace/templates/{slug}\n  method: get\n  operationId: template_api_replace_templates__slug__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replace/templates/{slug}/preview/{file}\n  method: get\n  operationId: preview_file_api_replace_templates__slug__preview__file__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replace/examples\n  method: get\n  operationId: examples_api_replace_examples_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replace/claim\n  method: get\n  operationId: claim_status_api_replace_claim_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replace/claim\n  method: post\n  operationId: claim_api_replace_claim_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/replace/milestone/{allocation_id}\n  method: post\n  operationId: milestone_api_replace_milestone__allocation_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/device-approvals/lookup\n  method: post\n  operationId: lookup_api_nodes_device_approvals_lookup_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/device-approvals/approve\n\
  \  method: post\n  operationId: approve_api_nodes_device_approvals_approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/device-approvals/deny\n  method: post\n  operationId: deny_api_nodes_device_approvals_deny_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/navigation/authorize\n  method: post\n  operationId: authorize_navigation_api_nodes_navigation_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes\n  method: get\n  operationId: list_nodes_api_nodes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/link-codes\n  method: get\n  operationId: list_link_codes_api_nodes_link_codes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/link-codes\n  method: post\n  operationId: mint_link_code_api_nodes_link_codes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/nodes/link-codes/{link_code_id}\n  method: delete\n  operationId: revoke_link_code_api_nodes_link_codes__link_code_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/nodes/{node_id}/dashboard\n  method: get\n  operationId: open_dashboard_api_nodes__node_id__dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/shares\n  method: get\n  operationId: list_shares_api_nodes__node_id__shares_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/shares/{service_name}/open\n\
  \  method: get\n  operationId: open_share_api_nodes__node_id__shares__service_name__open_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/shares/{service_name}/access\n  method: post\n  operationId: set_share_access_api_nodes__node_id__shares__service_name__access_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/hosted-disabled\n  method: post\n  operationId: set_hosted_disabled_api_nodes__node_id__hosted_disabled_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n   \
  \   purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/nodes/{node_id}\n  method: patch\n  operationId: rename_node_api_nodes__node_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/claim\n  method: post\n  operationId: claim_api_nodes_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/unlink\n  method: post\n  operationId: unlink_api_nodes__node_id__unlink_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects\n  method: get\n  operationId: list_projects_api_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects\n  method: post\n  operationId: create_project_api_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project_id}\n  method: get\n  operationId: get_project_api_projects__project_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project_id}\n  method: patch\n  operationId: rename_project_api_projects__project_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project_id}/live\n  method: get\n  operationId: live_project_api_projects__project_id__live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project_id}/variables\n  method: put\n  operationId: set_variables_api_projects__project_id__variables_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services\n  method: get\n  operationId: list_services_api_nodes__node_id__services_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service_name}\n  method: get\n  operationId: service_detail_api_nodes__node_id__services__service_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service_name}/logs\n  method: get\n  operationId: service_logs_api_nodes__node_id__services__service_name__logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service_name}/restart\n  method: post\n  operationId: node_service_restart_api_nodes__node_id__services__service_name__restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service_name}/stop\n  method: post\n  operationId: node_service_stop_api_nodes__node_id__services__service_name__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/nodes/{node_id}/services/{service_name}/redeploy\n\
  \  method: post\n  operationId: node_service_redeploy_api_nodes__node_id__services__service_name__redeploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service_name}/rollback\n  method: post\n  operationId: node_service_rollback_api_nodes__node_id__services__service_name__rollback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/secrets/{service}\n  method: get\n  operationId: list_secret_names_api_nodes__node_id__secrets__service__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/secrets/{service}\n  method: post\n  operationId: set_secret_values_api_nodes__node_id__secrets__service__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/ai\n  method: get\n  operationId: read_ai_api_nodes__node_id__services__service__ai_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service}/ai\n  method: put\n  operationId: write_ai_api_nodes__node_id__services__service__ai_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/hooks\n  method: get\n  operationId: list_hooks_api_nodes__node_id__services__service__hooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service}/hooks\n  method: post\n  operationId: add_hook_api_nodes__node_id__services__service__hooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/hooks/{name}\n\
  \  method: delete\n  operationId: remove_hook_api_nodes__node_id__services__service__hooks__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/hooks/deliveries\n  method: get\n  operationId: list_hook_deliveries_api_nodes__node_id__services__service__hooks_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service}/hooks/deliveries/{delivery_id}/redeliver\n  method: post\n  operationId: redeliver_hook_delivery_api_nodes__node_id__services__service__hooks_deliveries__delivery_id__redeliver_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/schedules\n  method: get\n  operationId: list_schedules_api_nodes__node_id__services__service__schedules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service}/schedules\n  method: post\n  operationId: add_schedule_api_nodes__node_id__services__service__schedules_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/schedules/{schedule}\n\
  \  method: delete\n  operationId: remove_schedule_api_nodes__node_id__services__service__schedules__schedule__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/schedules/{schedule}/run\n  method: post\n  operationId: run_schedule_api_nodes__node_id__services__service__schedules__schedule__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/schedules/{schedule}/runs\n  method: get\n  operationId: list_schedule_runs_api_nodes__node_id__services__service__schedules__schedule__runs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/ai-gateway\n  method: get\n  operationId: read_gateway_api_nodes__node_id__ai_gateway_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/ai-gateway/provider-models\n  method: post\n  operationId: provider_models_api_nodes__node_id__ai_gateway_provider_models_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/ai-gateway/models/{alias}\n  method: put\n  operationId: write_model_api_nodes__node_id__ai_gateway_models__alias__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/ai-gateway/models/{alias}\n  method: delete\n  operationId: remove_model_api_nodes__node_id__ai_gateway_models__alias__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/ai-gateway/usage\n  method: get\n  operationId: read_usage_api_nodes__node_id__ai_gateway_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/ai-gateway/keys\n  method: get\n  operationId: list_app_keys_api_nodes__node_id__ai_gateway_keys_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/ai-gateway/keys/{service}\n  method: delete\n  operationId: revoke_app_key_api_nodes__node_id__ai_gateway_keys__service__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/nodes/{node_id}/ai-gateway/budgets\n  method: get\n  operationId: list_budgets_api_nodes__node_id__ai_gateway_budgets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/ai-gateway/budgets/{service}\n  method: put\n  operationId: set_budget_api_nodes__node_id__ai_gateway_budgets__service__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/ai-gateway/budgets/{service}\n  method: delete\n  operationId: remove_budget_api_nodes__node_id__ai_gateway_budgets__service__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/domains\n  method: get\n  operationId: list_domains_api_nodes__node_id__services__service__domains_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/nodes/{node_id}/services/{service}/domains/{domain}\n  method: put\n  operationId: bind_domain_api_nodes__node_id__services__service__domains__domain__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/domains/{domain}\n  method: delete\n  operationId: release_domain_api_nodes__node_id__services__service__domains__domain__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nodes/{node_id}/services/{service}/domains/{domain}/check\n  method:\
  \ get\n  operationId: check_domain_api_nodes__node_id__services__service__domains__domain__check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nodes/{node_id}/services/{service}/cloud-domains\n  method: get\n  operationId: list_cloud_domains_api_nodes__node_id__services__service__cloud_domains_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (56 KB total) ---\n# Full source: https://artifacts.apis.io/nerdit-ai/agentic-access/nerdit-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/nerdit-ai/agentic-access/nerdit-ai-agentic-access.yml
summary_line: 172 operations · 89 acting · 12 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Cloud
- Platform
- Small Software
- Developer Tools
---
