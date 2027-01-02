---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 19
api_specs:
- filename: aayutechnologies-com-as2-gateway-postman-collection.json
  format: json
  label: AS2 Gateway REST API
  slug: as2-gateway-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/aayutechnologies-com/postman/aayutechnologies-com-as2-gateway-postman-collection.json
- filename: aayutechnologies-com-edi-generator-postman-collection.json
  format: json
  label: EDI Generator REST API
  slug: edi-generator-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/aayutechnologies-com/postman/aayutechnologies-com-edi-generator-postman-collection.json
- filename: aayutechnologies-com-authorization-api-openapi.yml
  format: yaml
  label: Aayu Technologies Authorization API
  slug: aayutechnologies-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-authorization-api-openapi.yml
- filename: aayutechnologies-com-certificate-api-openapi.yml
  format: yaml
  label: Aayu Technologies Certificate API
  slug: aayutechnologies-com-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-certificate-api-openapi.yml
- filename: aayutechnologies-com-inbox-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Inbox Messages API
  slug: aayutechnologies-com-inbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-inbox-messages-api-openapi.yml
- filename: aayutechnologies-com-outbox-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Outbox Messages API
  slug: aayutechnologies-com-outbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-outbox-messages-api-openapi.yml
- filename: aayutechnologies-com-partner-api-openapi.yml
  format: yaml
  label: Aayu Technologies Partner API
  slug: aayutechnologies-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-partner-api-openapi.yml
- filename: aayutechnologies-com-sending-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Sending Messages API
  slug: aayutechnologies-com-sending-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-sending-messages-api-openapi.yml
- filename: aayutechnologies-com-station-api-openapi.yml
  format: yaml
  label: Aayu Technologies Station API
  slug: aayutechnologies-com-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-station-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aayu Technologies Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /message/submit/{service}
operation_count: 43
overview: 'Aayu Technologies exposes 43 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 23 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aayu Technologies
provider_slug: aayutechnologies-com
slug: aayutechnologies-com-agentic-access
source_filename: aayutechnologies-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/aayutechnologies-com-mft-gateway-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 24\n    connected: 19\n  by_consequence:\n    write: 23\n    physical: 1\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /authorize\n  method: post\n  operationId: Authorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refresh-session\n  method: post\n  operationId: RefreshAuthToken\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/submit/{service}\n  method: post\n  operationId: SendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/inbox\n  method: get\n  operationId: ListReceivedMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/inbox/{identifier}\n  method: get\n  operationId: RetrieveInboxMessage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/inbox/{identifier}\n  method: delete\n  operationId: DeleteInboxMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/inbox/{identifier}/markUnread\n  method: post\n  operationId: MarkReceivedMessageAsUnRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/inbox/{identifier}/attachments\n  method: get\n  operationId: RetrieveInboxMessageAttachments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/inbox/{identifier}/mdn\n  method: get\n  operationId: RetrieveInboxMessageMDN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/inbox/delete\n  method: post\n  operationId: BatchDeleteInboxMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/inbox/failed\n  method: get\n  operationId: ListFailedMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox\n  method: get\n\
  \  operationId: ListSentMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/queued\n  method: get\n  operationId: ListQueuedMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/failed\n  method: get\n  operationId: ListFailedMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/incomplete\n  method: get\n  operationId: ListIncompletedMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/{identifier}\n  method: get\n  operationId: RetrieveOutboxMessage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/{identifier}\n  method: delete\n  operationId: DeleteOutboxMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/outbox/{identifier}/attachments\n  method: get\n  operationId: RetrieveOutboxMessageAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/{identifier}/mdn\n  method: get\n  operationId: RetrieveOutboxMessageMDN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/outbox/delete\n\
  \  method: post\n  operationId: BatchDeleteOutboxMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate\n  method: get\n  operationId: ListCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /certificate/{alias}\n  method: get\n  operationId: RetrieveCertificateMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /certificate/keypair/generate/{certType}\n  method: post\n  operationId: GenerateKeypair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate/keypair/fromKeystore/{certType}\n  method: post\n  operationId: ImportKeypair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate/keypair/renew/{certType}\n  method: put\n  operationId: RenewKeypair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate/partner/fromKeystore/{isChain}\n  method: post\n  operationId: ImportPartnerCertificateFromKeystore\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate/https/fromKeystore/{isChain}\n  method: post\n  operationId: ImportHTTPSCertificateFromKeystore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate/partner/{isChain}\n  method: post\n  operationId: ImportPartnerCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /certificate/https/{isChain}\n  method: post\n  operationId: ImportHTTPSCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /station\n  method: post\n  operationId: CreateStation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /station\n  method: put\n  operationId: UpdateStation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /station\n  method: get\n  operationId: ListStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /station/{identifier}\n  method: get\n  operationId: RetrieveStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /station/{identifier}\n  method: delete\n  operationId: DeleteStation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /station/{identifier}/config\n  method: get\n  operationId: GetStationPartnerConfig\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /station/{identifier}/edig\n  method: post\n  operationId: AddStationToEDIGIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /station/{identifier}/webhook\n  method: post\n  operationId: AddStationToWebhookIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner?service={service}\n  method: post\n  operationId: CreatePartner\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner?service={service}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner?service={service}\n  method: get\n  operationId: ListPartners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/{identifier}\n  method: delete\n  operationId: DeletePartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/{identifier}\n  method: get\n  operationId: RetrievePartner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/{identifier}/webhook?service={service}\n  method: post\n  operationId: AddSFTPPartnerToWebhookIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aayutechnologies-com/agentic-access/aayutechnologies-com-agentic-access.yml
summary_line: 43 operations · 24 acting
tags:
- Company
- AS2
- EDI
- Managed File Transfer
- SFTP
- B2B Integration
- File Transfer
- Webhooks
---
