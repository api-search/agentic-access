---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 18
api_specs:
- filename: richpanel-channel-api-openapi.yml
  format: yaml
  label: Richpanel Channel API
  slug: richpanel-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-channel-api-openapi.yml
- filename: richpanel-customers-api-openapi.yml
  format: yaml
  label: Richpanel Customers API
  slug: richpanel-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-customers-api-openapi.yml
- filename: richpanel-file-api-openapi.yml
  format: yaml
  label: Richpanel File API
  slug: richpanel-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-file-api-openapi.yml
- filename: richpanel-order-api-openapi.yml
  format: yaml
  label: Richpanel Order API
  slug: richpanel-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-order-api-openapi.yml
- filename: richpanel-reports-api-openapi.yml
  format: yaml
  label: Richpanel Reports API
  slug: richpanel-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-reports-api-openapi.yml
- filename: richpanel-subscription-api-openapi.yml
  format: yaml
  label: Richpanel Subscription API
  slug: richpanel-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-subscription-api-openapi.yml
- filename: richpanel-tags-api-openapi.yml
  format: yaml
  label: Richpanel Tags API
  slug: richpanel-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-tags-api-openapi.yml
- filename: richpanel-tasks-api-openapi.yml
  format: yaml
  label: Richpanel Tasks API
  slug: richpanel-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-tasks-api-openapi.yml
- filename: richpanel-teams-api-openapi.yml
  format: yaml
  label: Richpanel Teams API
  slug: richpanel-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-teams-api-openapi.yml
- filename: richpanel-tickets-api-openapi.yml
  format: yaml
  label: Richpanel Tickets API
  slug: richpanel-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-tickets-api-openapi.yml
- filename: richpanel-users-api-openapi.yml
  format: yaml
  label: Richpanel Users API
  slug: richpanel-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-users-api-openapi.yml
consequence_counts:
  physical: 2
  read: 18
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Richpanel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/{appclient_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /tickets/{id}/attach-order/{appClientId}/{orderId}
operation_count: 35
overview: 'Richpanel exposes 35 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 15 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Richpanel
provider_slug: richpanel
slug: richpanel-agentic-access
source_filename: richpanel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/richpanel-rest-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 18\n    acting: 17\n  by_consequence:\n    read: 18\n    write: 15\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /channel\n  method: get\n  operationId: list-channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{id}\n  method: get\n  operationId: fetch-a-channel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n\
  \  method: post\n  operationId: create-a-customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{type}/{id}\n  method: get\n  operationId: fetch-a-customer-from-email-or-phone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file/download\n  method: get\n  operationId: get_file-download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file/upload\n  method: post\n  operationId: upload-file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/{appclient_id}\n  method: post\n  operationId: create-an-order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/{appclient_id}/{order_id}\n  method: get\n  operationId: retrieve-a-order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order/{conversationId}\n  method: get\n  operationId: retrieve-order-linked-to-a-conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /reports/metrics\n  method: get\n  operationId: get_reports-metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/query\n  method: post\n  operationId: post_reports-query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/{appclient_id}\n  method: post\n  operationId: create-a-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method:\
  \ get\n  operationId: list-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: create-tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: post\n  operationId: post_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: get_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}\n  method: get\n  operationId: get_tasks-taskid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}\n  method: patch\n  operationId: patch_tasks-taskid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}\n  method: delete\n  operationId: delete_tasks-taskid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}/comments\n\
  \  method: get\n  operationId: get_tasks-taskid-comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}/comments\n  method: post\n  operationId: post_tasks-taskid-comments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: list-teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets\n  method: post\n  operationId: create-conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/number/{conversationNo}\n  method: get\n  operationId: retrieve-a-conversation-with-conversation-number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets/{id}\n  method: put\n  operationId: update-a-conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{id}\n  method: get\n  operationId: fetch-conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets/{id}/add-tags\n  method: put\n\
  \  operationId: add-tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{id}/attach-order/{appClientId}/{orderId}\n  method: put\n  operationId: attach-order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{id}/private-note/{noteId}\n  method: put\n  operationId: put_tickets-id-private-note-noteid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{id}/private-note/{noteId}\n  method: delete\n  operationId: delete_tickets-id-private-note-noteid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{id}/remove-tags\n  method: put\n  operationId: remove-tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{ticketId}/tasks\n  method: get\n  operationId: get_tickets-ticketid-tasks\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets/{type}/{id}\n  method: get\n  operationId: retrieve-a-conversation-using-users-email-or-phone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: list-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: fetch-a-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/richpanel/agentic-access/richpanel-agentic-access.yml
summary_line: 35 operations · 17 acting
tags:
- Help Desk
- AI Support
- E-Commerce
- Automation
---
