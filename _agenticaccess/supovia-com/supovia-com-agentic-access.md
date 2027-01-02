---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 13
api_specs:
- filename: supovia-com-batch-api-openapi.yml
  format: yaml
  label: Supovia Batch API
  slug: supovia-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-batch-api-openapi.yml
- filename: supovia-com-conversations-api-openapi.yml
  format: yaml
  label: Supovia Conversations API
  slug: supovia-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-conversations-api-openapi.yml
- filename: supovia-com-customers-api-openapi.yml
  format: yaml
  label: Supovia Customers API
  slug: supovia-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-customers-api-openapi.yml
- filename: supovia-com-documents-api-openapi.yml
  format: yaml
  label: Supovia Documents API
  slug: supovia-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-documents-api-openapi.yml
- filename: supovia-com-messages-api-openapi.yml
  format: yaml
  label: Supovia Messages API
  slug: supovia-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-messages-api-openapi.yml
- filename: supovia-com-sandbox-api-openapi.yml
  format: yaml
  label: Supovia Sandbox API
  slug: supovia-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-sandbox-api-openapi.yml
- filename: supovia-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Supovia Webhook subscriptions API
  slug: supovia-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-webhook-subscriptions-api-openapi.yml
- filename: supovia-com-websites-api-openapi.yml
  format: yaml
  label: Supovia Websites API
  slug: supovia-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-websites-api-openapi.yml
consequence_counts:
  read: 13
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Supovia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Supovia exposes 26 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Supovia
provider_slug: supovia-com
slug: supovia-com-agentic-access
source_filename: supovia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/supovia-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 13\n    connected: 13\n  by_consequence:\n    write: 13\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /api/batch\n  method: post\n  operationId: postBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conversations\n  method: get\n  operationId: getConversations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/conversations/{conversationId}\n  method: get\n  operationId: getConversationsByConversationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customers\n  method: get\n  operationId: getCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customers\n  method: post\n  operationId: postCustomers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/{customerId}\n  method: get\n  operationId: getCustomersByCustomerId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customers/{customerId}\n  method: put\n  operationId: putCustomersByCustomerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/documents/search\n  method: get\n  operationId: getDocumentsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/documents\n  method: get\n  operationId: getDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/messages\n  method: get\n  operationId:\
  \ getMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/messages\n  method: post\n  operationId: postMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/messages/{messageId}\n  method: get\n  operationId: getMessagesByMessageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/messages/{messageId}/read\n  method: post\n  operationId: postMessagesByMessageIdRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/messages/{messageId}/rating\n  method: post\n  operationId: postMessagesByMessageIdRating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/messages/{messageId}/rating/operator\n  method: post\n  operationId: postMessagesByMessageIdRatingOperator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/messages/{messageId}/reaction/operator\n  method: post\n  operationId: postMessagesByMessageIdReactionOperator\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/messages/{messageId}/reaction/customer\n  method: post\n  operationId: postMessagesByMessageIdReactionCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/documents\n  method: get\n  operationId: getSandboxDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sandbox/documentsummaryjobs\n  method: post\n  operationId: postSandboxDocumentsummaryjobs\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/documentsummaryjobs/{jobId}\n  method: get\n  operationId: getSandboxDocumentsummaryjobsByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooksubscriptions\n  method: get\n  operationId: getWebhooksubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooksubscriptions\n  method: post\n  operationId: postWebhooksubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: put\n  operationId: putWebhooksubscriptionsByWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: delete\n  operationId: deleteWebhooksubscriptionsByWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/websites\n\
  \  method: get\n  operationId: getWebsites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/websites/{websiteName}\n  method: get\n  operationId: getWebsitesByWebsiteName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/supovia-com/agentic-access/supovia-com-agentic-access.yml
summary_line: 26 operations · 13 acting
tags:
- Company
- Customer Service
- Live Chat
- Help Desk
- Shared Inbox
- AI Agents
- WhatsApp
- Webhook
- MCP
---
