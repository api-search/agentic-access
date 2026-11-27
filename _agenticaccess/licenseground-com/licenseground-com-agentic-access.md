---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: licenseground-com-agent-keys-api-openapi.yml
  format: yaml
  label: LicenseGround Agent Keys API
  slug: licenseground-com-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-agent-keys-api-openapi.yml
- filename: licenseground-com-agent-topup-api-openapi.yml
  format: yaml
  label: LicenseGround Agent Topup API
  slug: licenseground-com-agent-topup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-agent-topup-api-openapi.yml
- filename: licenseground-com-checkout-api-openapi.yml
  format: yaml
  label: LicenseGround Checkout API
  slug: licenseground-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-checkout-api-openapi.yml
- filename: licenseground-com-compliance-check-api-openapi.yml
  format: yaml
  label: LicenseGround Compliance Check API
  slug: licenseground-com-compliance-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-compliance-check-api-openapi.yml
- filename: licenseground-com-federal-api-openapi.yml
  format: yaml
  label: LicenseGround Federal API
  slug: licenseground-com-federal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-federal-api-openapi.yml
- filename: licenseground-com-health-api-openapi.yml
  format: yaml
  label: LicenseGround Health API
  slug: licenseground-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-health-api-openapi.yml
- filename: licenseground-com-licenseground-api-api-openapi.yml
  format: yaml
  label: LicenseGround LicenseGround API
  slug: licenseground-com-licenseground-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-licenseground-api-api-openapi.yml
- filename: licenseground-com-safety-api-openapi.yml
  format: yaml
  label: LicenseGround Safety API
  slug: licenseground-com-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-safety-api-openapi.yml
- filename: licenseground-com-search-api-openapi.yml
  format: yaml
  label: LicenseGround Search API
  slug: licenseground-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-search-api-openapi.yml
- filename: licenseground-com-stripe-webhook-api-openapi.yml
  format: yaml
  label: LicenseGround Stripe Webhook API
  slug: licenseground-com-stripe-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-stripe-webhook-api-openapi.yml
- filename: licenseground-com-verify-api-openapi.yml
  format: yaml
  label: LicenseGround Verify API
  slug: licenseground-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: LicenseGround Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/safety/osha-audit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout/create-session
operation_count: 14
overview: 'LicenseGround exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LicenseGround
provider_slug: licenseground-com
slug: licenseground-com-agentic-access
source_filename: licenseground-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/licenseground-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    write: 6\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: landing_page__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health_check_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/verify\n  method: post\n  operationId: verify_license_v1_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compliance-check\n  method: post\n  operationId: check_compliance_v1_compliance_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search_contractors_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/federal/debarment-check\n\
  \  method: post\n  operationId: check_federal_debarment_endpoint_v1_federal_debarment_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/safety/osha-audit\n  method: post\n  operationId: check_osha_safety_endpoint_v1_safety_osha_audit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agent-keys\n  method: post\n  operationId: create_agent_api_key_v1_agent_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-keys/{api_key}\n  method: get\n  operationId: get_agent_key_status_v1_agent_keys__api_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-topup\n  method: post\n  operationId: top_up_agent_credits_v1_agent_topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout/create-session\n  method: post\n  operationId: create_checkout_session_endpoint_v1_checkout_create_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stripe-webhook\n  method: post\n  operationId: stripe_webhook_v1_stripe_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout/simulate-payment\n  method: get\n  operationId: simulate_checkout_payment_checkout_simulate_payment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/success\n  method: get\n  operationId: checkout_success_page_checkout_success_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/licenseground-com/agentic-access/licenseground-com-agentic-access.yml
summary_line: 14 operations · 8 acting · 1 human-in-the-loop
tags:
- Licensing
- Regulatory
- Artificial Intelligence
- Compliance
- Data
---
