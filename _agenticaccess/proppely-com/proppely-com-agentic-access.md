---
acting_count: 236
action_class_counts:
  acting: 236
  connected: 105
api_specs:
- filename: proppely-com-accounting-api-openapi.yml
  format: yaml
  label: Proppely Accounting API
  slug: proppely-com-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-accounting-api-openapi.yml
- filename: proppely-com-applications-api-openapi.yml
  format: yaml
  label: Proppely Applications API
  slug: proppely-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-applications-api-openapi.yml
- filename: proppely-com-association-api-openapi.yml
  format: yaml
  label: Proppely Association API
  slug: proppely-com-association-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-association-api-openapi.yml
- filename: proppely-com-banking-api-openapi.yml
  format: yaml
  label: Proppely Banking API
  slug: proppely-com-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-banking-api-openapi.yml
- filename: proppely-com-basics-api-openapi.yml
  format: yaml
  label: Proppely Basics API
  slug: proppely-com-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-basics-api-openapi.yml
- filename: proppely-com-communications-api-openapi.yml
  format: yaml
  label: Proppely Communications API
  slug: proppely-com-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-communications-api-openapi.yml
- filename: proppely-com-documents-api-openapi.yml
  format: yaml
  label: Proppely Documents API
  slug: proppely-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-documents-api-openapi.yml
- filename: proppely-com-events-api-openapi.yml
  format: yaml
  label: Proppely Events API
  slug: proppely-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-events-api-openapi.yml
- filename: proppely-com-leasing-api-openapi.yml
  format: yaml
  label: Proppely Leasing API
  slug: proppely-com-leasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-leasing-api-openapi.yml
- filename: proppely-com-maintenance-api-openapi.yml
  format: yaml
  label: Proppely Maintenance API
  slug: proppely-com-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-maintenance-api-openapi.yml
- filename: proppely-com-marketing-api-openapi.yml
  format: yaml
  label: Proppely Marketing API
  slug: proppely-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-marketing-api-openapi.yml
- filename: proppely-com-properties-api-openapi.yml
  format: yaml
  label: Proppely Properties API
  slug: proppely-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-properties-api-openapi.yml
- filename: proppely-com-reports-api-openapi.yml
  format: yaml
  label: Proppely Reports API
  slug: proppely-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-reports-api-openapi.yml
- filename: proppely-com-residents-api-openapi.yml
  format: yaml
  label: Proppely Residents API
  slug: proppely-com-residents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-residents-api-openapi.yml
- filename: proppely-com-screening-api-openapi.yml
  format: yaml
  label: Proppely Screening API
  slug: proppely-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-screening-api-openapi.yml
- filename: proppely-com-tax-api-openapi.yml
  format: yaml
  label: Proppely Tax API
  slug: proppely-com-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-tax-api-openapi.yml
- filename: proppely-com-vendors-api-openapi.yml
  format: yaml
  label: Proppely Vendors API
  slug: proppely-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-vendors-api-openapi.yml
- filename: proppely-com-webhooks-api-openapi.yml
  format: yaml
  label: Proppely Webhooks API
  slug: proppely-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-webhooks-api-openapi.yml
- filename: proppely-com-workspace-api-openapi.yml
  format: yaml
  label: Proppely Workspace API
  slug: proppely-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-workspace-api-openapi.yml
consequence_counts:
  physical: 35
  read: 105
  safety-critical: 1
  write: 200
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Proppely Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /tools/terminate_lease
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/cancel_vendor_payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/complete_work_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/create_application_invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/dispose_security_deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/initiate_entity_payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/lookup_security_deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_bank_deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_investor_payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_lease_charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_payout_routing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_tenant_payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_vendor_invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_wage_payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/manage_work_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/mark_vendor_payout_paid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/record_account_transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/record_offline_bank_payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/record_payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/request_work_order_entry_permission
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/send_announcement
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/send_application_to_prospect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/send_document_template_for_signing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/send_email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/send_email_template_test
operation_count: 341
overview: 'Proppely exposes 341 API operations that an AI agent could call, of which 236 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 105 read, 200 write, 35 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Proppely
provider_slug: proppely-com
slug: proppely-com-agentic-access
source_filename: proppely-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/proppely-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 341\n  by_action_class:\n    connected: 105\n    acting: 236\n  by_consequence:\n    read: 105\n    write: 200\n    physical: 35\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals/{id}\n\
  \  method: get\n  operationId: getApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event-types\n  method: get\n  operationId: listEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{id}\n  method: get\n  operationId: getWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints/{id}\n  method: patch\n  operationId: updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{id}/rotate-secret\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/add_application_note\n  method: post\n  operationId: add_application_note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_lease_party\n  method: post\n  operationId: add_lease_party\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_maintenance_comment\n  method: post\n  operationId: add_maintenance_comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_prospect_activity\n  method: post\n  operationId: add_prospect_activity\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_tenant_profile_item\n  method: post\n  operationId: add_tenant_profile_item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/adjust_bill\n  method: post\n  operationId: adjust_bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/adjust_owner_contribution\n  method:\
  \ post\n  operationId: adjust_owner_contribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/ai_match_photo_import_folders\n  method: post\n  operationId: ai_match_photo_import_folders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/amend_lease\n  method: post\n  operationId: amend_lease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /tools/analyze_bank_reconciliation\n  method: post\n  operationId: analyze_bank_reconciliation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/answer_ask\n  method: post\n  operationId: answer_ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/apply_late_fees\n  method: post\n  operationId: apply_late_fees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/apply_task_template\n  method: post\n  operationId: apply_task_template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/apply_tenant_credit\n  method: post\n  operationId: apply_tenant_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/approve_application\n  method: post\n  operationId: approve_application\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/approve_expense\n  method: post\n  operationId: approve_expense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/archive_application\n  method: post\n  operationId: archive_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/archive_prospect\n  method:\
  \ post\n  operationId: archive_prospect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/ask_teammate\n  method: post\n  operationId: ask_teammate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/assign_prospect\n  method: post\n  operationId: assign_prospect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /tools/assign_vendor\n  method: post\n  operationId: assign_vendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/attach_signed_lease_pdf\n  method: post\n  operationId: attach_signed_lease_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/bulk_approve_expenses\n  method: post\n  operationId: bulk_approve_expenses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/bulk_update_applications\n  method: post\n  operationId: bulk_update_applications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/cancel_renewal_offer\n  method: post\n  operationId: cancel_renewal_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/cancel_signature_request\n  method: post\n  operationId: cancel_signature_request\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/cancel_vendor_payout\n  method: post\n  operationId: cancel_vendor_payout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/close_accounting_period\n  method: post\n  operationId: close_accounting_period\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /tools/complete_task\n  method: post\n  operationId: complete_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/complete_work_order\n  method: post\n  operationId: complete_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/convert_prospect_to_application\n  method: post\n  operationId: convert_prospect_to_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_application_invoice\n  method: post\n  operationId: create_application_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_bill\n  method: post\n  operationId: create_bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_credit\n  method:\
  \ post\n  operationId: create_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_expense\n  method: post\n  operationId: create_expense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_inspection\n  method: post\n  operationId: create_inspection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /tools/create_lease\n  method: post\n  operationId: create_lease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_lease_from_pdf\n  method: post\n  operationId: create_lease_from_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_listing\n  method: post\n  operationId: create_listing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_maintenance_request\n  method: post\n  operationId: create_maintenance_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_manual_application\n  method: post\n  operationId: create_manual_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_note\n  method: post\n  operationId: create_note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_photo_import_session\n  method: post\n  operationId: create_photo_import_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_property\n  method: post\n  operationId: create_property\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_prospect\n  method: post\n  operationId: create_prospect\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_recurring_bill\n  method: post\n  operationId: create_recurring_bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_renewal_offer\n  method: post\n  operationId: create_renewal_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /tools/create_task\n  method: post\n  operationId: create_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_tenant_record\n  method: post\n  operationId: create_tenant_record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_unit\n  method: post\n  operationId: create_unit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_vendor\n  method: post\n  operationId: create_vendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/decline_application\n  method: post\n  operationId: decline_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_applications\n  method: post\n  operationId: delete_applications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_bill\n  method: post\n  operationId: delete_bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_expense\n  method: post\n  operationId: delete_expense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_legal_record\n  method: post\n  operationId: delete_legal_record\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_owner_contribution\n  method: post\n  operationId: delete_owner_contribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_prospect\n  method: post\n  operationId: delete_prospect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_recovery_period\n\
  \  method: post\n  operationId: delete_recovery_period\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_recovery_pool\n  method: post\n  operationId: delete_recovery_pool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/delete_tenant_credit\n  method: post\n  operationId: delete_tenant_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /tools/dispose_security_deposit\n  method: post\n  operationId: dispose_security_deposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/draft_site_copy\n  method: post\n  operationId: draft_site_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/email_custom_report\n  method: post\n  operationId: email_custom_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/email_operational_report\n  method: post\n  operationId: email_operational_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/execute_photo_import\n  method: post\n  operationId: execute_photo_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/export_maintenance\n  method: post\n\
  \  operationId: export_maintenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/export_recovery_period\n  method: post\n  operationId: export_recovery_period\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/extend_lease\n  method: post\n  operationId: extend_lease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /tools/extract_lease_terms\n  method: post\n  operationId: extract_lease_terms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/follow_up_ask\n  method: post\n  operationId: follow_up_ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/force_delete_property\n  method: post\n  operationId: force_delete_property\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_close_checklist\n  method: post\n  operationId: get_close_checklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_financial_overview\n  method: post\n  operationId: get_financial_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_gl_drift\n  method: post\n  operationId: get_gl_drift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_photo_import_session\n  method: post\n  operationId: get_photo_import_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_tenant_context\n  method: post\n  operationId: get_tenant_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/give_lease_notice\n  method: post\n  operationId: give_lease_notice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/initiate_entity_payout\n  method: post\n  operationId: initiate_entity_payout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/invite_applicant\n  method: post\n  operationId: invite_applicant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/invite_tenant\n  method: post\n  operationId: invite_tenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/invite_vendor\n  method: post\n  operationId: invite_vendor\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/list_notification_prefs\n  method: post\n  operationId: list_notification_prefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/load_skill\n  method: post\n  operationId: load_skill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/lookup_accounting_periods\n  method: post\n  operationId: lookup_accounting_periods\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (106 KB total) ---\n# Full source: https://artifacts.apis.io/proppely-com/agentic-access/proppely-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/proppely-com/agentic-access/proppely-com-agentic-access.yml
summary_line: 341 operations · 236 acting · 1 human-in-the-loop
tags:
- Property Management
- Artificial Intelligence
- Software-as-a-Service
- Real Estate
- Automation
---
