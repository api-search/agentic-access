---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 20
api_specs:
- filename: signapi-dev-balance-api-openapi.yml
  format: yaml
  label: Sign API Balance API
  slug: signapi-dev-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-balance-api-openapi.yml
- filename: signapi-dev-bulk-sends-api-openapi.yml
  format: yaml
  label: Sign API Bulk Sends API
  slug: signapi-dev-bulk-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-bulk-sends-api-openapi.yml
- filename: signapi-dev-deliverables-api-openapi.yml
  format: yaml
  label: Sign API Deliverables API
  slug: signapi-dev-deliverables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-deliverables-api-openapi.yml
- filename: signapi-dev-envelopes-api-openapi.yml
  format: yaml
  label: Sign API Envelopes API
  slug: signapi-dev-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-envelopes-api-openapi.yml
- filename: signapi-dev-events-api-openapi.yml
  format: yaml
  label: Sign API Events API
  slug: signapi-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-events-api-openapi.yml
- filename: signapi-dev-recipients-api-openapi.yml
  format: yaml
  label: Sign API Recipients API
  slug: signapi-dev-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-recipients-api-openapi.yml
- filename: signapi-dev-senders-api-openapi.yml
  format: yaml
  label: Sign API Senders API
  slug: signapi-dev-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-senders-api-openapi.yml
- filename: signapi-dev-signing-groups-api-openapi.yml
  format: yaml
  label: Sign API Signing Groups API
  slug: signapi-dev-signing-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-signing-groups-api-openapi.yml
- filename: signapi-dev-templates-api-openapi.yml
  format: yaml
  label: Sign API Templates API
  slug: signapi-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-templates-api-openapi.yml
- filename: signapi-dev-uploads-api-openapi.yml
  format: yaml
  label: Sign API Uploads API
  slug: signapi-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-uploads-api-openapi.yml
- filename: signapi-dev-webhooks-api-openapi.yml
  format: yaml
  label: Sign API Webhooks API
  slug: signapi-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sign API Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bulk_sends
operation_count: 43
overview: 'Sign API exposes 43 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 22 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sign API
provider_slug: signapi-dev
slug: signapi-dev-agentic-access
source_filename: signapi-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/signapi-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 23\n    connected: 20\n  by_consequence:\n    write: 22\n    read: 20\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /envelopes\n  method: post\n  operationId: CreateEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes\n  method: get\n  operationId: ListEnvelopes\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{envelopeId}\n  method: get\n  operationId: GetEnvelope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{envelopeId}\n  method: patch\n  operationId: UpdateEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes/{envelopeId}\n  method: delete\n  operationId: DeleteEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /envelopes/{envelopeId}/cancel\n  method: post\n  operationId: CancelEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes/{envelopeId}/events\n  method: get\n  operationId: ListEnvelopeEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /envelopes/{envelopeId}/deliverables\n  method: post\n  operationId: CreateDeliverable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /envelopes/{envelopeId}/deliverables\n  method: get\n  operationId: ListEnvelopeDeliverables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipients/{recipientId}\n  method: get\n  operationId: GetRecipient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipients/{recipientId}/replace\n  method: post\n  operationId: ReplaceRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipients/{recipientId}/resend\n  method: post\n  operationId: ResendRequest\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipients/{recipientId}/ceremonies\n  method: post\n  operationId: CreateRecipientCeremony\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipients/{recipientId}/events\n  method: get\n  operationId: ListRecipientEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliverables/{deliverableId}\n  method: get\n  operationId: GetDeliverable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: ListEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: CreateUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{uploadId}\n  method: get\n  operationId: GetUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads/{uploadId}/structure\n  method: get\n  operationId: GetUploadStructure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads/{uploadId}/store\n  method: post\n  operationId: StoreUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload-urls\n  method: post\n  operationId: CreateUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /senders\n  method: post\n  operationId: CreateSender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /senders/{senderId}\n  method: get\n  operationId: GetSender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /senders/{senderId}\n  method: delete\n  operationId: DeleteSender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: post\n  operationId: CreateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /templates\n  method: get\n  operationId: ListTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}\n  method: get\n  operationId: GetTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}\n  method: patch\n  operationId: UpdateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{templateId}\n  method: delete\n  operationId: DeleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{templateId}/duplicate\n  method: post\n  operationId: DuplicateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{templateId}/content\n  method: get\n  operationId: GetTemplateContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}/content\n  method: put\n  operationId: ReplaceTemplateContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{templateId}/content/edits\n  method: post\n  operationId: EditTemplateContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{templateId}/preview\n  method: post\n  operationId: PreviewTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: GetBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signing_groups\n  method: post\n  operationId:\
  \ CreateSigningGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signing_groups\n  method: get\n  operationId: ListSigningGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signing_groups/{signingGroupId}\n  method: get\n  operationId: GetSigningGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signing_groups/{signingGroupId}\n  method: put\n  operationId: UpdateSigningGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signing_groups/{signingGroupId}\n  method: delete\n  operationId: DeleteSigningGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_sends\n  method: post\n  operationId: CreateBulkSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_sends\n  method: get\n  operationId: ListBulkSends\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk_sends/{bulkSendId}\n  method: get\n  operationId: GetBulkSend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/signapi-dev/agentic-access/signapi-dev-agentic-access.yml
summary_line: 43 operations · 23 acting
tags:
- Company
- E-Signature
- Documents
- PDF
- Webhook
- Embedded Signing
---
