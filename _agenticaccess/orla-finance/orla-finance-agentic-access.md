---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 18
api_specs:
- filename: orla-finance-agent-api-openapi.yml
  format: yaml
  label: Orla Agent API
  slug: orla-finance-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orla-finance/openapi/orla-finance-agent-api-openapi.yml
- filename: orla-finance-integration-api-openapi.yml
  format: yaml
  label: Orla Integration API
  slug: orla-finance-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orla-finance/openapi/orla-finance-integration-api-openapi.yml
consequence_counts:
  physical: 15
  read: 18
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Orla Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/spaces/{space_id}/chain-payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/spaces/{space_id}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/spaces/{space_id}/wallet/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/client
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/close
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/credit-notes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/due-date
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/remind
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/seller
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/invoices/{invoice_id}/void
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /integration/payment-requests
operation_count: 49
overview: 'Orla exposes 49 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 16 write, and 15 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Orla
provider_slug: orla-finance
slug: orla-finance-agentic-access
source_filename: orla-finance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/orla-finance-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 18\n    acting: 31\n  by_consequence:\n    read: 18\n    write: 16\n    physical: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /agent/me\n  method: get\n  operationId: whoami_agent_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/accounts\n  method: get\n  operationId: list_accounts_agent_spaces__space_id__accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/allowance\n  method: get\n  operationId: allowance_left_agent_spaces__space_id__allowance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/card\n  method: get\n  operationId: agent_card_agent_spaces__space_id__card_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/card/code\n  method: post\n  operationId: agent_card_code_agent_spaces__space_id__card_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/card/details\n\
  \  method: post\n  operationId: agent_card_details_agent_spaces__space_id__card_details_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/card/intents\n  method: get\n  operationId: card_intents_agent_spaces__space_id__card_intents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/card/intents\n  method: post\n  operationId: open_card_intent_agent_spaces__space_id__card_intents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/card/intents/{intent_id}/cancel\n  method: post\n  operationId: cancel_card_intent_agent_spaces__space_id__card_intents__intent_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/card/reveal\n  method: post\n  operationId: agent_card_reveal_agent_spaces__space_id__card_reveal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/categories\n  method: get\n  operationId:\
  \ list_categories_agent_spaces__space_id__categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/chain-payments\n  method: post\n  operationId: propose_chain_payment_agent_spaces__space_id__chain_payments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/grant-change\n  method: post\n  operationId: request_grant_change_agent_spaces__space_id__grant_change_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/payments\n  method: get\n  operationId: list_payments_agent_spaces__space_id__payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/payments\n  method: post\n  operationId: propose_payment_agent_spaces__space_id__payments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/transactions\n  method: get\n  operationId: list_transactions_agent_spaces__space_id__transactions_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/transactions\n  method: post\n  operationId: book_transaction_agent_spaces__space_id__transactions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/transactions/{tx_id}\n  method: patch\n  operationId: amend_transaction_agent_spaces__space_id__transactions__tx_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/wallet\n  method: get\n\
  \  operationId: agent_wallet_agent_spaces__space_id__wallet_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/spaces/{space_id}/wallet/transfers\n  method: post\n  operationId: wallet_transfer_agent_spaces__space_id__wallet_transfers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/spaces/{space_id}/x402\n  method: post\n  operationId: pay_for_resource_agent_spaces__space_id__x402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/accounts\n  method: get\n  operationId: list_accounts_integration_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/accounts\n  method: post\n  operationId: create_account_integration_accounts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/accounts/{account_id}\n  method: patch\n  operationId: propose_account_details_integration_accounts__account_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/accounts/{account_id}/proposal\n  method: get\n  operationId: account_proposal_integration_accounts__account_id__proposal_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/charges\n  method: post\n  operationId: charge_a_client_integration_charges_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/contacts\n  method: post\n  operationId: create_contact_integration_contacts_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/contacts/{contact_id}\n  method: patch\n  operationId: patch_contact_integration_contacts__contact_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/contacts/{contact_id}/chats\n  method: get\n  operationId: contact_chats_integration_contacts__contact_id__chats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/contacts/{contact_id}/documents/{document_id}\n  method: get\n  operationId:\
  \ client_document_integration_contacts__contact_id__documents__document_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/contacts/{contact_id}/proposal\n  method: get\n  operationId: contact_proposal_integration_contacts__contact_id__proposal_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/contacts/{contact_id}/rails\n  method: post\n  operationId: propose_contact_rail_integration_contacts__contact_id__rails_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/contacts/{contact_id}/telegram-link\n\
  \  method: post\n  operationId: mint_client_link_integration_contacts__contact_id__telegram_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices\n  method: get\n  operationId: find_invoices_integration_invoices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/invoices\n  method: post\n  operationId: create_invoice_integration_invoices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}\n  method: get\n  operationId: get_invoice_integration_invoices__invoice_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/invoices/{invoice_id}/client\n  method: post\n  operationId: set_invoice_client_integration_invoices__invoice_id__client_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/close\n  method: post\n  operationId: close_written_off_integration_invoices__invoice_id__close_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/credit-notes\n  method: post\n  operationId: issue_credit_note_integration_invoices__invoice_id__credit_notes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/due-date\n  method: post\n  operationId: move_due_date_integration_invoices__invoice_id__due_date_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/payments\n  method: post\n  operationId: record_payment_integration_invoices__invoice_id__payments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/remind\n  method: post\n  operationId: remind_invoice_integration_invoices__invoice_id__remind_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/seller\n  method: post\n  operationId: set_invoice_seller_integration_invoices__invoice_id__seller_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/send\n  method: post\n  operationId: send_invoice_integration_invoices__invoice_id__send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/invoices/{invoice_id}/void\n  method: post\n  operationId: void_invoice_integration_invoices__invoice_id__void_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/payment-requests\n  method: post\n  operationId: create_payment_request_integration_payment_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration/payment-requests/{token}\n  method: get\n  operationId: read_payment_request_integration_payment_requests__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/ping\n  method: get\n  operationId: ping_integration_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/transactions\n  method: post\n  operationId: push_transactions_integration_transactions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/orla-finance/agentic-access/orla-finance-agentic-access.yml
summary_line: 49 operations · 31 acting
tags:
- Finance
- Payments
- Automation
- Artificial Intelligence
- Banking
---
