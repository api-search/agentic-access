---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 22
api_specs:
- filename: suxession-fr-account-api-openapi.yml
  format: yaml
  label: Suxession Account API
  slug: suxession-fr-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-account-api-openapi.yml
- filename: suxession-fr-billing-portal-api-openapi.yml
  format: yaml
  label: Suxession Billing Portal API
  slug: suxession-fr-billing-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-billing-portal-api-openapi.yml
- filename: suxession-fr-calcul-api-openapi.yml
  format: yaml
  label: Suxession Calcul API
  slug: suxession-fr-calcul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-calcul-api-openapi.yml
- filename: suxession-fr-check-partner-code-api-openapi.yml
  format: yaml
  label: Suxession Check Partner Code API
  slug: suxession-fr-check-partner-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-check-partner-code-api-openapi.yml
- filename: suxession-fr-comparer-api-openapi.yml
  format: yaml
  label: Suxession Comparer API
  slug: suxession-fr-comparer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-comparer-api-openapi.yml
- filename: suxession-fr-consent-api-openapi.yml
  format: yaml
  label: Suxession Consent API
  slug: suxession-fr-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-consent-api-openapi.yml
- filename: suxession-fr-create-checkout-session-anonymous-api-openapi.yml
  format: yaml
  label: Suxession Create Checkout Session Anonymous API
  slug: suxession-fr-create-checkout-session-anonymous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-create-checkout-session-anonymous-api-openapi.yml
- filename: suxession-fr-create-checkout-session-api-openapi.yml
  format: yaml
  label: Suxession Create Checkout Session API
  slug: suxession-fr-create-checkout-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-create-checkout-session-api-openapi.yml
- filename: suxession-fr-export-strategie-pdf-api-openapi.yml
  format: yaml
  label: Suxession Export Strategie Pdf API
  slug: suxession-fr-export-strategie-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-export-strategie-pdf-api-openapi.yml
- filename: suxession-fr-health-api-openapi.yml
  format: yaml
  label: Suxession Health API
  slug: suxession-fr-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-health-api-openapi.yml
- filename: suxession-fr-ingest-api-openapi.yml
  format: yaml
  label: Suxession Ingest API
  slug: suxession-fr-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-ingest-api-openapi.yml
- filename: suxession-fr-mcp-api-openapi.yml
  format: yaml
  label: Suxession MCP API
  slug: suxession-fr-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-mcp-api-openapi.yml
- filename: suxession-fr-optimiser-api-openapi.yml
  format: yaml
  label: Suxession Optimiser API
  slug: suxession-fr-optimiser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-optimiser-api-openapi.yml
- filename: suxession-fr-rapport-pdf-api-openapi.yml
  format: yaml
  label: Suxession Rapport Pdf API
  slug: suxession-fr-rapport-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-rapport-pdf-api-openapi.yml
- filename: suxession-fr-scenarios-api-openapi.yml
  format: yaml
  label: Suxession Scenarios API
  slug: suxession-fr-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-scenarios-api-openapi.yml
- filename: suxession-fr-session-api-openapi.yml
  format: yaml
  label: Suxession Session API
  slug: suxession-fr-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-session-api-openapi.yml
- filename: suxession-fr-simulations-api-openapi.yml
  format: yaml
  label: Suxession Simulations API
  slug: suxession-fr-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-simulations-api-openapi.yml
- filename: suxession-fr-temporal-horizons-api-openapi.yml
  format: yaml
  label: Suxession Temporal Horizons API
  slug: suxession-fr-temporal-horizons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-temporal-horizons-api-openapi.yml
- filename: suxession-fr-webhooks-api-openapi.yml
  format: yaml
  label: Suxession Webhooks API
  slug: suxession-fr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suxession-fr/openapi/suxession-fr-webhooks-api-openapi.yml
consequence_counts:
  physical: 4
  read: 22
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Suxession Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/create-checkout-session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/create-checkout-session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/create-checkout-session-anonymous
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/create-checkout-session-anonymous
operation_count: 56
overview: 'Suxession exposes 56 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 30 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Suxession
provider_slug: suxession-fr
slug: suxession-fr-agentic-access
source_filename: suxession-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/openapi.json, openapi/suxession-fr-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    connected: 22\n    acting: 34\n  by_consequence:\n    read: 22\n    write: 30\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calcul\n  method: post\n  operationId: calcul_api_v1_calcul_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scenarios\n  method: post\n  operationId: scenarios_api_v1_scenarios_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check-partner-code\n  method: get\n  operationId: check_partner_code_endpoint_api_v1_check_partner_code_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/optimiser\n  method: post\n  operationId: optimiser_api_v1_optimiser_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comparer\n  method: post\n  operationId: comparer_api_v1_comparer_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/temporal-horizons\n  method: post\n  operationId: temporal_horizons_api_v1_temporal_horizons_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/create-checkout-session\n  method: post\n  operationId:\
  \ create_checkout_session_api_v1_create_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/create-checkout-session-anonymous\n  method: post\n  operationId: create_checkout_session_anonymous_api_v1_create_checkout_session_anonymous_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing-portal\n  method: post\n  operationId: billing_portal_api_v1_billing_portal_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/session\n  method: get\n  operationId: load_session_api_v1_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/session\n  method: put\n  operationId: save_session_api_v1_session_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/simulations\n  method: get\n  operationId: list_simulations_api_v1_simulations_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/simulations\n  method: post\n  operationId: save_simulation_api_v1_simulations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/simulations/{sim_id}\n  method: get\n  operationId: get_simulation_api_v1_simulations__sim_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/consent\n  method: post\n  operationId: save_consent_api_v1_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/delete\n  method: post\n  operationId: delete_account_api_v1_account_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/export\n  method: get\n  operationId: export_account_api_v1_account_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rapport-pdf\n  method: post\n  operationId: rapport_pdf_api_v1_rapport_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export-strategie-pdf\n  method: post\n  operationId: export_strategie_pdf_api_v1_export_strategie_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mcp/paiement\n  method: get\n  operationId: paiement_api_v1_mcp_paiement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp/paiement\n  method: post\n  operationId: paiement_api_v1_mcp_paiement_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mcp/entitlement\n  method: get\n  operationId: entitlement_api_v1_mcp_entitlement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp/oracle\n  method: get\n  operationId: oracle_api_v1_mcp_oracle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/stripe\n  method: post\n  operationId: stripe_webhook_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/{path}\n  method: options\n  operationId:\
  \ posthog_proxy_ingest__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/{path}\n  method: get\n  operationId: posthog_proxy_ingest__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/{path}\n  method: post\n  operationId: posthog_proxy_ingest__path__options\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/calcul\n  method: post\n  operationId: calcul_api_v1_calcul_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scenarios\n  method: post\n  operationId: scenarios_api_v1_scenarios_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check-partner-code\n  method: get\n  operationId: check_partner_code_endpoint_api_v1_check_partner_code_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/optimiser\n  method: post\n  operationId: optimiser_api_v1_optimiser_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comparer\n  method: post\n  operationId: comparer_api_v1_comparer_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/temporal-horizons\n  method: post\n  operationId: temporal_horizons_api_v1_temporal_horizons_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/create-checkout-session\n  method: post\n  operationId: create_checkout_session_api_v1_create_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/create-checkout-session-anonymous\n  method: post\n  operationId: create_checkout_session_anonymous_api_v1_create_checkout_session_anonymous_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing-portal\n  method: post\n  operationId: billing_portal_api_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/session\n  method: get\n  operationId: load_session_api_v1_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/session\n  method: put\n  operationId: save_session_api_v1_session_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/simulations\n  method: get\n  operationId: list_simulations_api_v1_simulations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/simulations\n  method: post\n  operationId: save_simulation_api_v1_simulations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/simulations/{sim_id}\n  method: get\n  operationId: get_simulation_api_v1_simulations__sim_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/consent\n  method: post\n\
  \  operationId: save_consent_api_v1_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/delete\n  method: post\n  operationId: delete_account_api_v1_account_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/export\n  method: get\n  operationId: export_account_api_v1_account_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rapport-pdf\n  method: post\n\
  \  operationId: rapport_pdf_api_v1_rapport_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export-strategie-pdf\n  method: post\n  operationId: export_strategie_pdf_api_v1_export_strategie_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mcp/paiement\n  method: get\n  operationId: paiement_api_v1_mcp_paiement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp/paiement\n\
  \  method: post\n  operationId: paiement_api_v1_mcp_paiement_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mcp/entitlement\n  method: get\n  operationId: entitlement_api_v1_mcp_entitlement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp/oracle\n  method: get\n  operationId: oracle_api_v1_mcp_oracle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/stripe\n  method: post\n  operationId: stripe_webhook_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/{path}\n  method: options\n  operationId: posthog_proxy_ingest__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/{path}\n  method: get\n  operationId: posthog_proxy_ingest__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/{path}\n  method: post\n  operationId: posthog_proxy_ingest__path__options\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/suxession-fr/agentic-access/suxession-fr-agentic-access.yml
summary_line: 56 operations · 34 acting
tags:
- Company
- Inheritance
- Taxation
- Finance
- France
- Simulation
---
