---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 22
api_specs:
- filename: debitmydata-directory-api-openapi.yml
  format: yaml
  label: Debit My Data Directory API
  slug: debitmydata-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-directory-api-openapi.yml
- filename: debitmydata-discovery-api-openapi.yml
  format: yaml
  label: Debit My Data Discovery API
  slug: debitmydata-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-discovery-api-openapi.yml
- filename: debitmydata-donations-api-openapi.yml
  format: yaml
  label: Debit My Data Donations API
  slug: debitmydata-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-donations-api-openapi.yml
- filename: debitmydata-health-api-openapi.yml
  format: yaml
  label: Debit My Data Health API
  slug: debitmydata-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-health-api-openapi.yml
- filename: debitmydata-identities-api-openapi.yml
  format: yaml
  label: Debit My Data Identities API
  slug: debitmydata-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-identities-api-openapi.yml
- filename: debitmydata-owners-api-openapi.yml
  format: yaml
  label: Debit My Data Owners API
  slug: debitmydata-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-owners-api-openapi.yml
- filename: debitmydata-payments-api-openapi.yml
  format: yaml
  label: Debit My Data Payments API
  slug: debitmydata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-payments-api-openapi.yml
- filename: debitmydata-products-api-openapi.yml
  format: yaml
  label: Debit My Data Products API
  slug: debitmydata-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-products-api-openapi.yml
- filename: debitmydata-registration-api-openapi.yml
  format: yaml
  label: Debit My Data Registration API
  slug: debitmydata-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-registration-api-openapi.yml
consequence_counts:
  physical: 5
  read: 22
  safety-critical: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Debit My Data Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/dids/registrations/{registration_intent_id}/controller-proofs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/dids/verifications
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/dids/{identity}/revocations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/dids/{identity}/revocations/{challenge_id}/signature
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/dids/registrations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/dids/{identity}/owner-changes/{change_id}/signatures
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/directory/{identity}/proofs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/{payment_intent_id}/references
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/products/purchases/{purchase_id}/complete
operation_count: 36
overview: 'Debit My Data exposes 36 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 5 write, 5 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Debit My Data
provider_slug: debitmydata
slug: debitmydata-agentic-access
source_filename: debitmydata-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/debitmydata-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 22\n    acting: 14\n  by_consequence:\n    read: 22\n    physical: 5\n    write: 5\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/discovery\n  method: get\n  operationId: discovery_v1_discovery_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-options\n  method: get\n  operationId: payment_options_v1_payment_options_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices/dmd-usd\n  method: get\n  operationId: dmd_price_v1_prices_dmd_usd_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dids/registration-quotes\n  method: post\n  operationId: create_quote_v1_dids_registration_quotes_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/{payment_intent_id}\n\
  \  method: get\n  operationId: payment_status_v1_payments__payment_intent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/{payment_intent_id}/references\n  method: post\n  operationId: submit_payment_reference_v1_payments__payment_intent_id__references_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dids/registrations/{registration_intent_id}/controller-challenges\n  method: post\n  operationId: create_challenge_v1_dids_registrations__registration_intent_id__controller_challenges_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dids/registrations/{registration_intent_id}/controller-proofs\n  method: post\n  operationId: submit_proof_v1_dids_registrations__registration_intent_id__controller_proofs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/dids/registrations\n  method: post\n  operationId: register_v1_dids_registrations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dids/registrations/{registration_intent_id}\n  method: get\n  operationId: registration_status_v1_dids_registrations__registration_intent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/donations/{name}\n  method: post\n  operationId: make_donation_v1_donations__name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donations/{purchase_id}\n  method: get\n  operationId: get_donation_v1_donations__purchase_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  operationId: products_v1_products_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{product}/quotes\n  method: post\n  operationId: quote_v1_products__product__quotes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/purchases/{purchase_id}\n  method: get\n  operationId: status_v1_products_purchases__purchase_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/purchases/{purchase_id}/complete\n\
  \  method: post\n  operationId: complete_v1_products_purchases__purchase_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dids/{identity_id}\n  method: get\n  operationId: identity_v1_dids__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dids/verifications\n  method: post\n  operationId: verify_v1_dids_verifications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/credentials/{credential_id}\n  method: get\n  operationId: credential_v1_credentials__credential_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entitlements/{identity_id}\n  method: get\n  operationId: entitlements_v1_entitlements__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{suffix}/did.json\n  method: get\n  operationId: agent_document_agents__suffix__did_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/did.json\n  method: get\n  operationId: issuer_document__well_known_did_json_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory\n  method: get\n  operationId: listings_v1_directory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/{identity}\n  method: get\n  operationId: listing_v1_directory__identity__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/{identity}/challenges\n  method: post\n  operationId: create_challenge_v1_directory__identity__challenges_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/directory/challenges/{challenge_id}\n  method: get\n  operationId: get_challenge_v1_directory_challenges__challenge_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/{identity}/proofs\n  method: post\n  operationId: submit_proof_v1_directory__identity__proofs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policies\n  method: get\n  operationId: policy_list_v1_policies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dids/{identity}/owner-changes\n\
  \  method: post\n  operationId: create_change_v1_dids__identity__owner_changes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dids/{identity}/owner-changes/{change_id}\n  method: get\n  operationId: get_change_v1_dids__identity__owner_changes__change_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dids/{identity}/owner-changes/{change_id}/signatures\n  method: post\n  operationId: submit_signature_v1_dids__identity__owner_changes__change_id__signatures_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dids/{identity}/revocations\n  method: post\n  operationId: create_revocation_v1_dids__identity__revocations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/dids/{identity}/revocations/{challenge_id}\n  method: get\n  operationId: get_revocation_v1_dids__identity__revocations__challenge_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dids/{identity}/revocations/{challenge_id}/signature\n  method: post\n  operationId: submit_revocation_v1_dids__identity__revocations__challenge_id__signature_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/debitmydata/agentic-access/debitmydata-agentic-access.yml
summary_line: 36 operations · 14 acting · 4 human-in-the-loop
tags:
- Decentralized Identifier
- Digital Identity
- AI Agents
- Verifiable Credential
---
