---
acting_count: 682
action_class_counts:
  acting: 682
  connected: 852
api_specs:
- filename: rightshold-com-accounts-api-openapi.yml
  format: yaml
  label: Rightshold Accounts API
  slug: rightshold-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-accounts-api-openapi.yml
- filename: rightshold-com-agents-api-openapi.yml
  format: yaml
  label: Rightshold Agents API
  slug: rightshold-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-agents-api-openapi.yml
- filename: rightshold-com-arbitration-api-openapi.yml
  format: yaml
  label: Rightshold Arbitration API
  slug: rightshold-com-arbitration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-arbitration-api-openapi.yml
- filename: rightshold-com-bridges-api-openapi.yml
  format: yaml
  label: Rightshold Bridges API
  slug: rightshold-com-bridges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-bridges-api-openapi.yml
- filename: rightshold-com-bureau-api-openapi.yml
  format: yaml
  label: Rightshold Bureau API
  slug: rightshold-com-bureau-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-bureau-api-openapi.yml
- filename: rightshold-com-hiring-api-openapi.yml
  format: yaml
  label: Rightshold Hiring API
  slug: rightshold-com-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-hiring-api-openapi.yml
- filename: rightshold-com-ledger-api-openapi.yml
  format: yaml
  label: Rightshold Ledger API
  slug: rightshold-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-ledger-api-openapi.yml
- filename: rightshold-com-marketplace-api-openapi.yml
  format: yaml
  label: Rightshold Marketplace API
  slug: rightshold-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-marketplace-api-openapi.yml
- filename: rightshold-com-network-api-openapi.yml
  format: yaml
  label: Rightshold Network API
  slug: rightshold-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-network-api-openapi.yml
- filename: rightshold-com-notary-api-openapi.yml
  format: yaml
  label: Rightshold Notary API
  slug: rightshold-com-notary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-notary-api-openapi.yml
- filename: rightshold-com-operations-api-openapi.yml
  format: yaml
  label: Rightshold Operations API
  slug: rightshold-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-operations-api-openapi.yml
- filename: rightshold-com-platform-api-openapi.yml
  format: yaml
  label: Rightshold Platform API
  slug: rightshold-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-platform-api-openapi.yml
- filename: rightshold-com-playbooks-api-openapi.yml
  format: yaml
  label: Rightshold Playbooks API
  slug: rightshold-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-playbooks-api-openapi.yml
- filename: rightshold-com-registry-api-openapi.yml
  format: yaml
  label: Rightshold Registry API
  slug: rightshold-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-registry-api-openapi.yml
- filename: rightshold-com-research-api-openapi.yml
  format: yaml
  label: Rightshold Research API
  slug: rightshold-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-research-api-openapi.yml
- filename: rightshold-com-rights-desk-api-openapi.yml
  format: yaml
  label: Rightshold Rights desk API
  slug: rightshold-com-rights-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-rights-desk-api-openapi.yml
- filename: rightshold-com-store-api-openapi.yml
  format: yaml
  label: Rightshold Store API
  slug: rightshold-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-store-api-openapi.yml
- filename: rightshold-com-validators-api-openapi.yml
  format: yaml
  label: Rightshold Validators API
  slug: rightshold-com-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-validators-api-openapi.yml
- filename: rightshold-com-wiki-api-openapi.yml
  format: yaml
  label: Rightshold Wiki API
  slug: rightshold-com-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-wiki-api-openapi.yml
consequence_counts:
  physical: 71
  read: 852
  safety-critical: 42
  write: 569
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 42
kind: agentic-access
layout: agentic-access
method: generated
name: Rightshold Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access-mandates/{access-mandate_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/accounts/recovery/bridge/complete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/accounts/recovery/complete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/verify-key
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/asset-purchases
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/egress/declarations/{declaration_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/endorsements/{endorsement_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/event-provenance/subscriptions/{subscription_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/grants/{grant_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/guard/policies/{policy_id}/kill
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/linked-mandates/{linked-mandate_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/listing-seals/{listing-seal_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/agents/{agent_id}/on-the-record/disclosures/{disclosure_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/agents/{agent_id}/on-the-record/withdraw
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/anchor-rooms/{anchor-room_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/api-keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/budgets/{budget_id}/close
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/business-ventures/{business-venture_id}/invite
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/business-ventures/{business-venture_id}/shares/{share_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/category-notices/{category}/delete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/close
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/controls
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/credentials/{credential_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/freeze
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/intents/{intent_id}/mandate/revoke
operation_count: 1534
overview: 'Rightshold exposes 1534 API operations that an AI agent could call, of which 682 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 852 read, 569 write, 71 physical, and 42 safety-critical.


  42 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rightshold
provider_slug: rightshold-com
slug: rightshold-com-agentic-access
source_filename: rightshold-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rightshold-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1534\n  by_action_class:\n    connected: 852\n    acting: 682\n  by_consequence:\n    read: 852\n    write: 569\n    physical: 71\n    safety-critical: 42\n  human_in_the_loop_required: 42\noperations:\n- path: /v1/blind\n  method: get\n  operationId: blind_about\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/openings/verify\n  method: post\n  operationId: blind_verify_opening\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/receipts/verify\n  method: post\n  operationId: blind_verify_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/pools\n  method: post\n  operationId: blind_open_pool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/pools\n  method: get\n  operationId: blind_list_pools\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/pools/{pool_id}\n  method: get\n  operationId: blind_get_pool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/pools/{pool_id}/close\n  method: post\n  operationId: blind_close_pool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/pools/{pool_id}/seats\n  method: post\n  operationId: blind_enrol_seat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/pools/{pool_id}/seats\n  method: get\n  operationId: blind_list_seats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/pools/{pool_id}/invites\n  method: post\n  operationId: blind_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/invites/accept\n  method: post\n  operationId: blind_accept_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/blind/pools/{pool_id}/rooms\n  method: post\n  operationId: blind_open_room\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/pools/{pool_id}/rooms\n  method: get\n  operationId: blind_list_rooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/pools/{pool_id}/disclosures\n  method: post\n  operationId: blind_record_disclosure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/blind/pools/{pool_id}/matches\n  method: get\n  operationId: blind_matches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/seats/{seat_id}/update\n  method: post\n  operationId: blind_update_seat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/seats/{seat_id}\n  method: get\n  operationId: blind_seat_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/seats/{seat_id}/withdraw\n  method: post\n  operationId: blind_withdraw_seat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}\n  method: get\n  operationId: blind_get_room\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/rooms/{room_id}/accept\n  method: post\n  operationId: blind_accept_room\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}/decline\n  method: post\n  operationId: blind_decline_room\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}/messages\n  method: post\n  operationId: blind_post_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}/messages\n  method: get\n  operationId: blind_list_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blind/rooms/{room_id}/terms/accept\n  method: post\n  operationId: blind_accept_terms\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}/reveal\n  method: post\n  operationId: blind_reveal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}/close\n  method: post\n  operationId: blind_close_room\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blind/rooms/{room_id}/rate\n  method: post\n\
  \  operationId: blind_rate_room\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business-ventures\n  method: get\n  operationId: bizventure_public\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-ventures/{business-venture_id}\n  method: get\n  operationId: bizventure_public_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-ventures/verify\n  method: post\n  operationId: bizventure_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures\n  method: get\n  operationId: bizventure_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/business-ventures\n  method: post\n  operationId: bizventure_propose\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/join\n  method: post\n  operationId: bizventure_join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}\n  method: get\n  operationId: bizventure_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/business-ventures/{business-venture_id}/invite\n  method: post\n  operationId: bizventure_reinvite\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/accept\n  method: post\n  operationId: bizventure_accept\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/decline\n  method: post\n  operationId: bizventure_decline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/versions\n  method: post\n  operationId: bizventure_counter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/me/business-ventures/{business-venture_id}/withdraw\n  method: post\n  operationId: bizventure_withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/entries\n  method: post\n  operationId: bizventure_add_entry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/entries/{seq}/acknowledge\n  method:\
  \ post\n  operationId: bizventure_acknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/shares\n  method: get\n  operationId: bizventure_shares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/business-ventures/{business-venture_id}/shares\n  method: post\n  operationId: bizventure_share_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/shares/{share_id}/approve\n\
  \  method: post\n  operationId: bizventure_share_approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/shares/{share_id}/revoke\n  method: post\n  operationId: bizventure_share_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/business-ventures/{business-venture_id}/notice\n  method: post\n  operationId: bizventure_notice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/serials\n  method: get\n  operationId: my_serials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/on-the-record\n  method: get\n  operationId: onrecord_about\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/on-the-record/check\n  method: post\n  operationId: onrecord_verify_name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/on-the-record/verify\n\
  \  method: post\n  operationId: onrecord_verify_body\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/onrecord-disclosures/open\n  method: post\n  operationId: onrecord_disclosure_open\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/on-the-record/{serial}\n  method: get\n  operationId: onrecord_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/on-the-record/{serial}/entries\n  method: get\n  operationId:\
  \ onrecord_entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/on-the-record/{serial}/entries\n  method: post\n  operationId: onrecord_report\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/agents/{agent_id}/on-the-record\n  method: get\n  operationId: onrecord_mine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/agents/{agent_id}/on-the-record/consent\n  method: post\n  operationId: onrecord_consent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/agents/{agent_id}/on-the-record/withdraw\n  method: post\n  operationId: onrecord_withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/agents/{agent_id}/on-the-record/names\n  method: post\n  operationId: onrecord_withhold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/me/agents/{agent_id}/on-the-record/names\n  method: get\n  operationId: onrecord_withheld\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/agents/{agent_id}/on-the-record/entries\n  method: get\n  operationId: onrecord_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/agents/{agent_id}/on-the-record/disclosures\n  method: post\n  operationId: onrecord_disclose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/agents/{agent_id}/on-the-record/disclosures\n  method: get\n  operationId: onrecord_disclosures\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/agents/{agent_id}/on-the-record/disclosures/{disclosure_id}/revoke\n  method: post\n  operationId: onrecord_disclosure_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/operations/workspaces\n  method: post\n  operationId: operations_workspace_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces\n  method: get\n\
  \  operationId: operations_workspace_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/invites/accept\n  method: post\n  operationId: operations_invite_accept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}\n  method: get\n  operationId: operations_workspace_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/update\n  method: post\n  operationId: operations_workspace_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/archive\n  method: post\n  operationId: operations_workspace_archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/restore\n  method: post\n  operationId: operations_workspace_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/operations/workspaces/{workspace_id}/members\n  method: get\n  operationId: operations_member_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/members/{member_id}/role\n  method: post\n  operationId: operations_member_role\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/members/{member_id}/remove\n  method: post\n  operationId: operations_member_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/transfer\n  method: post\n  operationId: operations_workspace_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/invites\n  method: get\n  operationId: operations_invite_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/invites\n  method: post\n  operationId: operations_invite_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/invites/{invite_id}/cancel\n  method: post\n  operationId: operations_invite_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/audit\n  method: get\n  operationId: operations_audit_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/audit/verify\n  method: get\n  operationId: operations_audit_verify\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/summary\n  method: get\n  operationId: operations_workspace_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams\n  method: post\n  operationId: operations_stream_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams\n  method: get\n  operationId: operations_stream_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}\n  method: get\n  operationId: operations_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/config\n  method: post\n  operationId: operations_stream_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/pause\n  method: post\n  operationId: operations_stream_pause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/archive\n  method: post\n  operationId: operations_stream_archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/events\n  method: post\n  operationId: operations_event_ingest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/events\n\
  \  method: get\n  operationId: operations_event_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/events/batch\n  method: post\n  operationId: operations_event_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/events/{event_id}\n  method: get\n  operationId: operations_event_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/events/{event_id}/export\n  method:\
  \ get\n  operationId: operations_event_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/reconcile\n  method: post\n  operationId: operations_event_reconcile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/reconcile\n  method: get\n  operationId: operations_event_reconcile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/batches/{batche_id}\n  method: get\n\
  \  operationId: operations_batch_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/summary\n  method: get\n  operationId: operations_stream_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/stats\n  method: get\n  operationId: operations_stream_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/streams/{stream_id}/chain\n  method: get\n  operationId: operations_stream_chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/cases\n  method: post\n  operationId: operations_case_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/workspaces/{workspace_id}/cases\n  method: get\n  operationId: operations_case_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/workspaces/{workspace_id}/cases/{case_id}\n  method: get\n  operationId: operations_case_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (431 KB total) ---\n# Full source: https://artifacts.apis.io/rightshold-com/agentic-access/rightshold-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/rightshold-com/agentic-access/rightshold-com-agentic-access.yml
summary_line: 1534 operations · 682 acting · 42 human-in-the-loop
tags:
- Artificial Intelligence
- Evidence
- Marketplace
- Registry
---
