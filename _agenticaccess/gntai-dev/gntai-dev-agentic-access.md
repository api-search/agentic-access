---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 36
api_specs:
- filename: gntai-dev-billing-api-openapi.yml
  format: yaml
  label: gnt.ai Billing API
  slug: gntai-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-billing-api-openapi.yml
- filename: gntai-dev-brain-api-openapi.yml
  format: yaml
  label: gnt.ai Brain API
  slug: gntai-dev-brain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-brain-api-openapi.yml
- filename: gntai-dev-gaps-api-openapi.yml
  format: yaml
  label: gnt.ai Gaps API
  slug: gntai-dev-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-gaps-api-openapi.yml
- filename: gntai-dev-github-api-openapi.yml
  format: yaml
  label: gnt.ai GitHub API
  slug: gntai-dev-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-github-api-openapi.yml
- filename: gntai-dev-github-webhook-api-openapi.yml
  format: yaml
  label: gnt.ai Github Webhook API
  slug: gntai-dev-github-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-github-webhook-api-openapi.yml
- filename: gntai-dev-healthz-api-openapi.yml
  format: yaml
  label: gnt.ai Healthz API
  slug: gntai-dev-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-healthz-api-openapi.yml
- filename: gntai-dev-intercom-api-openapi.yml
  format: yaml
  label: gnt.ai Intercom API
  slug: gntai-dev-intercom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-intercom-api-openapi.yml
- filename: gntai-dev-linear-api-openapi.yml
  format: yaml
  label: gnt.ai Linear API
  slug: gntai-dev-linear-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-linear-api-openapi.yml
- filename: gntai-dev-notion-api-openapi.yml
  format: yaml
  label: gnt.ai Notion API
  slug: gntai-dev-notion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-notion-api-openapi.yml
- filename: gntai-dev-org-admin-api-openapi.yml
  format: yaml
  label: gnt.ai Org Admin API
  slug: gntai-dev-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-org-admin-api-openapi.yml
- filename: gntai-dev-platform-admin-api-openapi.yml
  format: yaml
  label: gnt.ai Platform Admin API
  slug: gntai-dev-platform-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-platform-admin-api-openapi.yml
- filename: gntai-dev-roi-api-openapi.yml
  format: yaml
  label: gnt.ai Roi API
  slug: gntai-dev-roi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-roi-api-openapi.yml
- filename: gntai-dev-rules-api-openapi.yml
  format: yaml
  label: gnt.ai Rules API
  slug: gntai-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-rules-api-openapi.yml
- filename: gntai-dev-settings-api-openapi.yml
  format: yaml
  label: gnt.ai Settings API
  slug: gntai-dev-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-settings-api-openapi.yml
- filename: gntai-dev-skill-packs-api-openapi.yml
  format: yaml
  label: gnt.ai Skill Packs API
  slug: gntai-dev-skill-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-skill-packs-api-openapi.yml
- filename: gntai-dev-slack-api-openapi.yml
  format: yaml
  label: gnt.ai Slack API
  slug: gntai-dev-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-slack-api-openapi.yml
- filename: gntai-dev-transcribe-api-openapi.yml
  format: yaml
  label: gnt.ai Transcribe API
  slug: gntai-dev-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-transcribe-api-openapi.yml
- filename: gntai-dev-webhooks-api-openapi.yml
  format: yaml
  label: gnt.ai Webhooks API
  slug: gntai-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-webhooks-api-openapi.yml
- filename: gntai-dev-zendesk-api-openapi.yml
  format: yaml
  label: gnt.ai Zendesk API
  slug: gntai-dev-zendesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gntai-dev/openapi/gntai-dev-zendesk-api-openapi.yml
consequence_counts:
  physical: 1
  read: 36
  safety-critical: 3
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: gnt.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/settings/cli-keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/settings/mcp-keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/settings/webhook-tokens/{token_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 68
overview: 'gnt.ai exposes 68 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 28 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: gnt.ai
provider_slug: gntai-dev
slug: gntai-dev-agentic-access
source_filename: gntai-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gntai-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    connected: 36\n    acting: 32\n  by_consequence:\n    read: 36\n    write: 28\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/brain/summary\n  method: get\n  operationId: brain_summary_v1_brain_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onboarding/status\n  method: get\n  operationId: onboarding_status_v1_onboarding_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skill-packs/latest.zip\n  method: get\n  operationId: latest_skill_pack_v1_skill_packs_latest_zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/whoami\n  method: get\n  operationId: whoami_v1_whoami_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/cli-key\n  method: post\n  operationId: create_cli_key_v1_settings_cli_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/cli-key/poll\n  method: get\n  operationId: poll_cli_key_v1_settings_cli_key_poll_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/mcp-keys\n  method: get\n  operationId: list_mcp_keys_v1_settings_mcp_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/mcp-keys\n  method: post\n  operationId: create_mcp_key_v1_settings_mcp_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/mcp-keys/{key_id}/revoke\n  method: post\n  operationId: revoke_mcp_key_v1_settings_mcp_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/settings/mcp-keys/{key_id}/rotate\n  method: post\n  operationId: rotate_mcp_key_v1_settings_mcp_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/cli-keys\n  method: get\n  operationId: list_cli_keys_v1_settings_cli_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/cli-keys/{key_id}/revoke\n  method: post\n  operationId: revoke_cli_key_v1_settings_cli_keys__key_id__revoke_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/settings/cli-keys/{key_id}/rotate\n  method: post\n  operationId: rotate_cli_key_v1_settings_cli_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/webhook-tokens\n  method: get\n  operationId: list_webhook_tokens_v1_settings_webhook_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/settings/webhook-tokens\n  method: post\n  operationId: create_webhook_token_v1_settings_webhook_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/webhook-tokens/{token_id}/revoke\n  method: post\n  operationId: revoke_webhook_token_v1_settings_webhook_tokens__token_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/rules\n  method: post\n  operationId: create_rule_v1_rules_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules\n  method: get\n  operationId: list_rules_v1_rules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules/staleness/due\n  method: get\n  operationId: get_rules_due_for_revalidation_v1_rules_staleness_due_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules/{rule_id}\n  method: get\n  operationId: get_rule_v1_rules__rule_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules/{rule_id}/submit\n  method: post\n  operationId:\
  \ submit_rule_v1_rules__rule_id__submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/{rule_id}/propose\n  method: post\n  operationId: propose_rule_v1_rules__rule_id__propose_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/batch-propose\n  method: post\n  operationId: batch_propose_rules_v1_rules_batch_propose_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/{rule_id}/reject\n  method: post\n  operationId: reject_rule_v1_rules__rule_id__reject_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/{rule_id}/deprecate\n  method: post\n  operationId: deprecate_rule_v1_rules__rule_id__deprecate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/{rule_id}/edit\n  method: post\n  operationId: edit_rule_v1_rules__rule_id__edit_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe\n  method: post\n  operationId: transcribe_v1_transcribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/slack/install-url\n  method: get\n  operationId: install_url_v1_slack_install_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/slack/oauth/callback\n  method: get\n  operationId: oauth_callback_v1_slack_oauth_callback_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/slack/command\n  method: post\n  operationId: slash_command_v1_slack_command_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/github\n  method: get\n  operationId: get_github_connection_v1_settings_github_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/github\n  method: post\n  operationId: connect_github_v1_settings_github_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/github\n  method: delete\n  operationId: disconnect_github_v1_settings_github_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/github/app/install-url\n  method: get\n  operationId: github_app_install_url_v1_settings_github_app_install_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/github/app/callback\n  method: get\n  operationId: github_app_callback_v1_settings_github_app_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/github/webhook\n  method: post\n  operationId: github_webhook_v1_github_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/status\n  method: get\n  operationId: billing_status_v1_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/payment-method\n  method: get\n  operationId: payment_method_v1_billing_payment_method_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/invoices\n  method: get\n  operationId: invoices_v1_billing_invoices_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: portal_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/cancel\n  method: post\n  operationId:\
  \ cancel_v1_billing_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook\n  method: post\n  operationId: webhook_v1_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gaps\n  method: get\n  operationId: get_gaps_v1_gaps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/roi/summary\n  method: get\n  operationId: get_roi_summary_v1_roi_summary_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/ingest/{token}\n  method: post\n  operationId: ingest_webhook_v1_webhooks_ingest__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/org/offboarding/request\n  method: post\n  operationId: request_offboarding_v1_org_offboarding_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/org/offboarding/confirm\n  method: post\n  operationId: confirm_offboarding_v1_org_offboarding_confirm_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform-admin/orgs\n  method: get\n  operationId: list_orgs_v1_platform_admin_orgs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform-admin/orgs/{org_id}\n  method: get\n  operationId: get_org_detail_v1_platform_admin_orgs__org_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform-admin/orgs/{org_id}/plan-tier\n  method: post\n  operationId: set_plan_tier_v1_platform_admin_orgs__org_id__plan_tier_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/zendesk\n  method: get\n  operationId: get_zendesk_connection_v1_settings_zendesk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/zendesk\n  method: post\n  operationId: connect_zendesk_v1_settings_zendesk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/zendesk\n  method: delete\n  operationId: disconnect_zendesk_v1_settings_zendesk_delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/zendesk/sync-status\n  method: get\n  operationId: zendesk_sync_status_v1_settings_zendesk_sync_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/intercom\n  method: get\n  operationId: get_intercom_connection_v1_settings_intercom_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/intercom\n  method: post\n  operationId: connect_intercom_v1_settings_intercom_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/intercom\n  method: delete\n  operationId: disconnect_intercom_v1_settings_intercom_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/intercom/sync-status\n  method: get\n  operationId: intercom_sync_status_v1_settings_intercom_sync_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notion/install-url\n  method: get\n  operationId: install_url_v1_notion_install_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notion/oauth/callback\n  method: get\n  operationId: oauth_callback_v1_notion_oauth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notion/status\n  method: get\n  operationId: status_v1_notion_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notion/token\n  method: get\n  operationId: token_v1_notion_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/linear/install-url\n  method: get\n  operationId: install_url_v1_linear_install_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/linear/oauth/callback\n  method: get\n  operationId: oauth_callback_v1_linear_oauth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/linear/status\n  method: get\n  operationId: status_v1_linear_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/linear/token\n  method: get\n  operationId: token_v1_linear_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gntai-dev/agentic-access/gntai-dev-agentic-access.yml
summary_line: 68 operations · 32 acting · 3 human-in-the-loop
tags:
- Artificial Intelligence
- Governance
- Compliance
- Security
- Automation
---
