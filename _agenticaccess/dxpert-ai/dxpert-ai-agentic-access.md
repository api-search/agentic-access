---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 14
api_specs:
- filename: dxpert-ai-account-api-openapi.yml
  format: yaml
  label: dxpert.ai Account API
  slug: dxpert-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-account-api-openapi.yml
- filename: dxpert-ai-agents-api-openapi.yml
  format: yaml
  label: dxpert.ai Agents API
  slug: dxpert-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-agents-api-openapi.yml
- filename: dxpert-ai-architect-api-openapi.yml
  format: yaml
  label: dxpert.ai Architect API
  slug: dxpert-ai-architect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-architect-api-openapi.yml
- filename: dxpert-ai-billing-api-openapi.yml
  format: yaml
  label: dxpert.ai Billing API
  slug: dxpert-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-billing-api-openapi.yml
- filename: dxpert-ai-billing-portal-api-openapi.yml
  format: yaml
  label: dxpert.ai Billing Portal API
  slug: dxpert-ai-billing-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-billing-portal-api-openapi.yml
- filename: dxpert-ai-catalog-api-openapi.yml
  format: yaml
  label: dxpert.ai Catalog API
  slug: dxpert-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-catalog-api-openapi.yml
- filename: dxpert-ai-chat-api-openapi.yml
  format: yaml
  label: dxpert.ai Chat API
  slug: dxpert-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-chat-api-openapi.yml
- filename: dxpert-ai-checkout-api-openapi.yml
  format: yaml
  label: dxpert.ai Checkout API
  slug: dxpert-ai-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-checkout-api-openapi.yml
- filename: dxpert-ai-diagnostic-api-openapi.yml
  format: yaml
  label: dxpert.ai Diagnostic API
  slug: dxpert-ai-diagnostic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-diagnostic-api-openapi.yml
- filename: dxpert-ai-health-api-openapi.yml
  format: yaml
  label: dxpert.ai Health API
  slug: dxpert-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-health-api-openapi.yml
- filename: dxpert-ai-runtime-api-openapi.yml
  format: yaml
  label: dxpert.ai Runtime API
  slug: dxpert-ai-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-runtime-api-openapi.yml
- filename: dxpert-ai-system-capabilities-json-api-openapi.yml
  format: yaml
  label: dxpert.ai System Capabilities.json API
  slug: dxpert-ai-system-capabilities-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-system-capabilities-json-api-openapi.yml
- filename: dxpert-ai-tools-api-openapi.yml
  format: yaml
  label: dxpert.ai Tools API
  slug: dxpert-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-tools-api-openapi.yml
consequence_counts:
  physical: 3
  read: 14
  safety-critical: 1
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: dxpert.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/account/recovery/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/account/purchases/refresh
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout/roadmap
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout/{product}
operation_count: 41
overview: 'dxpert.ai exposes 41 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 23 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: dxpert.ai
provider_slug: dxpert-ai
slug: dxpert-ai-agentic-access
source_filename: dxpert-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/dxpert-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 14\n    acting: 27\n  by_consequence:\n    read: 14\n    write: 23\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/account/intake/roadmap\n  method: get\n  operationId: account_roadmap_intake_get_api_account_intake_roadmap_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/intake/roadmap\n  method: put\n  operationId: account_roadmap_intake_put_api_account_intake_roadmap_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/intake/roadmap/submit\n  method: post\n  operationId: account_roadmap_intake_submit_api_account_intake_roadmap_submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/invoices\n  method: get\n  operationId: account_invoices_api_account_invoices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/keys\n  method: post\n  operationId: account_create_key_api_account_keys_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/keys/ensure\n  method: post\n  operationId: account_ensure_key_api_account_keys_ensure_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/keys/{key_id}\n  method: delete\n  operationId: account_delete_key_api_account_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/kit\n  method: get\n  operationId: account_kit_api_account_kit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/login\n  method: post\n  operationId: account_login_api_account_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/me\n  method: get\n  operationId: account_me_api_account_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/password\n  method: post\n  operationId: account_password_update_api_account_password_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/profile\n  method: put\n  operationId: account_profile_update_api_account_profile_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/purchases/refresh\n  method: post\n  operationId: account_purchases_refresh_api_account_purchases_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/recovery/password\n  method: post\n  operationId: account_recover_password_api_account_recovery_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/recovery/reset\n  method: post\n  operationId: account_reset_password_api_account_recovery_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/account/recovery/username\n\
  \  method: post\n  operationId: account_recover_username_api_account_recovery_username_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/services/{product}/cancel\n  method: post\n  operationId: account_service_cancel_api_account_services__product__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/signup\n  method: post\n  operationId: account_signup_api_account_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/storefront\n  method: get\n  operationId: account_storefront_api_account_storefront_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/usage\n  method: get\n  operationId: account_usage_api_account_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/alarm-triage\n  method: post\n  operationId: alarm_triage_api_agents_alarm_triage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/catalog\n  method: get\n  operationId: agents_public_catalog_api_agents_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/maintenance-copilot\n  method: post\n  operationId: maintenance_copilot_api_agents_maintenance_copilot_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/manifest/{agent_slug}\n  method: get\n  operationId: agent_manifest_api_agents_manifest__agent_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/oee-narrator\n\
  \  method: post\n  operationId: oee_narrator_api_agents_oee_narrator_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/root-cause\n  method: post\n  operationId: root_cause_api_agents_root_cause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/setup\n  method: post\n  operationId: agents_setup_api_agents_setup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/shift-report\n  method: post\n  operationId: shift_report_api_agents_shift_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/architect\n  method: post\n  operationId: architect_api_architect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing-portal\n  method: post\n  operationId: billing_portal_api_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/mode\n  method: get\n  operationId: billing_mode_api_billing_mode_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog\n  method: get\n  operationId: catalog_api_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat\n  method: post\n  operationId: chat_api_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/checkout/confirm\n  method: get\n  operationId: checkout_confirm_api_checkout_confirm_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout/roadmap\n  method: post\n  operationId: checkout_roadmap_api_checkout_roadmap_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checkout/{product}\n  method: post\n  operationId: checkout_product_api_checkout__product__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/diagnostic\n  method: post\n  operationId: diagnostic_api_diagnostic_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runtime/manifest\n  method: get\n  operationId: get_runtime_manifest_api_runtime_manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/csv-to-bundle\n  method: post\n  operationId: csv_to_bundle_api_tools_csv_to_bundle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system-capabilities.json\n  method: get\n  operationId: system_capabilities_manifest_system_capabilities_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dxpert-ai/agentic-access/dxpert-ai-agentic-access.yml
summary_line: 41 operations · 27 acting · 1 human-in-the-loop
tags:
- Company
- Industrial AI
- Industry 4.0
- Manufacturing
- Unified Namespace
- Digital Transformation
- AI Agents
- MCP
---
