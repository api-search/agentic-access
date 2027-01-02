---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 19
api_specs:
- filename: matlack-io-account-api-openapi.yml
  format: yaml
  label: Matlack Account API
  slug: matlack-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-account-api-openapi.yml
- filename: matlack-io-customers-api-openapi.yml
  format: yaml
  label: Matlack Customers API
  slug: matlack-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-customers-api-openapi.yml
- filename: matlack-io-envelopes-api-openapi.yml
  format: yaml
  label: Matlack Envelopes API
  slug: matlack-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-envelopes-api-openapi.yml
- filename: matlack-io-me-api-openapi.yml
  format: yaml
  label: Matlack Me API
  slug: matlack-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-me-api-openapi.yml
- filename: matlack-io-openapi-json-api-openapi.yml
  format: yaml
  label: Matlack Openapi.json API
  slug: matlack-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-openapi-json-api-openapi.yml
- filename: matlack-io-proposals-api-openapi.yml
  format: yaml
  label: Matlack Proposals API
  slug: matlack-io-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-proposals-api-openapi.yml
- filename: matlack-io-templates-api-openapi.yml
  format: yaml
  label: Matlack Templates API
  slug: matlack-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-templates-api-openapi.yml
- filename: matlack-io-uploads-api-openapi.yml
  format: yaml
  label: Matlack Uploads API
  slug: matlack-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-uploads-api-openapi.yml
- filename: matlack-io-usage-api-openapi.yml
  format: yaml
  label: Matlack Usage API
  slug: matlack-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-usage-api-openapi.yml
- filename: matlack-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Matlack Webhook Deliveries API
  slug: matlack-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhook-deliveries-api-openapi.yml
- filename: matlack-io-webhooks-api-openapi.yml
  format: yaml
  label: Matlack Webhooks API
  slug: matlack-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 4
  read: 19
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Matlack Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customers/{id}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /envelopes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /envelopes/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /proposals/{id}/send
operation_count: 40
overview: 'Matlack exposes 40 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 17 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Matlack
provider_slug: matlack-io
slug: matlack-io-agentic-access
source_filename: matlack-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/matlack-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 19\n    acting: 21\n  by_consequence:\n    read: 19\n    physical: 4\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /envelopes\n  method: get\n  operationId: listEnvelopes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes\n  method: post\n  operationId: createEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes/{id}\n  method: delete\n  operationId: deleteEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes/{id}\n  method: get\n  operationId: getEnvelope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{id}/events\n  method: get\n  operationId: listEnvelopeEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{id}/files/{file}\n  method:\
  \ get\n  operationId: downloadEnvelopeFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{id}/remind\n  method: post\n  operationId: remindEnvelopeSigners\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes/{id}/send\n  method: post\n  operationId: sendEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes/{id}/signers/{signerId}/embed-link\n\
  \  method: post\n  operationId: createSignerEmbedLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{id}/void\n  method: post\n  operationId: voidEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}\n  method: delete\n  operationId: deleteCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{id}\n  method: patch\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /customers/{id}/logo\n  method: delete\n  operationId: deleteCustomerLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}/logo\n  method: put\n  operationId: setCustomerLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}/payments\n  method: get\n  operationId: getCustomerPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{id}/payments\n\
  \  method: post\n  operationId: connectCustomerPayments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /proposals\n  method: get\n  operationId: listProposals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proposals\n  method: post\n  operationId: createProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}\n  method: delete\n  operationId: deleteProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}\n  method: get\n  operationId: getProposal\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proposals/{id}\n  method: patch\n  operationId: updateProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}/events\n  method: get\n  operationId: listProposalEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proposals/{id}/comments\n  method: get\n  operationId: listProposalComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proposals/{id}/comments\n  method: post\n  operationId: createProposalComment\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}/approval\n  method: get\n  operationId: getProposalApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proposals/{id}/approval\n  method: post\n  operationId: requestProposalApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}/embed-session\n  method: post\n  operationId: createProposalEmbedSession\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proposals/{id}/link\n  method: post\n  operationId: createProposalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}/remind\n  method: post\n  operationId: remindProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposals/{id}/send\n  method: post\n  operationId: sendProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{id}/envelopes\n  method: post\n  operationId: createEnvelopeFromTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/matlack-io/agentic-access/matlack-io-agentic-access.yml
summary_line: 40 operations · 21 acting
tags:
- Company
- E-Signature
- Proposals
- Quotes
- PDF
- Documents
- MCP
- Webhook
---
